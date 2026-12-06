# Agent sync protocol (starter ↔ paid controller)

> **Design note, not implemented; gated by G3.** Nothing here exists in the code today. It is the only pre-work
> allowed before the paid-trigger gate ([roadmap-to-business-goal.md](../roadmap-to-business-goal.md) §3.E item 1
> and §4), written so P4 week 24 starts with decisions instead of questions. Every name, endpoint, property and
> number below is **proposed** unless it cites an existing class. Sources: plan
> [§8, §9, §16, §18](../business-and-implementation-plan.md), [architecture.md](../architecture.md),
> [starter.md](../starter.md), [roadmap.md](../roadmap.md) step 5.

## 1. Goal and non-goals

**Goal.** Let the starter (the *agent*) report its knobs, rule evaluations, recommendations and change audit to a
self-hosted controller, and receive *approved changes* back, so that one approval can reach many pods (removing the
0.4 limits "apply reaches one pod only", "audit is in memory", "budget is per pool"; roadmap.md step 5).

**Non-goals.**

- **No autonomous mode.** The controller never invents a change; it relays a human approval of a recommendation the
  agent itself produced (plan §4 trust ladder; autonomy is P6, after G4).
- **No inbound connection to pods.** The agent dials out over HTTPS; the controller has no address for a pod and
  never calls `/actuator/tuning` (plan §18 "agent-pull model").
- **No new write path.** A remote approval goes through the same guard and change controller as a local
  `POST /actuator/tuning` (`ApplyGuard`, `ChangeController`); local guardrails always win.
- Not a metrics pipeline: SLO verification across the fleet reads Prometheus/OTel directly (plan §18), not this
  protocol. Not a config store: changes stay ephemeral (`ApplyPlan.EPHEMERAL`); persistence remains the user's commit.

## 2. Transport

| Aspect | Proposal |
|---|---|
| Endpoint | `POST {springtune.controller.url}/v1/agents/{agentId}/sync`, JSON, `Content-Encoding: gzip` |
| Direction | Agent → controller only. One request carries the report; its response carries the desired state. No long poll, no websocket in v1 |
| Client | JDK `java.net.http.HttpClient` (no new dependency for the starter), own daemon thread; never the `TuningSampler` thread |
| TLS | HTTPS required; plain `http://` accepted only for `localhost`/`127.0.0.1` (tests). mTLS as a later option (plan §18 lists "mTLS or token") |
| Auth | `Authorization: Bearer <token>`. **One token per environment** (e.g. `staging`, `prod`), issued by the controller; the environment is derived from the token server-side, never trusted from the body, so a staging pod cannot receive prod approvals. Token from `springtune.controller.token` (env var in practice), never logged, never in the payload |
| Interval | `springtune.controller.interval` default 30 s, ±20 % jitter; an immediate extra sync after a local change reaches a final `ChangeAuditEntry.Outcome` |
| Timeouts | connect 5 s, whole request 10 s |
| Backoff | on network error, 5xx, 429: exponential from the interval up to 5 min, full jitter; honour `Retry-After`. 401/403: back off at the 5 min cap, one WARN per hour. 410 Gone: agent deregistered, stop until restart. 426: protocol too old, stop and WARN |
| Off switch | `springtune.controller.enabled=false` by default; nothing dials out unless the user sets the URL and token |

**Controller down.** The starter keeps running exactly as 0.4 does: sampling, advising, the local actuator, and a
change already in flight keeps being verified and, if it regresses, reverted locally (`Verification`,
`ChangeController`). Approvals not yet received are simply not applied; approvals already received but expired
(§5) are dropped. Audit entries wait in the existing bounded deque (`springtune.apply.audit-size`, 100) and are sent
when the controller returns; anything evicted meanwhile is reported as a gap (§4.3). Plan §18 chaos test: "agents
keep last known good values and keep working".

## 3. Agent identity and inventory

