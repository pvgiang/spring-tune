# `@Async` that never says no: Spring Boot's default task queue has no limit

*Deep dive #5 · rule [ST-ASYNC-001](../rules/ST-ASYNC-001.md) · corpus numbers from SpringTune 0.4.0, install
lines 0.4.2 · 2026-12-06 · numbers traced in [docs/launch/claims.md](../launch/claims.md)*

Add `@EnableAsync`, mark a method `@Async`, and Spring Boot runs it on its auto-configured `applicationTaskExecutor`:
8 core threads and, unless you set `spring.task.execution.pool.queue-capacity`, a queue with no limit. Because the
queue never fills, the pool never grows past those 8 threads (`max-size` never takes effect). When the work behind
the `@Async` method slows down, nothing fails: tasks pile up in memory, out of sight, until a restart throws them
away.

## How it goes wrong

The story below is a composite of a common incident pattern, not a report about any real company. The numbers are
illustrative arithmetic on the defaults, not a measurement.

An order service sends the confirmation e-mail from an `@Async` method, so the checkout request does not wait for
the mail provider. It runs on Spring Boot's defaults: `@EnableAsync`, no executor bean, no `queue-capacity`. At peak
it takes 10 orders per second. A send normally takes 100 ms, so 8 threads could send 80 per second; the queue is
empty.

| Time | What happens |
|---|---|
| 0 s | The mail provider degrades. Each send now takes 10 s before it succeeds or times out. |
| 0 s on | 8 threads at 10 s each send 0.8 e-mails per second. 10 per second keep arriving. The queue grows by 9.2 tasks per second. The pool does not add threads: `max-size` only applies once the queue is full, and it never is. |
| 1 min | About 550 tasks queued. Checkout latency, error rate and health checks are all normal: the request thread hands the task over and returns. No dashboard built on HTTP metrics shows anything. |
| 15 min | About 8,300 tasks queued. A new confirmation waits behind all of them: at 0.8 per second, about 2.9 hours. Every other `@Async` method in the service shares the same 8 threads and the same queue, so its work waits there too. |
| 30 min | About 16,600 tasks queued, each holding its arguments on the heap. A routine deployment restarts the pod. The queued tasks never ran, so they never failed: about 16,600 customers get no confirmation, and no log line says so. |

The mail provider was slow. The incident was lost work, found days later by customer support, because the
executor had no way to say "I am full".

The same story with a bounded queue (`queue-capacity: 500`, `max-size: 32`): the queue fills in about a minute
(500 / 9.2 ≈ 54 s). The pool then grows to 32 threads, which send 3.2 per second, and the remaining 6.8 per second
are rejected at once with a `TaskRejectedException` in the calling thread. That is an error you see within a minute,
in the code path that can do something about it: write the e-mail to an outbox table and retry later, or tell the
user. Memory stays bounded, and what is at risk on a restart is at most 500 queued tasks (plus the 32 running), not every
task since the slowdown began.

## How often it shows up

In our [corpus of 20 public Spring Boot repositories](../corpus/2026-11-corpus-report.md) (re-run with the released
0.4.0 CLI, [identical results](../corpus/2026-11-09-0.4.0-rerun.md)), ST-ASYNC-001 reported **1 module in 1
repository**, with **0 false positives** in the author's review. That is the fewest of any rule that reported anything, and the
honest reason is how few modules could reach it.

