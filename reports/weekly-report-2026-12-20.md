# Weekly Progress Report — 2026-12-14…20

## Executive Summary

**Twenty-six repositories** landed **854 commits** as the Spring Boot to Go transpiler went from its first release to its tenth, gained PetClinic views and forms, and began converting Temporal workflows and Kafka listeners. **[marcelocantos/jago](https://github.com/marcelocantos/jago)** shipped v0.1.0 through v0.10.0, converted PetClinic's twelve REST operations and rendered all 12 of its templates, bound and validated its forms as Spring does, and built Go Temporal clients, activity workers and workflow workers whose histories match the JVM's. **[marcelocantos/loadmon](https://github.com/marcelocantos/loadmon)** shipped three releases (v0.14.0–v0.16.0) with a disk forecast from one watched curve, incidents judged in sampled time, and memory and storage meters in the menu bar. **[marcelocantos/cv](https://github.com/marcelocantos/cv)** shipped six releases (v0.26.0–v0.31.0) with committed, ratcheting baselines for each repository's expectations, a corrected make-style configuration language, and capacity drains that stop small jobs starving a waiting head. **[marcelocantos/spyder](https://github.com/marcelocantos/spyder)** shipped seven releases (v0.129.0–v0.135.0) with one owner of shared device state, a reconnect governor and an Android install gate. Across the fleet, binaries are now installed by rename so macOS does not kill running tools.

**854 commits** | **+183,566 net lines** | **~180-280 person-days traditional equivalent** | **~31-80x multiplier**

### Major Achievements & Innovations

- **Ten jago releases in four days** ([marcelocantos/jago](https://github.com/marcelocantos/jago) v0.1.0–v0.10.0). An oracle case is sealed as PASS only on positive evidence, and a measurement is accepted only as the full replay of the build's suite against the build's jar. The PetClinic seeds run caught 140 of 140 seeded faults with none missed.
- **PetClinic views and forms in Go** ([marcelocantos/jago](https://github.com/marcelocantos/jago), 🎯T29.7). `rt/view` renders all 12 PetClinic templates and commits the 24 seeded faults as tests (🎯T29.7.2), and `rt/form` binds and validates PetClinic's forms as Spring does, comparing field names as Spring 7.1 does (🎯T29.7.3).
- **Temporal and Kafka on the Go side** ([marcelocantos/jago](https://github.com/marcelocantos/jago), 🎯T38–🎯T46). A Go Temporal client, activity worker and workflow worker record or replay the JVM's histories, and a typical spring-kafka `@KafkaListener` converts and matches the JVM (🎯T45). The Temporal oracle that catches late starts and compares activity-id counters achieved 🎯T42.
- **Load incidents judged in sampled time** ([marcelocantos/loadmon](https://github.com/marcelocantos/loadmon), 🎯T76, 🎯T89, 🎯T100). The disk is forecast from one watched curve with an oracle for "no worse than 0.14.0", a missing memory sample is not treated as zero, a sleep does not resolve an incident, and a situation is one record per rule and workload.
- **Other releases.** [marcelocantos/spyder](https://github.com/marcelocantos/spyder) v0.129.0–v0.135.0, [marcelocantos/cv](https://github.com/marcelocantos/cv) v0.26.0–v0.31.0, [marcelocantos/vellum](https://github.com/marcelocantos/vellum) v0.52.0–v0.57.0, [marcelocantos/loadmon](https://github.com/marcelocantos/loadmon) v0.14.0–v0.16.0, [marcelocantos/sqlpipe](https://github.com/marcelocantos/sqlpipe) v0.39.0–v0.40.0 and [marcelocantos/pressgang](https://github.com/marcelocantos/pressgang) v0.1.0–v0.2.0.

### Significant Progress

- **Committed baselines for build gates** ([marcelocantos/cv](https://github.com/marcelocantos/cv), 🎯T43). Runs are measured against committed floors, never forecasts, and a repository's expectations live in a committed, ratcheting baseline beside its cvfile.
- **Notify lifecycle generated** ([marcelocantos/sqlpipe](https://github.com/marcelocantos/sqlpipe)). The notify lifecycle is generated with machgen, query notifications are serialised while keeping transaction ownership, and npm publication of `@marcelocantos/sqlpipe` comes from origin's tag in a scrubbed environment.
- **A new stairs camera node** ([marcelocantos/telepathos](https://github.com/marcelocantos/telepathos)). Telepathos started with its interface contract, a call loop, location fusion, a Home Assistant bridge and a simulator, plus ESP-IDF stairs-node firmware with PIR wake and a mutual TLS 1.3 uplink.
- **A hardened Signal sender** ([marcelocantos/signal-sender](https://github.com/marcelocantos/signal-sender)). Only a dedicated user and signed policy can send, linking survives an unshown provisioning socket dying, and Note to Self is resolved from the linked account.

### Tough Challenges Overcome

- **String equality that Java decides by identity** ([marcelocantos/jago](https://github.com/marcelocantos/jago), 🎯T47, 🎯T50). `String ==` is converted only where identity and value agree, and is refused only when both operand types are known.
- **A waiting job starved by small ones** ([marcelocantos/cv](https://github.com/marcelocantos/cv), 🎯T57). Capacity now drains to a waiting head so small jobs cannot starve it, drains stay bounded when outside load blocks the queue head, and cv fails closed when capacity cannot be read.
- **Gates that failed on a loaded host** ([marcelocantos/jago](https://github.com/marcelocantos/jago), [marcelocantos/spyder](https://github.com/marcelocantos/spyder)). Robustness hang checks are bounded by work or CPU time rather than wall clock, and a slow tunnel registry probe no longer overruns spyder's startup budget.
- **Installs that killed running tools** ([marcelocantos/bullseye](https://github.com/marcelocantos/bullseye), [marcelocantos/pressgang](https://github.com/marcelocantos/pressgang), [marcelocantos/mnemo](https://github.com/marcelocantos/mnemo), [marcelocantos/mcpbridge](https://github.com/marcelocantos/mcpbridge) and others). Binaries are installed by rename, a failed install step refuses to publish, and a destination that is a directory is refused.

### Contributors

- Marcelo Cantos (AI co-authors — Claude, Grok, Cursor, Codex, Gemini — on trailers throughout).

---

## Language Ports & Transpilers

### [marcelocantos/jago](https://github.com/marcelocantos/jago) — Ten Releases, PetClinic Views and Temporal (417 commits, v0.1.0–v0.10.0)

jago released v0.1.0 through v0.10.0. Assessment verdicts require positive evidence, the twelve PetClinic REST operations close under the reference region and must generate, and reads resolve against Hibernate 6.6 and Spring Data JPA 3.5. Every Spring property is read through one reader that honours `-D` system properties, and a condition the wiring table answers decides registration (🎯T35). `rt/json` resolves parsed `java.time` text as JDK 21 does and matches JDK region-zone offsets in gaps and overlaps. The OpenTelemetry starter's WebMvc6 server span is modelled and held to the JVM's exported spans (🎯T44). An audit of `rt/` for GPL provenance found 17 files likely transcribed from OpenJDK, with clean routes. The gate floor fell from 7 to 4 minutes.

### [marcelocantos/gouml](https://github.com/marcelocantos/gouml) — Deciding-Run Cache (4 commits)

The T30 deciding-checkout Go cache wrapper landed on master, and the parity budget recognises T30's transient Go cache during deciding runs.

## Device Tooling & Fleet

### [marcelocantos/spyder](https://github.com/marcelocantos/spyder) — Device State Ownership and Install Gates (60 commits, v0.129.0–v0.135.0)

One owner of shared device state, record-based tunnel adoption and a reconnect backoff (🎯T334, 🎯T336), verified Android updates recognised without reinstalling (🎯T326), and the Android install gate achieved after review (🎯T340). Agent health is persisted before a notice is delivered, and missed iOS automation approval is explained with dead runner PIDs cleared.

### [marcelocantos/loadmon](https://github.com/marcelocantos/loadmon) — Disk Forecasts and Incident Windows (88 commits, v0.14.0–v0.16.0)

Disk fill is judged on observed time, slice by slice, and forecast from one watched curve (🎯T76). Incident windows keep the measured part across restarts and checkpoint clear, cooldown, idle and settle progress (🎯T89). Pressure level is the trigger, not an escalation, for `mem_pressure` (🎯T100). The menu bar draws memory and storage meters with storage split internal and external, and network devices can be grouped by mesh node with private device icons (🎯T97).

### [marcelocantos/cv](https://github.com/marcelocantos/cv) — Baselines, Configuration and Capacity (72 commits, v0.26.0–v0.31.0)

Committed, ratcheting baselines (🎯T43); documented cvfile examples build (🎯T48); a fingerprint rule rebuilds when a prerequisite changes (🎯T47); an undefined recipe variable is reported and spaced words stay whole (🎯T46). Linux is proved before a tag, and the release floor is set from the local gate and two CI runs (🎯T55).

## Libraries & Infrastructure

### [marcelocantos/sqlpipe](https://github.com/marcelocantos/sqlpipe) — Generated Notify Lifecycle and npm (37 commits, v0.39.0–v0.40.0)

The notify lifecycle is generated with machgen, scoped query recovery is asserted in the standing fault suite, and replication converges instead of stopping on a sequence gap, a failed diff or a grown master. `@marcelocantos/sqlpipe` is published to npm from origin's tag. The owner's design stance is recorded: sqlpipe is shared state, not a message queue.

### [marcelocantos/vellum](https://github.com/marcelocantos/vellum) — Reader Position and Sealed Bundles (30 commits, v0.52.0–v0.57.0)

The reader stays on the same passage through rewrites and navigation, keeps their place while a save is only partly on the page, and section and editor folds are remembered across reloads. The viewer bundle is sealed, and a bundle Gatekeeper would question is not launched for tests.

### [marcelocantos/pressgang](https://github.com/marcelocantos/pressgang), [marcelocantos/t3-plugins](https://github.com/marcelocantos/t3-plugins) and New Hardware — Pools, Meters and Probes (16 + 10 + 4 + 8 commits)

[marcelocantos/pressgang](https://github.com/marcelocantos/pressgang) released v0.1.0 and v0.2.0, decides each pool move on fresh evidence and keeps the previous pressgang when bootstrap fails. [marcelocantos/t3-plugins](https://github.com/marcelocantos/t3-plugins) serves the two Claude accounts as one pool while keeping per-account detail, and restores the previous binary or launchd plist when a usage meter install fails. [marcelocantos/allowkey](https://github.com/marcelocantos/allowkey) passed its probe's end-to-end test on the XIAO RP2350 (🎯T1.1, 🎯T1.2) and defined the Fold provisioning protocol (🎯T1.7). [marcelocantos/keyalive](https://github.com/marcelocantos/keyalive) achieved 🎯T27 on the board, with sticky keep-awake by a long first press.

## Libraries & Hardening

### Atomic Installs and Gate Guards — Fourteen Repositories

The rename-based install landed across bullseye, pressgang, mnemo, mcpbridge, sentinel, blurter, slacker and others, and several repositories denied agent edits to gate machinery. [marcelocantos/galley](https://github.com/marcelocantos/galley) was imported from the owner-pages server and rolls back until MCP checks pass. [marcelocantos/skills](https://github.com/marcelocantos/skills) published a mirror guard and refuses vendor skills in its publish rule. [marcelocantos/sentinel](https://github.com/marcelocantos/sentinel) filed the unseen-dialog identity and overview-independent investigation targets (🎯T81, 🎯T82).

## Commercial

**[minicadesmobile/stock-car-racing](https://github.com/minicadesmobile/stock-car-racing)** — 42 commits. **[squz/multimaze2](https://github.com/squz/multimaze2)** — 2 commits. Full narrative: [private week 2026-12-20](https://github.com/marcelocantos/progress-reports-private/blob/master/reports/weekly-report-2026-12-20.md).

---

## In-Flight / Work-in-Progress (unmerged — not counted in shipped totals)

- **[marcelocantos/jevons](https://github.com/marcelocantos/jevons)**: 2,710 commits on branches. **[marcelocantos/jago](https://github.com/marcelocantos/jago)**: 288. **[canticode/orthograph](https://github.com/canticode/orthograph)**: 117. **[squz/ge](https://github.com/squz/ge)**: 35. **[marcelocantos/sentinel](https://github.com/marcelocantos/sentinel)**: 35. **[marcelocantos/spyder](https://github.com/marcelocantos/spyder)**: 26. Across all repositories, 3,590 commits sit on unmerged branches.

---
## Metrics

*All metrics below reflect Marcelo Cantos's contributions only.*

### Aggregate

| Metric | Value |
|--------|-------|
| Repositories touched (landed) | **26** |
| Total landed commits | **854** |
| Total lines added (landed, filtered) | <span style="color:#1a7f37">+230,054</span>‡ |
| Total lines removed (landed, filtered) | <span style="color:#cf222e">−46,488</span>‡ |
| Net new lines (landed, filtered) | <span style="color:#1a7f37">+183,566</span>‡ |
| File changes | 4,415 (summed per commit; a path touched twice counts twice) |
| Releases published | **36** (jago v0.1.0–v0.10.0; spyder v0.129.0–v0.135.0; cv v0.26.0–v0.31.0; vellum v0.52.0–v0.57.0; loadmon v0.14.0–v0.16.0; sqlpipe v0.39.0–v0.40.0; pressgang v0.1.0–v0.2.0) |
| Languages | Go, Java, Swift, C, C++, Rust, C#, JavaScript, TypeScript, Python, TLA+, Shell, HTML, Markdown, YAML |
| Contributors | 1 (Marcelo Cantos) |

‡*☲ excludes `**/vendor/**`, `**/node_modules/**`, and the fleet `data/line-excludes.yaml` globs. **New this run:** jago `pilots/*/measurements/**`, `corpus/**/reports/**` and `docs/try/**` (recorded measurement dumps, replay reports and generated try reports).*

### Per-Repository Breakdown

| Repo | Commits | Files changed | Lines added | Lines removed | Net |
|------|---------|---------------|-------------|---------------|-----|
| [marcelocantos/jago](https://github.com/marcelocantos/jago) | 417 | 2,252 | <span style="color:#1a7f37">+130,901</span> | <span style="color:#cf222e">−30,242</span> | <span style="color:#1a7f37">+100,659</span> |
| [marcelocantos/loadmon](https://github.com/marcelocantos/loadmon) | 88 | 493 | <span style="color:#1a7f37">+23,289</span> | <span style="color:#cf222e">−5,872</span> | <span style="color:#1a7f37">+17,417</span> |
| [marcelocantos/cv](https://github.com/marcelocantos/cv) | 72 | 307 | <span style="color:#1a7f37">+13,654</span> | <span style="color:#cf222e">−2,704</span> | <span style="color:#1a7f37">+10,950</span> |
| [marcelocantos/spyder](https://github.com/marcelocantos/spyder) | 60 | 269 | <span style="color:#1a7f37">+11,161</span> | <span style="color:#cf222e">−1,222</span> | <span style="color:#1a7f37">+9,939</span> |
| [minicadesmobile/stock-car-racing](https://github.com/minicadesmobile/stock-car-racing) | 42 | 56 | <span style="color:#1a7f37">+2,563</span> | <span style="color:#cf222e">−533</span> | <span style="color:#1a7f37">+2,030</span> |
| [marcelocantos/sqlpipe](https://github.com/marcelocantos/sqlpipe) | 37 | 348 | <span style="color:#1a7f37">+13,911</span> | <span style="color:#cf222e">−2,752</span> | <span style="color:#1a7f37">+11,159</span> |
| [marcelocantos/vellum](https://github.com/marcelocantos/vellum) | 30 | 220 | <span style="color:#1a7f37">+2,771</span> | <span style="color:#cf222e">−491</span> | <span style="color:#1a7f37">+2,280</span> |
| [marcelocantos/pressgang](https://github.com/marcelocantos/pressgang) | 16 | 78 | <span style="color:#1a7f37">+6,003</span> | <span style="color:#cf222e">−819</span> | <span style="color:#1a7f37">+5,184</span> |
| [marcelocantos/signal-sender](https://github.com/marcelocantos/signal-sender) | 16 | 92 | <span style="color:#1a7f37">+5,826</span> | <span style="color:#cf222e">−875</span> | <span style="color:#1a7f37">+4,951</span> |
| [marcelocantos/telepathos](https://github.com/marcelocantos/telepathos) | 11 | 58 | <span style="color:#1a7f37">+5,828</span> | <span style="color:#cf222e">−24</span> | <span style="color:#1a7f37">+5,804</span> |
| [marcelocantos/t3-plugins](https://github.com/marcelocantos/t3-plugins) | 10 | 45 | <span style="color:#1a7f37">+1,448</span> | <span style="color:#cf222e">−344</span> | <span style="color:#1a7f37">+1,104</span> |
| [marcelocantos/keyalive](https://github.com/marcelocantos/keyalive) | 8 | 27 | <span style="color:#1a7f37">+1,927</span> | <span style="color:#cf222e">−292</span> | <span style="color:#1a7f37">+1,635</span> |
| [marcelocantos/skills](https://github.com/marcelocantos/skills) | 7 | 24 | <span style="color:#1a7f37">+2,549</span> | <span style="color:#cf222e">−29</span> | <span style="color:#1a7f37">+2,520</span> |
| [marcelocantos/galley](https://github.com/marcelocantos/galley) | 5 | 31 | <span style="color:#1a7f37">+2,596</span> | <span style="color:#cf222e">−10</span> | <span style="color:#1a7f37">+2,586</span> |
| [marcelocantos/allowkey](https://github.com/marcelocantos/allowkey) | 4 | 29 | <span style="color:#1a7f37">+1,692</span> | <span style="color:#cf222e">−35</span> | <span style="color:#1a7f37">+1,657</span> |
| [marcelocantos/bullseye](https://github.com/marcelocantos/bullseye) | 4 | 13 | <span style="color:#1a7f37">+502</span> | <span style="color:#cf222e">−65</span> | <span style="color:#1a7f37">+437</span> |
| [marcelocantos/gouml](https://github.com/marcelocantos/gouml) | 4 | 21 | <span style="color:#1a7f37">+1,590</span> | <span style="color:#cf222e">−39</span> | <span style="color:#1a7f37">+1,551</span> |
| [canticode/orthograph](https://github.com/canticode/orthograph) | 3 | 1 | <span style="color:#1a7f37">+9</span> | <span style="color:#cf222e">−1</span> | <span style="color:#1a7f37">+8</span> |
| [marcelocantos/blurter](https://github.com/marcelocantos/blurter) | 3 | 7 | <span style="color:#1a7f37">+316</span> | <span style="color:#cf222e">−8</span> | <span style="color:#1a7f37">+308</span> |
| [marcelocantos/mcpbridge](https://github.com/marcelocantos/mcpbridge) | 3 | 12 | <span style="color:#1a7f37">+379</span> | <span style="color:#cf222e">−40</span> | <span style="color:#1a7f37">+339</span> |
| [marcelocantos/mnemo](https://github.com/marcelocantos/mnemo) | 3 | 8 | <span style="color:#1a7f37">+324</span> | <span style="color:#cf222e">−11</span> | <span style="color:#1a7f37">+313</span> |
| [marcelocantos/sentinel](https://github.com/marcelocantos/sentinel) | 3 | 11 | <span style="color:#1a7f37">+365</span> | <span style="color:#cf222e">−25</span> | <span style="color:#1a7f37">+340</span> |
| [marcelocantos/slacker](https://github.com/marcelocantos/slacker) | 3 | 6 | <span style="color:#1a7f37">+315</span> | <span style="color:#cf222e">−7</span> | <span style="color:#1a7f37">+308</span> |
| [marcelocantos/progress-reports](https://github.com/marcelocantos/progress-reports) | 2 | 4 | <span style="color:#1a7f37">+108</span> | <span style="color:#cf222e">−31</span> | <span style="color:#1a7f37">+77</span> |
| [squz/multimaze2](https://github.com/squz/multimaze2) | 2 | 3 | <span style="color:#1a7f37">+27</span> | <span style="color:#cf222e">−17</span> | <span style="color:#1a7f37">+10</span> |
| [marcelocantos/progress-reports-private](https://github.com/marcelocantos/progress-reports-private) | 1 | 0 | <span style="color:#1a7f37">+0</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+0</span> |
| **Total** | **854** | **4,415** | <span style="color:#1a7f37">**+230,054**</span> | <span style="color:#cf222e">**−46,488**</span> | <span style="color:#1a7f37">**+183,566**</span> |

### Testing

| Repo | New tests | Notes |
|------|-----------|-------|
| [marcelocantos/jago](https://github.com/marcelocantos/jago) | ~445 | PetClinic views and forms, Temporal and Kafka workers, oracle verdicts |
| [marcelocantos/loadmon](https://github.com/marcelocantos/loadmon) | ~298 | Disk forecast, incident windows, journeys under load |
| [marcelocantos/cv](https://github.com/marcelocantos/cv) | ~135 | Baselines, configuration language, capacity drains |
| [marcelocantos/spyder](https://github.com/marcelocantos/spyder) | ~97 | Device state ownership, install gates, tunnel readiness |
| [marcelocantos/pressgang](https://github.com/marcelocantos/pressgang) | ~54 | Pool moves, replay protection, presented runs |
| [marcelocantos/sqlpipe](https://github.com/marcelocantos/sqlpipe) | ~48 | Notify lifecycle and scoped query recovery |
| [marcelocantos/t3-plugins](https://github.com/marcelocantos/t3-plugins) | ~28 | Usage meter presentation and pooled accounts |
| Other repos | ~20 | Telepathos simulator, Galley pages, viewer journeys |
| **Total** | **~1,125** | |

### Daily Activity

![Daily active repositories](daily-activity-2026-12-20.svg)

---

## Ideas & Innovations

### Seal a Pass Only on Positive Evidence ([jago](https://github.com/marcelocantos/jago))

An oracle case is sealed as PASS only when positive evidence supports it, and a pass cannot carry an error or a difference. A measurement counts only as the full replay of this build's suite against this build's jar, so a stale or partial replay cannot stand in for a verdict.

### Replay the JVM's History, Not a Model of It ([jago](https://github.com/marcelocantos/jago))

A Go Temporal workflow worker leaves the JVM's history and replays the JVM's, and a Go activity worker's history matches the JVM activity worker's, failures included. Unsupported Temporal features such as signals, queries, updates and child workflows are refused by name rather than approximated.

### Judge Incidents Only on Time That Was Sampled ([loadmon](https://github.com/marcelocantos/loadmon))

Incident windows count only sampled time, keep an unread workload unread, and carry their measured part across restarts. A sleep does not resolve an incident, and a missing memory sample is not zero.

### Measure Against Committed Floors, Never Forecasts ([cv](https://github.com/marcelocantos/cv))

A repository's expectations live in a committed, ratcheting baseline beside its cvfile, so a gate regression is judged against recorded history rather than a prediction.

---

## Effort Estimate: Traditional vs. AI-Assisted

The week was dominated by jago's move from first release to tenth, with PetClinic views and forms, Temporal and Kafka conversion, alongside load-monitoring incident logic, build-gate baselines, device-lab install gates and commercial store builds. The difficulty sat in matching JVM and Spring behaviour exactly, and in judging time-based incidents and capacity fairly on loaded hosts.

### Per-Project Estimates

| Project | Person-days | Why it's hard |
|---------|-------------|---------------|
| jago | 80-125 | PetClinic REST, views and forms reproduced as Spring and the JDK do, Temporal and Kafka workers held to JVM histories, and oracle verdicts that need positive evidence. |
| loadmon | 18-28 | Disk forecasts from watched curves, incident windows in sampled time, and menu-bar meters. |
| cv | 14-22 | Committed baselines, make-style configuration semantics, and capacity fairness. |
| spyder | 12-18 | Shared device state ownership, reconnect governance and install gates. |
| sqlpipe, vellum | 12-18 | Generated notify lifecycle, npm publication, reader position and sealed bundles. |
| pressgang, t3-plugins, signal-sender, telepathos, allowkey, keyalive and other tooling | 14-22 | Pool moves, usage meters, sender hardening, camera-node firmware and probes. |
| Commercial work (Stock Cars, multimaze2) | 6-10 | Detail in the private companion. |

### The Diversity Tax

The work spans JVM and Spring internals, Temporal workflow histories, macOS load and disk monitoring, mobile device automation, embedded firmware and store releases. A single generalist would spend extra time moving between these domains.

### Actual Human Effort This Week

| Project | Human hours | The human work |
|---------|-------------|----------------|
| jago | 8-13 | Design rulings, review adjudication and choosing pilots. |
| loadmon, cv | 6-9 | Product judgement on incidents, meters and gate floors. |
| spyder, sqlpipe, vellum | 4-7 | Device checks and release sign-off. |
| Other tooling and fleet hardening | 5-8 | Review and release decisions. |
| Commercial work | 5-9 | Store submissions and product decisions; detail in the private companion. |

### What If It Were One Person?

The specialist band sums to roughly 156-243 person-days. A generalist would also need ramp-up on Spring internals, JVM semantics, Temporal histories and mobile device automation.

### Bottom Line

| | Estimate |
|---|---|
| Single talented generalist (traditional) | **~180-280 person-days (~8.2-12.7 months)** |
| Specialist team (traditional) | **~156-243 person-days (~7.1-11.0 person-months)** |
| Actual human effort this week | **~28-46 hours (~3.5-5.8 person-days)** |
| **Multiplier vs. generalist** | **~31-80x** |
| **Multiplier vs. specialist team** | **~27-69x** |

The multiplier is highest on jago, where runtime behaviour had to be reproduced and checked against the JVM, and lowest where device checks, store processes and owner rulings set the pace.
