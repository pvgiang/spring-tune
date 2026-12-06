# Spring Boot production configuration audit, delivered with SpringTune

A fixed-price review of how your Spring Boot services wait, queue and time out: connection pools, request
threads, async executors, HTTP clients, transactions and retries. It combines the SpringTune CI check, run with
your production profile and your database limits, with a two-week read-only `advise` run of the starter in
staging, and a person who reads every finding.

Price: <to be set by the maintainer>

**Current state, honestly.** No audit has been delivered yet, and SpringTune has no users yet. The first audits are
also how we learn whether this offer is worth keeping; see [Why we offer it](#why-we-offer-it).

## Who it is for

- Teams running Spring Boot services on HikariCP, embedded Tomcat, `@Async` or their own executors, `RestTemplate`,
  `RestClient`, `WebClient`, OpenFeign or Resilience4j.
- Teams that have had a pool-exhaustion, thread-starvation or retry-storm incident, or that want to know where the
  next one would come from before it happens.
- Teams with a staging environment that receives realistic traffic. Without one, the audit is the static part only
  (see [What you receive](#what-you-receive)).

It is not a load test, a security review or a code-quality review, and it does not touch production.

## What is checked

**1. Configuration and code, statically: the 13 CI rules.** We run the [check](check.md) on your repositories with
the profiles your deployment uses, and with a [`springtune.yml`](configuration.md) that declares your databases'
`max_connections` and idle timeouts and your replica counts. That input is what lets the two ERROR rules run; a
cold run cannot evaluate them.

| Area | Rules |
|---|---|
| HikariCP | [ST-HIKARI-001](rules/ST-HIKARI-001.md) acquire timeout, [-002](rules/ST-HIKARI-002.md) leak detection, [-003](rules/ST-HIKARI-003.md) `maxLifetime` vs the database idle timeout, [-004](rules/ST-HIKARI-004.md) connection budget across replicas, [-005](rules/ST-HIKARI-005.md) oversized pool |
| Request threads | [ST-TOMCAT-001](rules/ST-TOMCAT-001.md) Tomcat threads vs pool size |
| Transactions | [ST-TX-001](rules/ST-TX-001.md) no transaction or query timeout |
| Executors | [ST-ASYNC-001](rules/ST-ASYNC-001.md) `@Async` on the default unbounded queue, [ST-ASYNC-002](rules/ST-ASYNC-002.md) executors with unbounded queues or threads |
| HTTP clients | [ST-HTTP-001](rules/ST-HTTP-001.md) clients without timeouts, [ST-HTTP-002](rules/ST-HTTP-002.md) Feign on the default 60 s read timeout |
| Resilience4j | [ST-R4J-001](rules/ST-R4J-001.md) retry without backoff or jitter, [ST-R4J-002](rules/ST-R4J-002.md) circuit breaker blind to slow calls |

Every finding is read by hand against your code and configuration before it goes into the report, the way the
[corpus run](corpus/2026-11-corpus-report.md) was reviewed (199 findings in 20 public repositories, 1 false
positive). Modules the check reports as *not evaluated*, for example because their configuration lives in a Config
Server or the pool is built in code, are reviewed by hand from the values you give us, and marked as such.

**2. Runtime behaviour in staging: a two-week `advise` run.** You add the [runtime starter](starter.md) to the
services in scope, in its default `advise` mode, as described for [design partners](design-partners.md). It watches
every HikariCP pool and every `ThreadPoolTaskExecutor` and explains, with evidence, when a pool should be raised,
held or lowered, or an executor resized. In `advise` mode nothing is changed: there is no code path that calls a
setter, and the endpoint has no write operation. A healthy service may produce no recommendation in two weeks; that
is a result too, and the report says so.

`apply` mode is not part of the audit. It is experimental and opt-in: it meets 5 of its 6 pre-registered bars, and
the missing one is a production user
([iteration-4 brief §2](delivery/iteration-4-brief.md#2-pre-registered-bar-for-leaving-experimental-posre-recorded-before-any-load-test-code)).

## What you receive

- **A written report**, per service: every confirmed finding with its file and line, why it matters for your
  traffic, the fix, and an order to apply the fixes in. Findings we judged acceptable for your case are listed with
  the reason.
- **The proposed changes as a patch or pull request** against your repository. You review and merge them; we do not
  push to your branches.
- **A `springtune.yml`** with your databases, replica sources and agreed suppressions (each with its reason), and
  the check wired into your CI (Maven, Gradle or the GitHub Action), so the same problems fail the build next time.
- **The staging run's results**: each recommendation with its evidence, whether we agree with it, and what we would
  change; plus what could not be measured and why (for example a missing Micrometer meter).
- **One review call** to walk through the report with your team.

Static part only (no staging environment): everything above except the staging results.

## How long it takes

About three weeks of calendar time (a proposed schedule: no audit has been delivered yet):

- **Days 1 to 3:** a kickoff call, then the static check and its review. You get the first findings before the
  staging run ends.
- **Days 1 to 14:** the `advise` run in staging. Your team's setup is about 30 minutes per service: add the
  dependency, expose the endpoint, optionally set a connection budget.
- **The week after day 14:** the report, the patch and the review call.

## What access is needed

All read-only. Nothing in production, and no writes anywhere except the pull request you choose to merge.

- **Read access to the repositories in scope** (a read-only collaborator account, or a copy of the code).
- **The configuration values that are not in the repository**, with secrets removed: Config Server or Nacos
  properties, environment variables that set pool, thread or timeout values, and the Helm values or manifests that
  set replica counts.
- **Database limits:** `max_connections` (and any per-role connection limit), and the idle timeout of the database
  or proxy in front of it.
- **For the staging run:** the output of `GET /actuator/tuning/report` (0.4.2 and later) or `GET /actuator/tuning`,
  sent by you, at a few points during the two weeks. Read access to the endpoint itself is optional; secure it as you
  secure your other actuator endpoints.

SpringTune itself sends nothing anywhere: no telemetry, no phone-home. The report endpoint is built from an
allowlist, and pool and bean names, principals and exception texts are never copied into it
([what is kept and dropped](starter.md#shareable-report-get-actuatortuningreport-after-041)). Read it before you send
it.

## How to ask

Open the issue form
[*Feature: fleet view / approvals / cross-service budget / audit*](https://github.com/pvgiang/spring-tune/issues/new?template=4-fleet-approvals-budget-audit.yml),
tick *Something else*, and write "audit" and a line about your services in *The problem today*. The issue is public:
describe your setup in general terms only, and use the optional contact field if you prefer to continue elsewhere
(for example "DM on LinkedIn"). Nothing in the form commits you to anything.

## Why we offer it

Two reasons, stated plainly. An audit is useful on its own, and it is the fastest way for us to learn whether teams
will pay for help with these problems. Audit requests arrive through the same form as requests for fleet view and
approvals, so they are counted in gate 3 of the [adoption gates](adoption/gates.md) (the paid trigger), and nothing
else about you is counted. With your written agreement, and only then, an anonymised summary of what we found may
become a case study.