**20 modules in 6 repositories** declare `@EnableAsync`. The one flagged is `litemall-core` in
`linlinjava/litemall` (Spring Boot 2.1.5): an empty
[`AsyncConfig`](https://github.com/linlinjava/litemall/blob/a1ef964a718b7277925b19ea26afe78ea3a1d325/litemall-core/src/main/java/org/linlinjava/litemall/core/config/AsyncConfig.java#L7)
with `@EnableAsync`, and three `@Async` methods in
[`NotifyService`](https://github.com/linlinjava/litemall/blob/a1ef964a718b7277925b19ea26afe78ea3a1d325/litemall-core/src/main/java/org/linlinjava/litemall/core/notify/NotifyService.java#L38)
(`notifySms`, `notifySmsTemplate`, `notifyMail`), with no executor bean and no `queue-capacity`. That is the story
above, at the pinned commit. The same module also has an ST-ASYNC-002 finding for a separate single-thread executor
in `TaskService`, which the corpus report rates low-value (it runs one `while(true)` task).

The other 19, and why they are silent:

- **15 ThingsBoard modules** set their configuration file names in code, so the check cannot know their
  configuration and skips missing-property rules for them. The first run flagged all 15; the review found that none
  of them has an `@Async` method, and the rule now requires one in the module or an in-repo library it depends on
  (*`@EnableAsync` without any `@Async` method* in the corpus report).
- **eladmin** (`eladmin-system`) gets its executor from an `AsyncConfigurer` in the library module `eladmin-common`
  ([`AsyncExecutor`](https://github.com/elunez/eladmin/blob/646c58c30f2e9aecf998b054f05f4d9ba0008995/eladmin-common/src/main/java/me/zhengjie/config/AsyncExecutor.java)).
  The first run missed that it was there; the check now follows in-repo library dependencies transitively.
- **The JHipster sample app** implements `AsyncConfigurer` and sets `queue-capacity: 10000` in `application.yml`.
- **`demo-async` in `xkcoding/spring-boot-demo`** sets `queue-capacity: 100`, with core and max size 16.
- **halo** enables virtual threads (`spring.threads.virtual.enabled: true`), and the rule skips modules that do.

So of the 5 modules whose answer the check could know, 4 had made a choice and 1 had not. Five modules are far too
few to say how common the default is in production code. What the corpus does show is that the rule stays quiet
when a choice was made, in any of the four ways above.

One more correction from the corpus work is preventive: before Spring Boot 2.1 there is no `applicationTaskExecutor`,
and `@Async` runs on `SimpleAsyncTaskExecutor`, a new thread per task. The finding now says so for those versions.
For 4 builds in the corpus the Spring Boot version is not written in the file the check reads; the rule then uses
the current wording.

## The fix

Bound the queue, let the pool grow, and decide what a rejection means:

```yaml
spring:
  task:
    execution:
      pool:
        core-size: 8
        max-size: 32           # takes effect only once the queue is full
        queue-capacity: 500    # the setting ST-ASYNC-001 looks for
```

Or, when one kind of work needs its own limits, declare the executor yourself:

```java
@Bean
ThreadPoolTaskExecutor mailExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setCorePoolSize(4);
    executor.setMaxPoolSize(16);
    executor.setQueueCapacity(200);
    executor.setThreadNamePrefix("mail-");
    return executor;
}
// @Async("mailExecutor") on the methods that should use it
```

How to pick the values:

- **Queue capacity is how much work you accept to lose or delay.** Size it from the longest backlog you would
  still drain in time, not from the largest number that never rejects. The rule's own fix text suggests 100 to 1000.
- **Max size only helps with a bounded queue.** With an unbounded one it is never reached.
- **Handle the rejection.** `TaskRejectedException` reaches the caller of the `@Async` method. Catch it where the
  work is submitted: write it to an outbox, return 503 for a user-triggered job, or drop it with a log line if it is
  best-effort.
- **Work that must not be lost does not belong in an in-memory queue at all.** A bounded queue limits the damage of
  a restart; an outbox table or a message broker removes it.

## How the rule catches it

[ST-ASYNC-001](../rules/ST-ASYNC-001.md) (source:
[`AsyncDefaultExecutorRule`](../../springtune-check-engine/src/main/java/io/github/winkytek/springtune/check/rules/AsyncDefaultExecutorRule.java))
reports a **WARNING** at the `@EnableAsync` annotation when all of these hold:

- `@EnableAsync` is in the module's own code;
- at least one `@Async` method exists in the module or in an in-repo library module it depends on (followed
  transitively through Maven and Gradle dependencies);
- no `AsyncConfigurer` (or `AsyncConfigurerSupport`) and no `@Bean` method returning an executor type
  (`Executor`, `TaskExecutor`, `ThreadPoolTaskExecutor`, `ExecutorService` and similar) exists in that code;
- `spring.task.execution.pool.queue-capacity` is not set;
- virtual threads are off, and the module's configuration is complete in the repository (no Config Server, Nacos
  or file names set in code; see [check.md](../check.md)).

On Spring Boot 1.x and 2.0 the message describes `SimpleAsyncTaskExecutor` instead. The rule has no options.

What it deliberately does not catch:

- **Any value counts.** `queue-capacity: 10000`, or a placeholder it cannot resolve, silences the rule. It checks
  that someone chose a limit, not that the limit is right.
- **Any executor bean counts.** Once the code declares one, the rule assumes `@Async` uses it and stops. An
  executor built with `new ThreadPoolTaskExecutor()` and no `setQueueCapacity(...)` is
  [ST-ASYNC-002](../rules/ST-ASYNC-002.md)'s job; an `AsyncConfigurer` that reads its capacity from a variable is
  not judged by either rule.
- **Names, not types.** `@Async("someExecutor")` qualifiers are not matched to beans. An executor declared any
  other way (XML, programmatic registration, or a `@Bean` whose declared return type is your own class) is not
  recognised, so the rule can report a module that does have one: suppress it with a reason, and tell us with the
  [false-positive form](https://github.com/pvgiang/spring-tune/issues/new?template=1-false-positive.yml).
- **Kotlin sources and configuration outside the repository** are not read, as for every source rule.

To accept the finding for one module, write the reason down:

```yaml
# springtune.yml
suppress:
  - rule: ST-ASYNC-001
    module: notification-worker
    reason: "Only a nightly job uses @Async; at most 50 tasks per run"
```

## See it fail

The [broken-config sample](../../springtune-samples/broken-config/) declares `@EnableAsync` on its application class
and one `@Async` method in `AuditService`, with no executor and no `queue-capacity`; its
[`StaticCheckTest`](../../springtune-samples/broken-config/src/test/java/io/github/winkytek/springtune/samples/brokenconfig/StaticCheckTest.java)
asserts ST-ASYNC-001 among its findings. To run the check on your own project and fail the build on it:

```bash
java -jar springtune-check-cli-0.4.2-all.jar check . --fail-on WARNING
```

The jar, its checksum, and the Maven, Gradle and GitHub Action setups are in the
[launch post](../launch/launch-post.md#try-it-on-your-repository-042).

## Related rules

- [ST-ASYNC-002](../rules/ST-ASYNC-002.md): executors you build yourself with an unbounded queue or unbounded
  threads (7 in 5 repositories in the corpus).
- [ST-HTTP-001](../rules/ST-HTTP-001.md): an HTTP client without timeouts is a common reason a task takes minutes
  instead of milliseconds ([deep dive #2](ST-HTTP-001-http-client-timeouts.md)).
- At runtime, the starter's `ST-REC-EXEC-001` watches every `ThreadPoolTaskExecutor`, including
  `applicationTaskExecutor`, and reports when tasks queue while all threads are busy
  ([starter](../starter.md#recommendation-rules)).
