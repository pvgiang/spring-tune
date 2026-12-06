# Roadmap to the business goal (written 2026-11-24, week 3)

> Input: the [plan](business-and-implementation-plan.md) (§1–20), the [roadmap](roadmap.md), iteration briefs 1–7,
> [gates](adoption/gates.md), and a check of the code and of live state on 2026-11-24.
> Week 0 = 2026-11-02 (first commit). Week *n* starts 2026-11-02 + 7·*n* days.

## 1. The business goal, made concrete

The plan (§8, §18, §19) defines the end state as **1.0 paid pilot at week 48 (2027-10-04)**:

> At least one paying team runs `springtune-controller` (fleet view + cross-service connection budget + approve &
> apply with rollback) on its own services, under a commercial licence.

It is reached only through the §9 gates, in order:

| Gate | Threshold | Planned decision date |
|---|---|---|
| G1 CI check has pull | 10+ named teams, rule requests arriving | checkpoint week 12, decided at week 28 |
| G2 Recommendations trusted | ≥ 30% accepted, from 10+ reports by 3+ teams | week 28 (2027-05-17) |
| G3 **Paid trigger** | 3+ teams ask for fleet, approvals, budget or audit; 1+ agrees to a paid pilot | week 28. **Starts the controller** |
| G4 Autonomy wanted | repeated unedited acceptance on one knob | after 1.0 |

**Fallback goal** (plan §9, §10): if G3 has not fired by week 28, the revenue goal becomes *paid Spring
production-readiness audits delivered with the tool*. The OSS stays as a portfolio asset.

## 2. Where we stand (checked 2026-11-24)

### Engineering: well ahead of the plan

In 3 weeks the repository has delivered what the plan scheduled for weeks 0–18:

| Plan phase | Planned by | Status |
|---|---|---|
| 0 Foundations (§14) | week 2 | Done. Central publishing, CI matrix (JDK 17/21/25, Boot 3.5 + 4.1), Dependabot, OpenSSF Scorecard. **Missing:** docs site, CLA bot |
| 1 CI check 0.3 (§15) | week 8 | **Done.** 13 rules (`ST-HIKARI-001…005`, `TOMCAT-001`, `ASYNC-001/002`, `HTTP-001/002`, `TX-001`, `R4J-001/002`), CLI, Maven + Gradle plugins, SARIF, GitHub Action, corpus report (1/199 FP) |
| 2 Starter 0.4–0.5 (§16) | week 18 | **Mostly done.** observe/advise/apply, 5 recommendation rules (`ST-REC-HIKARI-001…004`, `ST-REC-EXEC-001`), guarded apply with auto-revert (**experimental**, 5 of 6 bars), adaptive limiter, JMH numbers, PetClinic load runs, `/report` + feedback form |
| 3 Adoption (§17) | weeks 12–28 | Instruments built (issue forms, labels, gates collector, Grafana, launch kit, 4 deep dives). **The launch has not been posted** |
| 4 Paid controller (§18) | weeks 24–48 | Not started (correctly, it is gated) |

Releases: 0.1.0, 0.3.0, 0.4.0, 0.4.1, 0.4.2. `main` is 0.4.3-SNAPSHOT, and CI, nightly, Scorecard and post-release
smoke are all green.

### Market: zero signal