| Field | Source (today) | Notes |
|---|---|---|
| `agentId` (path) | proposed `springtune.controller.instance-id`, else `HOSTNAME` (the pod name on Kubernetes), else a random UUID | Stable for the pod's life |
| `bootId` | proposed: random UUID per process start | Binds approvals to one process (§5); runtime changes do not survive a restart |
| `service` | `spring.application.name` | Agent refuses to sync without it (one WARN) |
| `starterVersion`, `springBootVersion`, `javaVersion` | `TuningReport.starterVersion()`, `bootVersion()`, `Runtime.version()` | Same values as `springtune-report/1` |
| `mode` | `SpringTuneProperties.Mode` (`OBSERVE`/`ADVISE`/`APPLY`) | Controller only offers approvals to `APPLY` agents |
| `capabilities` | proposed: derived from `WritableKnob.Kind` and mode, e.g. `apply.hikari.maximumPoolSize`, `apply.executor`, `revert`, `freeze`, `serverLimit` | Controller never sends an intent the agent did not advertise |
| `components[]` | `TuningSnapshot.Component` (`id`, `samples`, `knobs: List<Knob>`) | `Knob` from `springtune-model`: `id`, `component`, `name`, `currentValue`, `defaultValue`, `min`, `max`, `unit`, `source` |
| `writableKnobs[]` | `TuningSnapshot.WritableKnobView` | configured vs effective value, `min`/`max`/`maxStep`, state, `cooldownUntil` |
| `budget` | `TuningSnapshot.Budget` (local `springtune.budget.*`, `perInstanceCap` from `model.ConnectionBudget`) | The controller's fleet budget (plan §18) replaces it later |
| `datasources[]` | proposed, per `HikariComponent` | `componentId`, `fingerprint`, `product`, `serverLimit{status, limit, checkedAt}` from `ServerConnectionLimit` (its free-text `detail` is not sent) |

**Datasource fingerprint** (proposed). The connection budget groups instances by database (plan §18), so two
services on the same PostgreSQL must produce the same value, without the URL leaving the pod.

1. Input: `HikariDataSource.getJdbcUrl()`, available on the data source `HikariComponent` already holds (not read
   by the starter today). If it is null (data source configured via `dataSourceClassName`), `fingerprint` is null
   and the controller asks for a manual mapping.
2. Normalise: drop credentials and every query/parameter part; keep scheme, lower-cased host list in sorted order,
   port (default per driver filled in), database name. `jdbc:postgresql://DB-1:5432/orders?ssl=true` →
   `postgresql://db-1:5432/orders`.
3. `fingerprint = base64url(HMAC-SHA256(fleetKey, normalised))`, first 16 bytes. `fleetKey` is a per-installation
   secret sent by the controller in the first sync response and cached in memory. A plain SHA-256 would be
   reversible by guessing internal hostnames; the HMAC keeps the value opaque to anyone who sees the payload but
   not the key. Username, password, `jdbc:` URL, host, IP and port never appear in clear.

Limits of this choice: a proxy (PgBouncer, RDS Proxy) or a DNS alias makes two URLs for one database look different,
or one URL for two databases look the same. `product` + `serverLimit.limit` help the operator spot mismatches; a
manual "same database" merge in the controller is the escape hatch (open question Q3).

## 4. Message schemas

### 4.1 Request (`springtune-sync/1`)

```json
{ "protocol": "springtune-sync/1", "agentId": "orders-7f9c-x2", "bootId": "…uuid…", "seq": 412,
  "sentAt": "2027-05-01T10:00:00Z", "ackedGeneration": 17, "auditCursor": "change-41",
  "inventory":       { "service": "orders", "starterVersion": "0.6.0", "mode": "APPLY", "capabilities": ["…"],
                       "components": [], "writableKnobs": [], "budget": {}, "datasources": [] },
  "observed":        { "generatedAt": "…", "signals": { "hikari:orders-pool": { "…": 0 } } },
  "evaluations":     [ /* RuleEvaluation */ ],
  "recommendations": [ /* Recommendation */ ],
  "applyPlans":      [ /* ApplyPlan */ ],
  "applyState":      { "enabled": true, "frozen": false, "changeInFlight": null },
  "intentResults":   [ { "intentId": "…", "status": "REFUSED", "code": "COOLDOWN", "changeId": null } ],
  "audit":           { "entries": [ /* ChangeAuditEntry */ ], "gap": false },
  "truncated":       [] }
```

| Block | Existing type it carries | Notes |
|---|---|---|
| observed state | `TuningSnapshot.Component.signals`, `Knob.currentValue` | Numbers only; inventory is re-sent only when its hash changes (`inventoryHash`, proposed) |
| findings | `RuleEvaluation` (`COLLECTING`, `NO_SIGNAL`, `QUIET`, `RECOMMENDING`) | The starter has no runtime `model.Finding`; `Finding` (with `fingerprint()`) is produced by `springtune-check` in CI. CI findings reach the controller by a separate upload (open question Q5), not this endpoint |
| recommendations | `model.Recommendation` (`ruleId`, `knobId`, `action`, `currentValue`, `recommendedValue`, `reason`, `evidence`, `confidence`, `relatedRuleIds`, `createdAt`) | `reason` is starter-generated text; sent (self-hosted controller), see §7 |
| apply plans | `ApplyPlan` (`commit`, `budget`, `sideEffects`, `persistence`) | Shown in the review queue so an approver sees the same arithmetic as a local operator |
| applied changes / audit tail | `ChangeAuditEntry` (`id`, `at`, `action`, `who`, `ruleId`, `knobId`, `before`, `after`, `outcome`, `verdict`, `code`, `reasons`, `evidence`, `finishedAt`, `capacityObtained`, `serverLimit`) | Entries after `auditCursor`, plus non-final (`VERIFYING`) entries again until final. Key: (`agentId`, `bootId`, `id`); `id` is `change-<n>` per process (`TuningReport.CHANGE_REF`). `gap: true` if entries were evicted before being acknowledged |

