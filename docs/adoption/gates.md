# Adoption gates: how they are measured

The [plan](../business-and-implementation-plan.md) §9 decides what gets built next with four gates. This page says
where each signal comes from, the exact query that counts it, and its value today. SpringTune has **no telemetry**
(see [below](#why-there-is-no-telemetry)), so every number here comes from public or owner-visible sources.

Snapshot: **2026-11-04**. Recount on the first working day of each month and append to the [log](#log).

## Gate table

| §9 gate | Signal | Source | How to count it | Threshold | Today |
|---|---|---|---|---|---|
| **1. CI check has pull** | Teams installing | Maven Central downloads of `springtune-check-engine` (every runner pulls it: CLI jar aside, Maven and Gradle plugins resolve it) | [central.sonatype.com](https://central.sonatype.com) → *Publishing* → *Namespaces* → `io.github.winkytek` → download statistics (owner only, monthly, unique IPs and downloads per artifact) | 10+ teams (see [teams](#what-counts-as-a-team)) | **n/a**: not on Central yet ([releasing](../releasing.md)) |
| | | Gradle Plugin Portal | Plugin page `plugins.gradle.org/plugin/io.github.winkytek.springtune`. As far as we know the Portal publishes no download counter; treat as unavailable until verified after the first publish | | **n/a**: not on the Portal yet |
| | | GitHub release assets (CLI jar, Maven zip) | `gh api repos/pvgiang/spring-tune/releases --jq '.[] \| {tag: .tag_name, d: [.assets[] \| {name, download_count}]}'`. **Not an adoption signal**: dominated by our own CI ([below](#release-downloads-and-clones-are-our-own-ci)) | | 162 on 2026-11-15 (`collect.sh`), dominated by our own CI; no download can be shown to be a user |
| | | GitHub Action users (public repos only) | `gh search code 'pvgiang/spring-tune' --extension yml --json repository --jq '[.[].repository.nameWithOwner] \| unique'` | | **0** known |
| | Stars from company-affiliated accounts | GitHub stargazers with a `company` | `gh api --paginate repos/pvgiang/spring-tune/stargazers --jq '.[].login' \| while read u; do gh api users/$u --jq 'select(.company != null) \| [.login, .company] \| @tsv'; done` | | **2** stars on 2026-11-15, both the maintainer's own accounts (`winkytek`, `pvgiang`): **0** from outside |
| | Rule requests arriving | Issue form *Rule request* | [`is:issue label:rule-request`](https://github.com/pvgiang/spring-tune/issues?q=is%3Aissue+label%3Arule-request) · `gh issue list --state all --label rule-request --json number --jq length` | at least 1 a month from outside the project | **0** |
| **2. Recommendations are trusted** | Accept rate of ST-REC-* recommendations | Issue form *Recommendation feedback* (outcome dropdown), triaged into an `outcome-*` label | accepted = `label:rec-feedback label:outcome-applied,outcome-edited,outcome-accepted`; all = `label:rec-feedback -label:invalid`; rate = accepted / all. Before triage: [`label:rec-feedback "rec-applied"`](https://github.com/pvgiang/spring-tune/issues?q=is%3Aissue+label%3Arec-feedback+%22rec-applied%22) and likewise `rec-edited`, `rec-accepted`, `rec-rejected`. Teams: the form's *Team* field (id `team`, added in iteration 6) names the team or organization of each report; count distinct values after merging spellings of one company by hand (see [teams](#what-counts-as-a-team)) | **≥ 30%**, judged only from **10+** reports by 3+ teams | **unknown** (0 reports) |
| **3. Paid trigger** | Unprompted requests for fleet view, approvals, cross-service budget, audit | Issue form *Feature: fleet view / approvals / cross-service budget / audit* | teams = `gh issue list --state all --label paid-signal --json author --jq '[.[].author.login] \| unique \| length'` (then merge authors from the same company by hand); paid pilot = `label:paid-signal label:pilot-paid` (before triage: [`label:paid-signal "pilot-paid"`](https://github.com/pvgiang/spring-tune/issues?q=is%3Aissue+label%3Apaid-signal+%22pilot-paid%22)) | **3+ teams** ask, **1+** agrees to a paid pilot | **0** teams, **0** pilots |
| **4. Autonomy is wanted** | Teams applying a recommendation without edits, repeatedly, on the same knob | *Recommendation feedback* with outcome *applied as recommended* | per recommendation: `label:rec-feedback label:outcome-applied "ST-REC-HIKARI-001" in:title` vs. `label:rec-feedback "ST-REC-HIKARI-001" in:title` | proposal: **10+** reports on one recommendation, **≥ 80%** applied as-is, by 3+ teams, none reverted | **unknown** (0 reports) |

Programme signal (plan §17 DoD, not a §9 gate; it feeds gates 2 and 4, which need reports from 3+ teams):

| Signal | Source | How to count it | Target | Today |
|---|---|---|---|---|
| Design partners identified (§17 DoD: 3–5) | [Design partners](../design-partners.md): teams that agreed to run the starter in advise mode in staging and report each recommendation | named teams that confirmed in writing (an issue or an email the maintainer can show); a team counts once however many people join | **3–5** | **0** |

Quality signal that guards gate 1 (not a §9 gate, but a rule nobody trusts brings no pull):

| Signal | Source | How to count it | Target | Today |
|---|---|---|---|---|
| False-positive rate per rule | Issue form *False positive* (rule ID in the title), plus the corpus run | confirmed FPs = `label:false-positive -label:invalid "ST-HIKARI-001" in:title`; rate = confirmed FPs / findings of that rule in the latest [corpus report](../corpus/2026-11-corpus-report.md) plus user reports | under 5% per rule; any confirmed FP becomes a regression test | **1 / 199** findings (0.5%) in the corpus; **0** issues |

Local signals a user can show us (they never leave their system): `springtune_recommendations`,
`springtune_changes_total{outcome}` and `springtune_limiter_requests_total{outcome}` in the
[Grafana dashboard](../grafana/README.md). A design partner sharing a screenshot of *Applied changes by outcome*
is the strongest evidence for gates 2 and 4 we can get without telemetry.

### What counts as a team

One GitHub organization, or one company named in an issue or profile. Several people from the same company are
one team. Download counts are **not** teams: a corporate Maven proxy (Nexus, Artifactory) downloads once for
hundreds of developers, and a CI farm without a cache downloads hundreds of times for one team. Use downloads as a
trend, and named teams (issues, Action users, stargazers with a company, design partners) for the threshold.

### Triage labels

Issue forms set only their own label, and only if it already exists. Create the labels once:

```bash
gh label create rule-request   --color 0e8a16 --description "Rule request (gate 1)"
gh label create false-positive --color d93f0b --description "Wrong finding; feeds the per-rule FP rate"
gh label create rec-feedback   --color 1d76db --description "Recommendation feedback (gates 2 and 4)"
gh label create paid-signal    --color 5319e7 --description "Fleet / approvals / budget / audit request (paid trigger)"
gh label create outcome-applied  --color c2e0c6 --description "Recommendation applied as recommended"
gh label create outcome-edited   --color c2e0c6 --description "Recommendation applied with another value"
gh label create outcome-accepted --color c2e0c6 --description "Agreed, not applied yet"
gh label create outcome-rejected --color f9d0c4 --description "Recommendation rejected"
gh label create pilot-paid       --color 5319e7 --description "Would pay for a pilot"
gh label create pilot-free       --color d4c5f9 --description "Would try a free pilot"
# 'bug' and 'invalid' already exist (GitHub defaults).
```

When triaging a *Recommendation feedback* or *fleet* issue, add the `outcome-*` or `pilot-*` label that matches
the dropdown. Labels can be corrected later; the free-text search on the bracketed tokens is only the fallback.

## Why there is no telemetry

The plan (§7, §17 step 1) proposed opt-in anonymous telemetry. Iteration 3 decided **not to build it**
([brief](../delivery/iteration-3-brief.md), challenge 15):

- **Zero users means zero data.** An opt-in channel with no installs measures nothing; issue forms and download
  statistics answer the same questions at this stage.
- **It is a liability to run.** A collector on a VPS is a service to secure, patch and keep up, and personal-data
  questions (GDPR) start with the first IP address it sees.
- **It contradicts the product.** SpringTune asks for trust to look at, and later change, production
  configuration. A tool like that "phoning home", even opt-in, is the first thing a security review flags.

**Revisit when gate 1 passes (more than 10 teams).** By then there are enough installs for aggregate counts to mean
something, and enough users to ask whether they want it.

### Rules any future telemetry must follow

1. **Off by default, everywhere.** Enabled only by an explicit `springtune.telemetry.enabled=true` (runtime) or
   `--telemetry` / `springtune.telemetry=true` (CI check). No distribution, sample or template turns it on.
   `DO_NOT_TRACK=1` and `SPRINGTUNE_TELEMETRY=false` always win.
2. **Counts, not content.** Allowed: rule IDs that fired and how often, suppression counts, recommendation IDs
   shown / applied / reverted, SpringTune, Spring Boot and Java versions, the runner (CLI, Maven, Gradle, Action,
   starter). Never sent: hostnames, IP addresses, application or service names, file paths, property values,
   source code, SQL, stack traces, principals or user names, environment variables, repository URLs.
3. **No stable identity.** At most a random installation ID, rotated at least monthly, never derived from
   hardware, host name, MAC address or repository. The collector drops source IP addresses at the edge and never
   stores them.
4. **Show before sending.** The exact payload is documented and versioned in this repository, logged once at
   startup when enabled, and printable without sending (`springtune telemetry --print`, `GET
   /actuator/tuning/telemetry`).
5. **Never in the way.** Fire-and-forget over HTTPS with a short timeout; never blocks startup or a build, never
   fails one, never retries in a loop, no third-party analytics SDK.
6. **Open and public.** The collector's source is in this repository, raw data is kept at most 13 months, and
   aggregates (with groups smaller than 5 installations removed) are published.
7. **A change to what is collected is a minor version bump** with a release-notes entry, and users who opted in
   to the old payload are not opted in to the new one automatically.

## Log

| Date | Central downloads (engine, month) | Release asset downloads (all) | Stars (with company) | Rule requests | Rec. feedback (accepted / all) | Paid-signal teams / paid pilots | FP issues (confirmed) |
|---|---|---|---|---|---|---|---|
| 2026-11-04 | n/a (not published) | 0 | 0 (0) | 0 | 0 / 0 | 0 / 0 | 0 (0) |
| 2026-11-09 (release-day baseline, [detail](#release-day-baseline-2026-11-09)) | published, stats owner-only: **pending** (human copies) | 0 | 0 (0) | 0 | 0 / 0 | 0 / 0 | 0 (0) |
| 2026-11-13 (first collector snapshot, [detail](#collector-snapshot-2026-11-13)) | stats owner-only: **pending** (human copies) | 122, **CI-dominated** (v0.4.1: 51 jar + 51 `SHA256SUMS` against 48 own CI jobs that fetched that pair, plus one that failed mid-download; [arithmetic](#release-downloads-and-clones-are-our-own-ci)) | 1 (with company: not collected, `stargazers` HTTP 403, iteration 7 row 6) | 0 | 0 / 0 | 0 / 0 | 0 (0) |

### Collector snapshot (2026-11-13)

From `snapshots.jsonl` on the `gates-data` branch (one line, `collected_at` 2026-11-13T08:17:01Z, written by the
first *Gates collector* run). Traffic covers the 14 UTC days 2026-10-30 to 2026-11-12.

| Signal | Value | jq on the snapshot line |
|---|---|---|
| Stars | 1 (`repository.stars`). Stars with a company: **not collected**: `stargazers` was `{"available": false, "reason": "gh: Resource not accessible by personal access token (HTTP 403)"}`, because the collector ran every section on `GATES_TOKEN` (fixed in iteration 7, row 6) | `.repository.stars`, `.stargazers` |
| Release asset downloads | 122 in total: v0.4.1 102 (`springtune-cli-0.4.1.jar` 51, `SHA256SUMS` 51, others 0), v0.4.0 20 (jar 12, `SHA256SUMS` 8), v0.3.0 0, v0.1.0 0. **CI-dominated, not users** ([arithmetic](#release-downloads-and-clones-are-our-own-ci)) | `.releases.total_downloads`, `.releases.releases[] \| [.tag, .downloads]` |
| Views | 85, 2 unique | `.traffic.views \| [.count, .uniques]` |
| Clones | 1,055, 82 unique. **CI-dominated, not users** (817 own CI jobs in the window, [arithmetic](#release-downloads-and-clones-are-our-own-ci)) | `.traffic.clones \| [.count, .uniques]` |
| Referrers | `github.com` only (8 views, 1 unique): no launch channel yet | `.traffic.referrers` |
| Action users | 0 (code search, this repository excluded) | `.action_users.count` |
| Issues | 0 (no issue in any state; every gate label 0) | `.issues.total_issues` |

The two unique viewers are not outside interest: the most viewed paths are the overview, `/pulls`, `/branches` and
single Actions runs (`.traffic.paths`), which is how the maintainer works on the repository.

**Live values on 2026-11-15** (queried around 11:00 UTC with the session's `gh` login; not a collector snapshot):

| Signal | Value | Query |
|---|---|---|
| Stars | **2**, both the maintainer's own accounts: `winkytek` (starred 2026-11-09T11:16:22Z), `pvgiang` (2026-11-15T06:34:22Z). **0** from outside | `gh api -H "Accept: application/vnd.github.star+json" repos/pvgiang/spring-tune/stargazers --jq '.[] \| [.user.login, .starred_at]'` |
| Release asset downloads | 162: v0.4.2 5 (one each of its five assets), v0.4.1 128 (jar 63, `SHA256SUMS` 63), v0.4.0 23, v0.3.0 3, v0.1.0 3 | `scripts/gates/collect.sh` → `.releases.releases[] \| [.tag, .downloads, .own_ci_runs_since]` |
| Own workflow runs since each release (`own_ci_runs_since`) | v0.4.2 1, v0.4.1 51, v0.4.0 75, v0.3.0 94, v0.1.0 110 | same |
| Repository | public; description and topics (`hikari`, `java`, `misconfiguration`, `spring-boot`) set; 0 forks | `gh api repos/pvgiang/spring-tune --jq '[.visibility, .description, .topics, .forks_count]'` |

### Release-day baseline (2026-11-09)

0.4.0 reached Maven Central on 2026-11-09. Values fetched with `gh api` on 2026-11-09 around 04:45 UTC, before any
launch post. Everything below is zero, which is the point: launch effects are measured against this row.

| Signal | Value | Query |
|---|---|---|
| Repository visibility | **private** (launch blocker: see the [launch checklist](../launch/checklist.md)) | `gh api repos/pvgiang/spring-tune --jq .visibility` |
| Stars / forks / watchers | 0 / 0 / 0 | `gh api repos/pvgiang/spring-tune --jq '[.stargazers_count, .forks_count, .subscribers_count]'` |
| Open issues | 0 (the 6 items the issues API returns are PRs #1–#6, all closed) | `gh api 'repos/pvgiang/spring-tune/issues?state=all' --jq '.[] \| [.number, .state, (.pull_request != null)]'` |
| Issues by label (all states) | `rule-request` 0, `false-positive` 0, `rec-feedback` 0, `paid-signal` 0 | `gh api 'repos/pvgiang/spring-tune/issues?state=all&labels=<label>' --jq length` |
| Release assets, v0.4.0 (2026-11-08) | `springtune-cli-0.4.0.jar` 0, `springtune-maven-repo-0.4.0.zip` 0, `SHA256SUMS` 0, `LICENSE.txt` 0 | `gh api repos/pvgiang/spring-tune/releases --jq '.[] \| .tag_name as $t \| .assets[] \| [$t, .name, .download_count]'` |
| Release assets, v0.3.0 (2026-11-05) | `springtune-cli-0.3.0.jar` 0, `springtune-maven-repo-0.3.0.zip` 0, `SHA256SUMS` 0, `LICENSE.txt` 0 | same |
| Release assets, v0.1.0 (2026-11-03) | `springtune-cli-0.1.0.jar` 0, `springtune-maven-repo-0.1.0.zip` 0, `SHA256SUMS` 0 | same |
| Maven Central | published (`io.github.winkytek.springtune:*:0.4.0` resolves from repo1.maven.org); download stats owner-only: **pending** | human: central.sonatype.com → Namespaces → `io.github.winkytek` |
| Gradle Plugin Portal | not listed; `plugins { id("io.github.winkytek.springtune") version "0.4.0" }` resolves because the Portal proxies Maven Central | post-release smoke run [42563268215](https://github.com/pvgiang/spring-tune/actions/runs/42563268215) |
| GitHub Action users (code search) | 0 | `gh api 'search/code?q=%22pvgiang%2Fspring-tune%22+extension%3Ayml' --jq .total_count` |
| Traffic (views, clones, referrers) | not readable with the session token (HTTP 403); needs the fine-grained PAT ([brief](../delivery/iteration-5-brief.md) row 12) | `gh api repos/pvgiang/spring-tune/traffic/views` |

Note: right after this snapshot, the corpus re-run downloaded `springtune-cli-0.4.0.jar` and `SHA256SUMS` of
v0.4.0 once each through the API (around 04:47 UTC). If those two counters read 1 later, that is this download,
not a user.

## Release downloads and clones are our own CI

Neither release asset downloads nor clones are an adoption signal, and no threshold uses them. Named teams
(issues, form reports, Action users, stargazers with a company, design partners) are the only threshold signals.

- **Release assets.** Three CI jobs download the CLI jar and `SHA256SUMS` from the GitHub release on purpose,
  because the download-and-verify path is what they prove: `action-checksum` and `demo` (`uses: ./` with the
  Action's default version) on every push and pull request, and `published-action` (`uses:
  pvgiang/spring-tune@vX.Y.Z`) on pushes to `main`, weekly and on demand. The jar and `SHA256SUMS` of v0.4.1
  having the same count (51 / 51) is that pair being fetched together.
- **Clones.** Every job that runs `actions/checkout` clones the repository, and so does every agent session.

The collector writes, per release, `own_ci_runs_since` (this repository's workflow runs, all workflows, created
since the release's `published_at`) and `downloads_per_own_ci_run`, so the counter is never read alone.

**Arithmetic for the 2026-11-13 snapshot.** Counted from the Actions API: for every *CI* run created between
v0.4.1's `published_at` (2026-11-09T11:07:21Z) and the snapshot (2026-11-13T08:17:01Z), the jobs that ran
(`gh api repos/pvgiang/spring-tune/actions/runs/<id>/jobs`), and the release version each downloading job fetched
at that commit (`VERSION` of `action-checksum` in `ci.yml` and the `version` default of `action.yml` for `demo`,
read with `gh api repos/pvgiang/spring-tune/contents/<file>?ref=<head_sha>`; the pinned tag for
`published-action`).

| | Runs / jobs | v0.4.1 jar + `SHA256SUMS` fetched |
|---|---|---|
| All own workflow runs in the window | 41 (CI 29, Content check 8, Nightly 3, Gates collector 1) | |
| CI runs at commits pinned to 0.4.1 (`claude/iteration-6` pushes and its pull request, and `main` at 18ff9de) | 24 | `action-checksum` 23 + `demo` 24 + `published-action` 1 = **48** complete pairs, plus one `action-checksum` job (run 42638709344) whose download step failed ("unexpected end of JSON input"), so it fetched at most the jar: **48 to 49** |
| Counter in the snapshot | | **51** pairs |
| Residual | | 51 − 48 = **2 to 3** pairs, not attributable (local sessions also download releases; nothing shows a user) |

The counter does not reconcile exactly with our own jobs either: by the same count, the CI runs at 0.4.0-pinned
commits in that window ran 37 downloading jobs (`action-checksum` 16, `demo` 16, `published-action` 5), while
v0.4.0's counter reads 12 (jar) / 8 (`SHA256SUMS`). Why GitHub counted fewer is not known. Either way a residual
cannot be read as outside downloads.

**Clones in the same snapshot** (traffic window 2026-10-30 to 2026-11-12): 1,055 clones, 82 unique, against
**817** jobs of our own workflow runs that ran in those days (112 runs; skipped jobs excluded). From 2026-11-03 to
2026-11-07 the daily clones (69, 70, 95, 8, 47) equal or nearly equal the jobs that ran (68, 68, 95, 8, 47). The
rest (1,055 − 817 = 238, mostly on 2026-11-10 and 2026-11-11) is not attributed; agent sessions clone the
repository too. Each fresh runner counts as a unique cloner, so the 82 uniques are not people either.

## Launch log

One row per post. Fill *24 h* and *7 d* at those times after posting (score = upvotes or points; for dev.to,
reactions). *Referrer delta* = views from that channel's domain in the traffic collector's referrers, 7 d after
minus the day before. Stars and release downloads in the same window go in the last column so the channels can
be compared.

| Channel | URL | Posted at (UTC) | 24 h score / comments | 7 d score / comments | Referrer delta (7 d views) | Stars / downloads delta (7 d) | Notes |
|---|---|---|---|---|---|---|---|
| r/java | | | | | | | |
| Show HN | | | | | | | |
| dev.to | | | | | | | |
| JUG / newsletter | | | | | | | |

## Collector

GitHub keeps traffic (views, clones, referrers, popular paths) for **14 days only**, and referrers are the only way
to see which launch channel worked. [`scripts/gates/collect.sh`](../../scripts/gates/collect.sh) records it, with
every other signal above that GitHub can give, in one JSON snapshot;
[`gates-collect.yml`](../../.github/workflows/gates-collect.yml) runs it weekly (Monday 06:41 UTC, and *Actions →
Gates collector → Run workflow*) and appends the snapshot to the orphan branch **`gates-data`**
(`snapshots/<collected_at>.json` plus one line in `snapshots.jsonl`). The branch is created on the first run. It never
touches `main`.

The workflow has **two jobs**, so the personal access token and the write permission never meet in one job
(iteration 6, [brief](../delivery/iteration-6-brief.md) row 10):

| Job | Permissions | Secrets it sees | Does |
|---|---|---|---|
| `collect` | `contents: read`, `issues: read`, `actions: read` | `github.token` (`GH_TOKEN`, every section); `GATES_TOKEN` if set, which `collect.sh` passes to two calls only: traffic and code search | runs `collect.sh`, writes the run summary, uploads the snapshot as the artifact `gates-snapshot` (`actions/upload-artifact` pinned by commit SHA, kept 7 days) |
| `store` (`needs: collect`) | `contents: write` | `github.token` only | downloads `gates-snapshot`, checks out `scripts/gates` (no credentials kept), **validates** the snapshot with [`validate-snapshot.sh`](../../scripts/gates/validate-snapshot.sh), then appends it to `gates-data` with the explicit refspec `HEAD:refs/heads/gates-data` |

Validation in `store` (`scripts/gates/validate-snapshot.sh`; any failure stops the push): the file exists and is
under 1 MB; it holds exactly one JSON value (`jq --slurp`), a JSON object whose top-level keys are exactly the ones `collect.sh` writes (`schema`,
`collected_at`, `repo`, `auth`, `repository`, `stargazers`, `issues`, `releases`, `action_users`, `traffic`,
`not_collected`); `schema` is 1; `collected_at` is an ISO 8601 UTC instant (`YYYY-MM-DDTHH:MM:SSZ`, which also names
the file); `auth` is an object that names, as a string, the token of each of the six sections (`repository`,
`stargazers`, `issues`, `releases`, `action_users`, `traffic`) and nothing else; the six signal sections are
objects; unless `releases` is unavailable, every release has `own_ci_runs_since` and `downloads_per_own_ci_run`
(each a number or null); and `not_collected` is an array. Snapshots written before iteration 7 (a string `auth`,
no `own_ci_runs_since`, such as the 2026-11-13 one) fail this check; they are already stored and are not re-pushed. A compromised or buggy `collect` step can therefore only push a small, well-formed
snapshot, never other files or refs; and a leaked write token in `store` cannot read traffic. Both jobs keep the
`github.repository == 'pvgiang/spring-tune'` guard, so forks do nothing, and share the `gates-collect` concurrency
group. Proven by reading the YAML and by actionlint 1.7.7 (clean); the validation was run locally against a real
`collect.sh` snapshot and against broken ones (bad or missing `collected_at`, an extra key, an array, non-JSON,
over 1 MB, a section of the wrong type), all refused. A real run on GitHub is human step H4.

| Snapshot field | Source | Feeds |
|---|---|---|
| `repository` | `repos/{repo}`: stars, forks, watchers (subscribers), description, topics | gate 1 trend |
| `stargazers` | `repos/{repo}/stargazers` with `starred_at` (star+json media type); `company` from each profile (newest 300); `profile_lookups_failed` counts profiles that could not be read (their company is unknown, not "none") | gate 1: stars with a company; spikes line up with the launch log |
| `issues.by_label` | `repos/{repo}/issues?state=all` (pull requests dropped), per label: `rule-request`, `false-positive`, `rec-feedback`, `paid-signal`, `outcome-*`, `pilot-*`; each issue with `created_at`, `author`, `author_association`; `from_outside` excludes OWNER, MEMBER, COLLABORATOR | gates 1 to 4, FP rate |
| `releases` | `repos/{repo}/releases`: `download_count` per asset, per release, and the total; per release `own_ci_runs_since` (`repos/{repo}/actions/runs?created=>=<published_at>`, `total_count`) and `downloads_per_own_ci_run` | not a gate signal: dominated by our own CI ([above](#release-downloads-and-clones-are-our-own-ci)) |
| `action_users` | `search/code`, `q=pvgiang/spring-tune@ path:.github/workflows`, this repository excluded | gate 1: named teams |
| `traffic` | `traffic/views`, `traffic/clones` (per day), `traffic/popular/referrers`, `traffic/popular/paths` | launch log referrer delta |

Not collected (copy by hand, see the [gate table](#gate-table)): Maven Central download statistics (owner-only) and
the Plugin Portal (no counter).

**Tokens.** Without a secret the job runs on `GITHUB_TOKEN`, and the snapshot says so:
`"traffic": {"available": false, "reason": "traffic: unavailable (no GATES_TOKEN)"}`; the run shows a notice.
`GITHUB_TOKEN` may also be refused by code search, or see only this repository, in which case `action_users` is
recorded as unavailable. **Human step:** create a fine-grained personal access token (*Settings → Developer settings
→ Fine-grained tokens*), resource owner `pvgiang`, *Only select repositories*: `spring-tune`, permissions
**Administration: Read-only** (traffic), Issues: Read-only, Metadata: Read-only; store it as the repository secret
`GATES_TOKEN`. Fine-grained tokens expire (at most a year): put the expiry date in your calendar, because an expired
token loses traffic silently except for the `available: false` line.

Every section that worked carries `"available": true`; a section that fails is written as
`{"available": false, "reason": "..."}` and the rest of the snapshot is kept. The top-level `auth` object names the
token each section was read with, for example `{"repository": "github.token", "stargazers": "public endpoints (list refused)",
"issues": "github.token", "releases": "github.token", "action_users": "GATES_TOKEN", "traffic": "GATES_TOKEN"}`.

**Why not the PAT for everything.** Until iteration 7 the workflow set `GH_TOKEN` to `GATES_TOKEN` whenever it
existed, so the fine-grained PAT read every section, and GitHub refused it on `stargazers` (HTTP 403 in the
2026-11-13 snapshot). Iteration 7 moved every section to `github.token`, which did **not** fix stargazers: the
2026-11-23 snapshot still says `"Resource not accessible by integration (HTTP 403)"`. The cause is a GitHub change:
since July 2026 the stargazer list (`GET /repos/{owner}/{repo}/stargazers`) is shown only to repository admins and
collaborators ([REST docs, *Starring*](https://docs.github.com/en/rest/activity/starring)); anonymous requests get
401. A workflow's `github.token` is neither, and a local run with the owner's `gh` login works.

So `collect.sh` now tries the list on the gh credentials, then on `GATES_TOKEN`. When both are refused it records
the public `stargazers/count` and the weekly `stargazers/history` instead, with `"identities": false` and the
refusals in `identities_reason`. The star count and its timing are then always collected, while `with_company`
stays `null` (**not collected**, never 0). `auth.stargazers` names what answered: the gh credentials,
`GATES_TOKEN`, or `public endpoints (list refused)`. To count stars with a company (gate 1), run `collect.sh`
locally with the owner's `gh` login. Whether `GATES_TOKEN` can read the list depends on its permissions, and that
is untested: the next workflow run's `auth.stargazers` answers it.

Run it locally (uses your `gh` login; traffic needs a token with admin rights on the repository):

```bash
scripts/gates/collect.sh /tmp/snapshot.json          # or no argument for stdout
GATES_TOKEN=github_pat_... scripts/gates/collect.sh  # also traffic
```

Read the history:

```bash
git fetch origin gates-data
git show origin/gates-data:snapshots.jsonl | jq -r '[.collected_at, .repository.stars, .releases.total_downloads, .action_users.count // "n/a"] | @tsv'
git show origin/gates-data:snapshots.jsonl | jq -r '.collected_at as $t | .releases.releases[]? | [$t, .tag, .downloads, .own_ci_runs_since // "n/a"] | @tsv'
scripts/gates/validate-snapshot.sh /tmp/snapshot.json   # the store job's check, locally
git show origin/gates-data:snapshots.jsonl | jq -r 'select(.traffic.available) | .traffic.referrers[] | [.referrer, .count, .uniques] | @tsv'
```

Monthly, copy the latest snapshot's numbers into the [log](#log) table above; the snapshots are the evidence each
row traces to.