| Signal (latest collector snapshot 2026-11-23 + live) | Value |
|---|---|
| Outside stars / forks / issues | **0 / 0 / 0** (2 stars, both the maintainer's own accounts) |
| Action users | 0 |
| Unique visitors (14 days) | 1 (the maintainer). The only referrer is `github.com` |
| Release downloads | 287. All of them are our own CI ([gates](adoption/gates.md#release-downloads-and-clones-are-our-own-ci)) |
| Design partners, feedback reports, paid signals | 0, 0, 0 |
| Launch log | empty: nothing posted on r/java, Show HN, dev.to or a JUG |

**The honest reading:** the product has been ready to launch since 0.4.1 (2026-11-09), and since then two more
iterations of engineering have gone in with no outside user. **The critical path to the business goal is now
distribution, not code.** Every gate starts counting only after the first post.

### New facts found in this check

1. **0.4.2 is now on Maven Central** (`springtune-check-cli/0.4.2/` returns 200). Iteration-7 human step H1 is done,
   so the install-line sweep (`scripts/release/sweep-install-version.sh 0.4.1 0.4.2`) is unblocked. The launch
   checklist fails L1 until it runs.
2. **The iteration-7 stargazers fix did not work in CI.** The 2026-11-23 snapshot, now on `github.token`, still
   shows `stargazers.available=false` (HTTP 403). Root cause: since July 2026 GitHub lists stargazers only to
   repository admins and collaborators. Fixed on branch `claude/launch-prep-0.4.2`: the collector tries the gh
   credentials, then `GATES_TOKEN`, and otherwise records the public count and weekly history. In that last case
   "stars with company" is collected only by a local run with the owner's login.
3. Launch checklist: 11 PASS and 2 FAIL. L1 is the sweep. L8 is four `github.com/…/blob` links that returned 503
   from this sandbox, which is probably transient. Re-check them from a normal network.

## 3. Everything that remains, by area

### A. Human-only steps (block everything downstream)

| # | Step | Blocks |
|---|---|---|
| A1 | **Post the launch** (r/java, Show HN, dev.to, one JUG/newsletter) from [launch/checklist.md](launch/checklist.md) | G1, G2, G3: all gates |
| A2 | Fill the launch log at 24 h and 7 d | measuring the launch |
| A3 | Run *Release → Run workflow* for 0.4.3 (the first stamped tag) | proof that the Action tag runs its own CLI |
| A4 | Renew `GATES_TOKEN` before it expires; copy the owner-only Central download stats monthly | G1 data |
| A5 | Open one real `feedbackUrl` logged in and check that the prefill renders | G2 reports |
| A6 | Business setup before any paid pilot: legal entity or invoicing route, commercial licence text, CLA bot (needed before taking outside code you will relicense) | G3 → pilot |

### B. Adoption (the critical path)

- Launch posts (A1), then **one deep dive every 2 weeks**. Four are written; the next candidates are `ST-ASYNC-001`
  and `ST-HIKARI-004` (connection budget).
- A standalone "broken-config" demo repository (today it lives under `examples/`).
- Docs site: MkDocs on GitHub Pages, one page per rule. It was cut in iterations 5–7 for lack of evidence; build it
  once G1 shows any pull, because it is what search traffic lands on.
- **Recruit 3–5 design partners** for a 2-week advise run in staging ([design-partners.md](design-partners.md)).
  Sources: launch commenters, issue authors, stargazers with a company, JUG contacts, and **audit customers** (C below).
- **Start the audit offer now, not as a week-28 fallback.** A fixed-price "Spring production-readiness audit" is
  the fastest route to the first conversation with a paying team, to design partners, and to G3 evidence.

### C. Open-source product gaps (build only when an issue or a partner asks)

| Area | Remaining | Source |
|---|---|---|
| Check | Multiple or custom datasource prefixes ("planned") | check.md limitations |
| Check | Env vars, `spring.config.import`, config server, Helm templates, Kotlin sources, symbol resolution | check.md limitations |
| Check | Kafka listener concurrency and cache rules from plan §1 | cut in iteration 4 until a request arrives |
| Starter | `@Tunable(min,max,default,owner)` user knobs (plan §16): **not built** | plan §16 |
| Starter | Tomcat thread adapter, Resilience4j and Kafka read-only adapters (plan §16 table): **not built**; only HikariCP and executor | plan §16 |
| Starter | Apply leaves "experimental": bar 1 needs a design partner running advise in production | iteration-4 brief §2 |
| Starter | HIKARI S3 false INCREASE (the pool is not the bottleneck). Next attempt: P_share from one histogram snapshot, new pre-registration, fresh runs | iteration-7 §9.3 |
| Starter | Apply reaches one pod only; changes and audit are in memory; budget is per pool | resolved by the controller (E) |
| Limiter | WebFlux with virtual threads, Jetty/Undertow untested | limiter.md |
| Release | R5 (four-part version refused late), L13 (snapshot age check), actionlint on `gates-collect.yml`, H-number prefix clash, **stargazers 403 in CI** (finding 2) | iteration-7 §9 + this check |
| Benchmarks | Plan §6 exit: PetClinic **plus one design-partner service** write-up | plan §6 |

### D. Gate review and the go/no-go (week 28)

Score G1–G3 in [gates.md](adoption/gates.md). Go to E only if G3 fires.

### E. Paid controller (private repo, entirely unbuilt), plan §18

1. Agent sync protocol in the starter (outbound HTTPS, `/v1/agents/{id}/sync`, desired state, local guardrails
   win) plus controller inventory (services, instances, knobs, datasource fingerprint).
2. Fleet view UI: services × knobs × findings × recommendations, with history.
3. Cross-service connection budget, grouped by datasource fingerprint, recomputed as replicas scale.
4. Approve & apply fleet-wide: review queue → canary → Prometheus/OTel verification → roll out or roll back.
5. Governance: OIDC SSO, RBAC, append-only audit, Slack/Teams, freeze windows.
6. Packaging and licensing: Docker, Helm, Flyway, signed offline licence (JWT), free non-prod licence.
7. Tests: agent-protocol contract tests across starter versions, k3d e2e with shared PostgreSQL, rollback on an
   injected regression, controller-down chaos.
8. Autonomous mode per knob: only after G4, so after 1.0.

## 4. Phased roadmap to the goal

| Phase | Weeks (dates) | Goal | Work | Exit |
|---|---|---|---|---|
| **P1 Launch** | 3–5 (Nov 24 – Dec 13, 2026) | Get the first outside eyes | Sweep 0.4.1→0.4.2 (and fix the launch-post checksum by hand); fix the stargazers 403; release 0.4.3 by dispatch (A3); **post the launch (A1)**; fill the launch log (A2). **Feature freeze** until the first post is out | Launch log filled; referrers other than `github.com` |
| **P2 Pull** | 5–12 (Dec 7 – Jan 31, 2027) | First teams and first conversations | Deep dive every 2 weeks; reply to every comment and issue within 24 h; fix false positives as regression tests; build rules only from `rule-request` issues; publish the audit offer page; personally ask 20–30 Spring teams (JUGs, LinkedIn, launch commenters) for a 2-week staging advise run | **Week-12 checkpoint (2027-01-25):** ≥ 3 named outside teams, ≥ 1 issue from outside, ≥ 1 design partner confirmed. If 0 teams: rewrite the positioning and channel before any code |
| **P3 Trust** | 10–28 (Jan – May 2027) | Prove recommendations are worth acting on | Design partners run advise in staging, then production; collect `/report` feedback; fix the S3 hold check against a new pre-registration; release 0.5: apply leaves experimental if all 6 bars are met; benchmark write-up with one partner service; docs site once G1 > 3 teams; first 1–3 paid audits; start the CLA bot and draft the commercial licence | 10+ feedback reports from 3+ teams; G1 at 10+ teams; listen for G3 asks |
| **Gate review** | 28 (2027-05-17) | Go / no-go for paid | Score G1–G3 honestly | **G3 fired → P4.** Not fired → audits become the business; OSS in maintenance mode, plus the content cadence |
| **P4 Controller MVP** | 24–40 (Apr 19 – Oct 3, 2027; starts at week 24 only if G3 is clearly coming) | Pilot beta for the paying team | E1–E4: agent sync + inventory (24–27), fleet view (28–31), cross-service budget (32–34), approve & apply with canary and rollback (35–40). Scope driven by the pilot customer | Pilot customer uses fleet + budget on its staging fleet |
| **P5 1.0 paid pilot** | 40–48 (Aug 9 – Oct 4, 2027) | **Business goal** | E5–E7: SSO/RBAC/audit/notifications, Helm, licence keys, onboarding guide, e2e + chaos tests | **1 paying pilot live on 1.0** |
| P6 After 1.0 | 48+ | Scale | Autonomous mode per knob (after G4), Team-tier pricing test, hosted controller (springtune-cloud) | Paying teams beyond the first |

The pre-work allowed before G3 is a **design note** for the agent sync protocol, so P4 can start fast. It ships no code.

### What "done" looks like at each date

- **2026-12-13:** launched, 0.4.3 released, collector complete.
- **2027-01-25:** at least 3 outside teams and 1 design partner, or a documented repositioning.
- **2027-05-17:** 10+ teams, ≥ 30% acceptance, and 3 paid asks. Otherwise the business is audits.
- **2027-10-04:** first paid pilot on controller 1.0.

## 5. Risks to the goal, ranked

| # | Risk | Evidence today | Mitigation |
|---|---|---|---|
| 1 | **Building instead of distributing** | 7 iterations, 0 outside users, launch ready since 2026-11-09 but unposted | Feature freeze until A1; each iteration names one adoption deliverable first |
| 2 | Willingness to pay never shows | 0 paid signals (expected before launch) | Audits from P2 on as a parallel revenue and discovery channel |
| 3 | Solo bandwidth when the controller starts | Plan §18 is ~24 weeks of work | Scope P4 to exactly what the pilot customer will pay for; Angular UI can start as a server-rendered page |
| 4 | Design partners will not run it in production | apply bar 1 is unmet | Advise is read-only; offer a hands-on audit in return for the staging run |
| 5 | False-positive or false-INCREASE erodes trust | S3 miss is open | Keep apply experimental; publish known limits as is done today |
| 6 | Gate data incomplete | stargazers 403 in CI | Fix in P1 |

## 6. This week (P1, in order)

1. `scripts/release/sweep-install-version.sh 0.4.1 0.4.2` (first update the launch post's checksum line to the 0.4.2
   jar's SHA-256), then `scripts/launch/verify-checklist.sh` until it shows 13 PASS.
2. Fix the collector's stargazers 403 in CI and prove it with a workflow run.
3. Release 0.4.3 via *Actions → Release → Run workflow* and check `action-tag` in *Post-release smoke*.
4. **Human:** sign the checklist and post the launch; record the URLs in the launch log.