### 4.2 Response

```json
{ "protocol": "springtune-sync/1", "generation": 18, "auditAck": "change-43", "fleetKey": "…(first sync only)…",
  "nextSyncSeconds": 30,
  "desired": { "freeze": null,
    "intents": [ { "intentId": "…uuid…", "bootId": "…", "action": "apply", "ruleId": "ST-REC-HIKARI-001",
                   "knobId": "hikari.orders-pool.maximumPoolSize", "expectedCurrent": 10, "expectedTarget": 13,
                   "approvedBy": "alice", "approvalRef": "APR-88", "ttlSeconds": 300 } ] } }
```

An `apply` intent is **exactly** `ApplyGuard.ChangeRequest(action, ruleId, knobId, expectedCurrent, reason,
expectedTarget)`: the controller can approve a recommendation the agent made, at the value the agent proposed, and
nothing else. `revert` carries `knobId`; `freeze` carries a reason. The agent runs each through
`ChangeController.handle` with caller `controller:<approvedBy>` and reports the `ChangeResponse` code back in
`intentResults` on the next sync.

### 4.3 Versioning and compatibility

- `protocol` names the major version; the path carries the same (`/v1`). Within v1, changes are **additive only**:
  new optional fields, new enum values. Both sides are tolerant readers (ignore unknown fields).
- Unknown enum value or intent `action` at the agent: the intent is refused with `UNSUPPORTED_INTENT` (proposed new
  code), never guessed. Unknown values at the controller are stored raw and shown as such.
- Feature negotiation is by `capabilities`, not by version number comparisons.
- The controller supports every starter minor released in the last 12 months (at least the last 3 minors); older
  agents get 426 with the minimum version in the body. A breaking change means `/v2`, served alongside `/v1` for the
  same window.
- Fields copied from public records (`Recommendation`, `ChangeAuditEntry`, `RuleEvaluation`) are frozen by name
  for v1: renaming a record component in the starter needs a mapping, so the contract tests (§8) pin JSON, not Java.

## 5. Desired-state semantics

The plan's "controller stores desired knob values" (§18) is narrowed for the MVP: **desired state is a set of
approved intents, not target values.** A target-value reconciler would keep re-applying after a local revert and
fight the verification loop; an intent is applied at most once and then reported.

| Concern | Rule |
|---|---|
| Idempotency | Agent keeps the `intentId`s it has handled for this `bootId` (bounded, in memory); a repeated intent returns the stored result, never a second write |
| Restart | Each intent names the `bootId` it was approved for; a different `bootId` ignores it (`STALE_BOOT`, proposed). The restarted pod is back at its configured value, which the controller sees in the next inventory |
| Expiry | `ttlSeconds` counted from receipt on the agent's monotonic clock (no wall-clock skew); expired intents are dropped and reported `EXPIRED` |
| Ordering | `seq` increases per `bootId`; the controller ignores a request with a lower `seq`. `generation` increases per change of desired state; the agent echoes `ackedGeneration`. Intents in one response run in list order; at most one is in flight (`CHANGE_IN_FLIGHT` is a local rule), the rest wait for the next sync |
| Local guardrails | Every refusal in `ApplyGuard.Code` applies unchanged: `MODE_NOT_APPLY`, `DISABLED`, `FROZEN`, `COOLDOWN`, `STALE_EXPECTED_CURRENT`, `STALE_EXPECTED_TARGET`, `ABOVE_BUDGET_CAP`, `STEP_LIMIT`, `GROWTH_LIMIT`, `SERVER_LIMIT_UNKNOWN`, … The controller records the refusal; it **never retries automatically**. A human re-approves against a fresh recommendation |
| Local operator | A local `POST /actuator/tuning` still works; its audit entry reaches the controller with its own `who`. A pending intent then usually fails compare-and-set (`STALE_EXPECTED_CURRENT`), which is the intended outcome |
| Rollback signalling | The controller asks for a `revert` (knob) or `freeze` (process); both map to the existing actions. Local automatic reverts (`REVERTED`, `REVERT_FAILED`) are reported in the audit tail; the canary logic of P4 stops a rollout on any of them. A controller cannot unfreeze: a local freeze lasts until restart, as today |
| Freeze from the controller | Allowed (the safe direction); fleet freeze windows (plan §18 governance) are delivered as `desired.freeze` |

## 6. Canary fit

The controller decides which `agentId`s receive an intent (canary subset, then the rest after its own Prometheus
check). The agent knows nothing about canaries; its own verification still runs per pod and can still revert.

## 7. Privacy and security

**Never leaves the pod:** JDBC URLs, hosts, IPs, ports, usernames, passwords and any other `DataSource` property; SQL
text; exception messages and stack traces; environment variables and property values other than the knob values
listed in `Knob`; `ServerConnectionLimit.detail`; `TuningSnapshot.Apply.frozenReason` and `requiredRole`; the
controller token itself.

**Sent, unlike the public `springtune-report/1`:** service, component and knob ids (bean and pool names), and
`Recommendation.reason`, because the controller is the customer's own self-hosted system and the fleet view is
useless with pseudonyms. Free text written by people (`ChangeAuditEntry.why`, local `who`) is sent only with a
proposed `springtune.controller.send-operator-text=true` (open question Q4); without it, `who` is `local` and `why` is
omitted. The serializer is allowlist-based like `TuningReport` (copy known fields with a grammar check), not a
scrubber, and is tested with the same hostile fixture as `TuningReportAdviseWebTest`.

**Payload limits:** request at most 256 KiB uncompressed; if larger, drop in order `observed.signals`,
`evaluations`, `applyPlans`, oldest audit entries, and list what was dropped in `truncated`. At most 200
recommendations and 100 audit entries per request. Response at most 64 KiB and 20 intents; the agent rejects a
larger response whole. Any string field over 2 000 characters is cut.

**Other:** an agent token can only read and write its own environment's agents; the agent never follows redirects
to another host; the controller URL comes from configuration only, never from a response.

## 8. Contract tests (plan §18 "contract tests across starter versions")

1. **Golden fixtures per starter version**: each released starter writes a request fixture; the controller's
   reader must accept every fixture of a supported version (tolerant reader), and the agent's reader every response
   fixture of the current controller.
2. **Round trip of the types**: `Knob`, `Recommendation` (including the `HOLD`/`INCREASE`/`DECREASE` invariants of its
   constructor), `ChangeAuditEntry`, `ApplyPlan`, `RuleEvaluation` serialize and parse with identical values on Boot
   3.5 and 4.1 mappers.
3. **Intent → guard**: an `apply` intent produces the same `ChangeResponse` as the equivalent local `POST`, for every
   `ApplyGuard.Code`.
4. **Idempotency and restart**: replayed `intentId` writes once; intent for an old `bootId` is ignored; expired
   intent is dropped.
5. **Unknown fields/values**: extra fields ignored both ways; unknown `action` → `UNSUPPORTED_INTENT`, no write.
6. **Controller down (chaos)**: controller unreachable for 30 min during a verifying change: local revert still
   happens; audit delivered on reconnect; `gap` set when the deque overflowed.
7. **Privacy**: hostile fixture (pool `orders-db.prod.internal`, `jdbc:` URL, IP, exception text): no `jdbc:`, IPv4,
   credential or exception string in any request; fingerprint equal for two services on one URL, different for two
   databases.
8. **Limits**: oversize snapshot truncated in the documented order; oversize response rejected.
9. **Auth**: a staging token cannot read or address a prod agent (controller side, plan §18 authZ tests).

## 9. Proposed configuration

`springtune.controller.enabled` (false), `.url`, `.token`, `.instance-id`, `.interval` (30 s),
`.send-operator-text` (false). Nothing else changes in `SpringTuneProperties`.

## 10. Open questions for the pilot customer

1. **Q1 Target values beyond recommendations.** Is approving the agent's own recommendation enough for the pilot,
   or must the fleet budget be able to *lower* pools to values no local rule proposed? That needs a new guarded
   intent and is the largest change to this design.
2. **Q2 Persistence.** Changes stay ephemeral; is "controller shows the commit lines from `ApplyPlan.commit`" enough,
   or does the pilot expect a GitOps PR or Spring Cloud Config write?
3. **Q3 Datasource identity.** Do services reach the database through a proxy or DNS aliases? Is an HMAC
   fingerprint plus a manual merge acceptable, or do they want to name databases explicitly in config?
4. **Q4 Operator text.** May operator names and free-text reasons leave the pod to their own controller by default?
5. **Q5 CI findings.** Should `springtune-check` results (`model.Finding`) be uploaded from CI to the controller, and
   with which identity (same environment token, or a CI token)?
6. **Q6 Network.** Is outbound HTTPS from pods to an internal controller allowed, through which proxy, and is a
   bearer token enough or is mTLS required from day one?
7. **Q7 Instance identity.** Kubernetes pod names only, or also VMs/ECS where `HOSTNAME` is not unique?
8. **Q8 Fleet scale.** How many pods and how often? 30 s × N pods sets the controller's write load.
9. **Q9 Compatibility window.** Is "last 12 months / 3 minors of the starter" long enough for their upgrade cadence?
