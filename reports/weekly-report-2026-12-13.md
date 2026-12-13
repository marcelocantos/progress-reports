# Weekly Progress Report — 2026-12-07…13

## Executive Summary

**Fifty-two repositories** landed **1,705 commits** across a new Spring Boot to Go transpiler, a PlantUML port that reached its fidelity target, a security hardening campaign on an encrypted relay, device-lab automation, streamed games on foldables and phones, replication sessions generated from state machines, and commercial store builds. **[marcelocantos/jago](https://github.com/marcelocantos/jago)** went from research notes to a working transpiler in four days: a Java front end, a Go runtime for Spring's configuration, web, JSON, JDBC, transactions and security, an oracle that compares converted code with the JVM, and a first oracle verdict on converted PetClinic operations. **[marcelocantos/gouml](https://github.com/marcelocantos/gouml)** achieved its top fidelity target 🎯T1.4 after transpiling JLaTeXMath and matching TextLayout on CJK, Hebrew, Arabic and Thai. **[marcelocantos/pigeon](https://github.com/marcelocantos/pigeon)** hardened its protocol with ProVerif models, a vacuity-checked TLC gate, a tamper harness across four client languages and fuzzing. **[marcelocantos/spyder](https://github.com/marcelocantos/spyder)** shipped thirteen releases (v0.116.0–v0.128.0) and now keeps apps at their latest build on chosen devices under standing orders. **[squz/ge](https://github.com/squz/ge)** shipped five releases (v0.92.0–v0.96.0) with headless stream servers, glass-paced streaming and store-ready templates, and **[marcelocantos/sqlpipe](https://github.com/marcelocantos/sqlpipe)** generated its replica and peer sessions from state-machine definitions and model-checked them.

**1,705 commits** | **+536,659 net lines** | **~356-548 person-days traditional equivalent** | **~44-112x multiplier**

### Major Achievements & Innovations

- **A Spring Boot to Go transpiler, from plan to first oracle verdict** ([marcelocantos/jago](https://github.com/marcelocantos/jago), new). jago converts Spring's abstractions onto a Go runtime instead of translating the framework, translates application code faithfully, and holds the result to an oracle that replays recorded JVM behaviour over a PostgreSQL wire proxy. In four days it gained a javac front end, `rt/config` (with a Go port of SnakeYAML 2.7's reader to composer), `rt/web`, `rt/json`, `rt/jdbc`, `rt/tx`, `rt/security`, a Java-faithful `rt/java` (regex, `java.time`, threads, collections), a deterministic sweep that default-denies unmodelled JDK members, and a census of 13 services, 3,540 operations and 1,900 writes. The three PetClinic operations under study convert, the binary serves two of them in Go, and the oracle's first verdict on converted code is FAIL with 4 of 17 cases passing (J45).
- **PlantUML fidelity target achieved** ([marcelocantos/gouml](https://github.com/marcelocantos/gouml)). 🎯T1.4 is achieved after an independent check: JLaTeXMath 1.0.7 is transpiled for math layout (🎯T1.4.11, 🎯T1.4.12), TextLayout bounds and advances match the clerk's sweeps for CJK, kana and Hangul (🎯T1.4.13) and for Hebrew, Arabic and Thai (🎯T1.4.14, 🎯T1.4.16), and the CLI's `--help` and `-version` are the jar's text (🎯T1.4.20). Follow-on audits 🎯T1.8 and 🎯T1.9 closed, with `listfonts` dropped as host-dependent by the owner's ruling.
- **Thirteen device-lab releases** ([marcelocantos/spyder](https://github.com/marcelocantos/spyder) v0.116.0–v0.128.0). Pairing, revoke and failure reports say what actually happened (🎯T287), hermetic tests get a usbmuxd stub (🎯T288), the daemon listens on loopback only by default (🎯T290), standing orders keep an app at its latest build on a fixed list of devices (🎯T315), and wireless Android devices reconnect by inventory serial over authenticated Wi-Fi attachments (🎯T196).
- **Five engine releases** ([squz/ge](https://github.com/squz/ge) v0.92.0–v0.96.0). Stream servers run fully headless (🎯T128.6) and pace to what the glass presents (🎯T224), store-ready templates sign with an upload key and move to Play Billing 8.3.0 (🎯T225, 🎯T228), and a game that ignores the device's orientation lock gets a rotated presentation (🎯T204.5, 🎯T231).
- **Other releases.** [marcelocantos/cv](https://github.com/marcelocantos/cv) v0.18.0–v0.25.0, [marcelocantos/loadmon](https://github.com/marcelocantos/loadmon) v0.12.0–v0.13.0, [marcelocantos/bullseye](https://github.com/marcelocantos/bullseye) v0.66.0–v0.67.0, [marcelocantos/sqlpipe](https://github.com/marcelocantos/sqlpipe) v0.37.0–v0.38.0, [marcelocantos/sawmill](https://github.com/marcelocantos/sawmill) v0.21.0–v0.22.0, [marcelocantos/logitech-plugins](https://github.com/marcelocantos/logitech-plugins) v0.3.0–v0.4.0, [marcelocantos/pigeon](https://github.com/marcelocantos/pigeon) v0.36.0, [marcelocantos/mnemo](https://github.com/marcelocantos/mnemo) v0.120.0, [marcelocantos/vellum](https://github.com/marcelocantos/vellum) v0.51.0 and [canticode/orthograph](https://github.com/canticode/orthograph) v0.2.0.

### Significant Progress

- **A security case for the relay** ([marcelocantos/pigeon](https://github.com/marcelocantos/pigeon), 🎯T97). ProVerif models cover relay authentication, records, confirmation and compromise (🎯T97.3); no TLC model passes unless its flow and premises are reached (🎯T97.1); a tamper harness drives Go, C, TypeScript, Swift and Kotlin clients over streams, datagrams and a lossy LAN path (🎯T97.4); fuzzing commits minimised and stateful corpora (🎯T97.5); and a security-claims gate ties every published claim to the checks that decide it (🎯T97.9).
- **Sessions generated from state machines** ([marcelocantos/sqlpipe](https://github.com/marcelocantos/sqlpipe), 🎯T123, 🎯T124, 🎯T129). The replica and peer sessions are generated from definitions, the Postgres engine runs on the generated machines, and TLC found two defects in the sessions and three more once restarts, failed effects and foreign commits were modelled.
- **An oracle-driven Java runtime in Go** ([marcelocantos/jago](https://github.com/marcelocantos/jago)). `rt/java` reproduces the JDK's `java.util.regex`, case mapping from measured Unicode tables, `TreeMap` and `ConcurrentHashMap` views, threads and monitors on logical-thread tokens, and canonical NaNs, each held to differential generators run against JDK 21 and 25.

### Tough Challenges Overcome

- **Converted code that the oracle judges strictly** ([marcelocantos/jago](https://github.com/marcelocantos/jago), J45, J46). The first replay of converted PetClinic code failed 13 of 17 cases, among them an extra `select current_catalog` at the JPA provider's start and a `ProblemDetail` sent with the wrong content type. The catalog is now cached on the one connection the provider borrows, and a `ProblemDetail` is written as `application/problem+json`.
- **Java floating point that Go would fuse** ([marcelocantos/gouml](https://github.com/marcelocantos/gouml), 🎯T24, 🎯T27). The pinned JDK's native graphics libraries contract multiply-adds, and Go compilers may too. An oracle reads the assembly listing of generated code to confirm every Java floating-point operation rounds as Java does.
- **A LAN upgrade that lost sessions on a slow path** ([marcelocantos/pigeon](https://github.com/marcelocantos/pigeon), 🎯T97.18, 🎯T97.2). A slow LAN path could drop a session during the upgrade, and TLC found a race in the LAN hand-off. Both are fixed, and the upgrade achieved on a green 18-step gate.
- **Unattended device changes that must prove their authority** ([marcelocantos/spyder](https://github.com/marcelocantos/spyder), 🎯T315). Standing orders act on devices without a person present, so each device change goes through one staged primitive, an action refuses a device whose alias no longer resolves to the hardware it was made for, fresh authority is required at each submission, and unknown never authorises.
- **Tests that timed out on a loaded host** ([marcelocantos/cv](https://github.com/marcelocantos/cv), [marcelocantos/loadmon](https://github.com/marcelocantos/loadmon), [marcelocantos/gouml](https://github.com/marcelocantos/gouml)). With load averages in the hundreds, timing bounds were widened to allow scheduling delay while still catching a lease that is not released, journeys run one at a time, and package timeouts were raised for cold caches.

### Contributors

- Marcelo Cantos (AI co-authors — Claude, Grok, Cursor, Codex, Gemini — on trailers throughout).

---

## Language Ports & Transpilers

### [marcelocantos/jago](https://github.com/marcelocantos/jago) — Spring Boot to Go (576 commits, initial)

**The biggest effort of the week.** A new repository, begun on 10 December, for converting Spring Boot applications to Go.

- **Design**: the research, design principles and plan open the repository; jago takes the built application, reference configurations and a per-app decisions file, and emits Go plus a statement of the configurations it supports, with the operation as the unit of migration.
- **Front end and planning**: a javac front end and typed model, a build plan that lists the questions per operation, a decisions file, a build-time witness boot, and a sweep that default-denies the JDK and reports native methods and what the manifest brings in by name.
- **Runtime packs**: `rt/config` composes YAML with a port of SnakeYAML 2.7's reader, scanner, parser, composer and resolver; `rt/web` covers routing, binding, responses, exception resolution, validation, sessions and the servlet layer; `rt/json` reads and writes as Jackson 2 and 3 do; `rt/jdbc` and `rt/tx` follow pgjdbc and Hikari; `rt/security` covers password encoders, form login and logout; `rt/wiring` and `rt/log` complete the set.
- **Java semantics**: `rt/java` ports `java.util.regex` from JDK 21, uses a backtracking regex engine in Java's flavour, and reproduces `java.time`, case mapping, collections, concurrency, `BigDecimal` and formatting, checked by differential generators.
- **Oracle**: a PostgreSQL wire proxy, recorder, noise model and comparator; coverage computed from the requests sent; made strict where it was lenient after review.
- **Pilots and census**: spring-petclinic-rest and reitti as pilots, with facts recorded from census jars; the census measures 13 services from built jars.
- **Review loop**: independent reviews accept or reject each pack with named limits, and repairs are re-checked against the reviewer's cases.

### [marcelocantos/gouml](https://github.com/marcelocantos/gouml) — Fidelity Target Achieved (263 commits)

- **Math and text**: JLaTeXMath 1.0.7 transpiled by j2go and inline formulas sized by its TeX icon (🎯T1.4.11); `Object.clone` for Cloneable classes (🎯T1.4.12); TextLayout for CJK, kana and Hangul (🎯T1.4.13) and for Hebrew, Arabic and Thai through an OpenType engine (🎯T1.4.14, 🎯T1.4.16); missing Hebrew and Indic advances shaped (🎯T1.4.22).
- **Gate**: a detail lock remembers how a locked fail fails (🎯T8, 🎯T16), the ratchet base is never the commit under test (🎯T12), the fault suite's size is a ratchet, the gate gives the same verdict on a loaded host (🎯T26), build caches are separated by checkout identity (🎯T28), and parity recognises crash SVGs and checks text geometry.
- **Families and audits**: five small SVG diagram families transpiled and scored (🎯T1.4.23), a package ledger and stub census (🎯T1.4.24), creole emoji (🎯T1.4.25), `!pragma svginteractive` and `layout vizjs` (🎯T1.8), creole `<space:N>` and `showdeprecation` (🎯T1.9).
- **j2go**: evaluation order of receivers and arguments (🎯T6.3), class initialisation order (🎯T6.13), and a null-array assignment that throws after the right-hand side (🎯T6.6).

---

## Streamed Games & Device Tooling

### [marcelocantos/spyder](https://github.com/marcelocantos/spyder) — Standing Orders and Wi-Fi Devices (158 commits, v0.116.0–v0.128.0)

- **Standing orders** (🎯T315): an app is kept at its latest build on a fixed list of devices; one staged primitive covers every device change; device identity is proven; stalled devices are isolated; owner apps say when they are busy and unknown audio defers the check.
- **Wi-Fi Android** (🎯T196): wireless devices reconnect by inventory serial, Wi-Fi attachments are authenticated, automatic checks stay on USB, and interactive routes remain for log follow, capture and reserve.
- **Hardening**: pairing confirmations and revokes report what happened (🎯T287), a wedged `networksetup` cannot stall the Wi-Fi status read (🎯T303), hermetic runs use a usbmuxd stub (🎯T288), and timing-bound tests are judged by a hang rather than a guess (🎯T289).
- **Players**: frames are held to the audio's playout lag (ge 🎯T218), and iOS players require full screen so iPadOS honours their orientation.

### [squz/ge](https://github.com/squz/ge) — Headless Servers and Foldables (108 commits, v0.92.0–v0.96.0)

- **Streaming**: fully headless stream servers for command-stream sessions (🎯T128.6), servers that pace to what the glass presents (🎯T224), a server A/B knob and byte counts for cold and warm measurement (🎯T204.9), and a four-game sokol-stream device matrix (🎯T204.8).
- **Orientation and foldables**: rotated presentation keeps a fixed-aspect game in its orientation (🎯T231), a streamed glass that ignores the game's lock gets it too (🎯T204.5), and a fold-soak harness cycles fold and unfold with the app running (🎯T205.1).
- **Store readiness**: Play Billing 8.3.0 (🎯T225), `CFBundlePackageType` for TestFlight export (🎯T228), and IapBridge queries that wait for Play Billing to connect.
- **Checks that can fail**: matrix, smoke and visual checks fail when the named observation did not happen (🎯T212), tool scripts exit non-zero when an artifact is missing (🎯T213), unit tests fail when production code changes (🎯T207), and CI runs the Makefile's test oracles on every PR and push (🎯T182.3).
- **Devices**: A/V sync over pigeon achieved on a Galaxy A23 (🎯T218), and touch-to-glass measured on an iPhone 13 over Wi-Fi on both rungs (🎯T128.11).

### [marcelocantos/pigeon](https://github.com/marcelocantos/pigeon) — Security Hardening (144 commits, v0.36.0)

- **Models**: ProVerif models for relay authentication, records, confirmation and compromise (🎯T97.3); a vacuity gate for TLC models (🎯T97.1); a LAN hand-off race fixed (🎯T97.2).
- **Tamper and fuzzing**: tamper harness across Go, C, TypeScript, Swift and Kotlin, with process clients and a lossy LAN path (🎯T97.4); minimised and stateful fuzz corpora (🎯T97.5).
- **Protocol fixes**: oversized frames abort the session and early datagrams are handled (🎯T97.11); streams finish and sessions end as the specification says (🎯T97.12–T97.14); the relay's per-source limit counts the real TCP peer of a tunnelled connection (🎯T97.16); a slow LAN upgrade no longer loses the session (🎯T97.18).
- **Supply chain and claims**: vendored C pinned, verified and OSV-scanned, every mutable CI reference pinned (🎯T97.6), and a security-claims gate with a generated threat model (🎯T97.9).

---

## Libraries & Infrastructure

### [marcelocantos/sqlpipe](https://github.com/marcelocantos/sqlpipe) — Generated Session Machines (44 commits, v0.37.0–v0.38.0)

- **State machines**: replica and peer sessions generated from definitions (🎯T123), the Postgres engine's sessions on the generated machines (🎯T124), and machine properties checked against any environment with recorded runs checked against `Sync.tla` (🎯T129.2, 🎯T129.3).
- **Replication**: scoped replication for a replica holding part of the database (🎯T113, 🎯T127), schema changes announced to live replicas (🎯T121), large diffs sent over bounded rounds with protocol-7 peers served (🎯T107, 🎯T115), and bucket hashes kept between diff rounds (🎯T112).
- **Database and gate**: bound parameters in exec, query and subscribe (🎯T110), joins resolved from declared foreign keys (🎯T122), reopen and migration fixes (🎯T105, 🎯T108, 🎯T109), sanitizers, race detector and Linux in the gate (🎯T120), and installable npm and Swift packages (🎯T118).

### [marcelocantos/vellum](https://github.com/marcelocantos/vellum) — Contracts and Honest Tests (33 commits, v0.51.0)

- **Concurrency**: `writeMu` held across the stamp check and write so one PUT wins (🎯T114), and a panic in `flightGroup.do` releases the key and wakes waiters with an error (🎯T115).
- **Rendering**: dollars kept inside code that display math would cover (🎯T65, 🎯T96), a task checkbox click changes exactly that task (🎯T64), and raster diagrams grow until OCR finds their text readable (🎯T85).
- **Windows and T3**: Mermaid confinement tested on Windows with zero skips (🎯T69, 🎯T111), overlapping PDF cache misses return a complete PDF (🎯T119), and a Markdown link tapped in T3 Code on a phone opens the rendered document from a read-only tailnet reader (🎯T121).

### [canticode/orthograph](https://github.com/canticode/orthograph) — v0.2.0 and Widget Focus (17 commits, v0.2.0)

- **Product**: an empty T3 thread shows Orthograph's heading and a pencil (🎯T120), Maximize shows a selected widget alone (🎯T129), and the iPad paints a document picked in the browser even when no new truth comes with it.
- **Tests**: daemon tests for remote push delivery, replacement and pruning (🎯T86); sqlpipe pinned to v0.37.0.

### [canticode/dropship](https://github.com/canticode/dropship) — Protocol v1 and Tenants (11 commits)

- **Protocol**: protocol v1 specifies capabilities, signed commands and acks, policy and entitlement grants; the site is reconciled with Stock Cars' admin site; v0 device behaviour is frozen as fixtures with a reference client.
- **Tenants**: product-specific settings move into per-tenant configuration, with Your World 2 as tenant 2 and its own Firebase project.
- **Authority**: v1 rules, the authority and a capability-driven console (🎯T1.9–🎯T1.11); decide-once acks, one clock, resend and persistent notes; after security review the signer holds itself to the policy, there is no generic signing, and acks are verified.

---

## Tooling & Fleet

### [marcelocantos/loadmon](https://github.com/marcelocantos/loadmon) — Attribution and Remote Load (69 commits, v0.12.0–v0.13.0)

- **Culprits**: heavy guest processes of a mapped VM listed as their own rows, heavy process subtrees over a chosen window, Docker containers attributed to the workload that started them (🎯T46), and Android emulators given their own workload with leased devices folded into their requester (🎯T64).
- **Accuracy**: orphans' CPU counted at launchd and `kernel_task` measured through the root probe so unobserved CPU stays under 2% (🎯T2.9); an executable's file generation recorded when first seen (🎯T50); disk alerts split by drive group (🎯T32).
- **Remote and history**: another Mac's load shown in the popover through an SSH forward (🎯T49); moments from before a restart read from the stored minute (🎯T65).

### [marcelocantos/cv](https://github.com/marcelocantos/cv) — Jobs, Waits and Leases (43 commits, v0.18.0–v0.25.0)

- **Jobs**: a job says what it is for and who started it (🎯T19); `cv -wait` collects a job's notice from its own thread and keeps waiting while the ledger is busy (🎯T20, 🎯T21, 🎯T24); a job stalled past its lease while its worker lives is running (🎯T28); `cv -resume` refuses a job whose runner is still alive (🎯T30).
- **Build semantics**: `@` recipe lines run without echo (🎯T2.10), a target edited outside the build is rebuilt (🎯T2.1, 🎯T2.5), scan results are reused while inputs are unchanged (🎯T1.4), and completions offer every flag (🎯T2.6).
- **Priority and release**: cvd's LaunchAgent runs Interactive so detached jobs get foreground priority (🎯T31); `cv gate` attests the tree it passed and release assets carry sha256 files (🎯T2.4, 🎯T2.13).

### [marcelocantos/sawmill](https://github.com/marcelocantos/sawmill) — Correct Go Verbs (9 commits, v0.21.0–v0.22.0)

- Watcher write volume cut and idle stores pruned; gopls-backed references, rename and `add_parameter`; Go edits refused when their inputs do not line up with the bytes they change; adoption targets T117–T121 filed.

### [marcelocantos/bullseye](https://github.com/marcelocantos/bullseye), [marcelocantos/mnemo](https://github.com/marcelocantos/mnemo), [marcelocantos/pressgang](https://github.com/marcelocantos/pressgang) and Plugins — Ledgers, Memory and Meters (17 + 13 + 12 + 12 commits)

- **bullseye**: v0.66.0 and v0.67.0; attention delivery through the T3 fork's plugin posting capability (T231); daemon deploys keep a stable code identity.
- **mnemo**: v0.120.0; the compression phase typed and never published complete while a family is active (T284); multiple Claude Code homes via `claude_homes`; safety-poll path map reused (🎯T296).
- **pressgang**: the wake decision made one pure transition (T11); `handled.jsonl` cached by mtime and size (🎯T15).
- **logitech-plugins** (v0.3.0–v0.4.0) and **t3-plugins**: an Ask Grok key, and one T3 Usage bar set per provider instance with its served badge.

---

## Libraries & Hardening

### Lens Passes and Frontier Fixes — Twenty-Eight Repositories

The fleet continued its lens passes: state-machine, write-path and steady-state passes record what each library does today, pin transitions in characterisation tests and file targets. Frontier and security reads fixed targets in [marcelocantos/mcpbridge](https://github.com/marcelocantos/mcpbridge), [marcelocantos/issuepipe](https://github.com/marcelocantos/issuepipe), [marcelocantos/pageflip](https://github.com/marcelocantos/pageflip), [marcelocantos/killset](https://github.com/marcelocantos/killset), [marcelocantos/serviceboard](https://github.com/marcelocantos/serviceboard) and [marcelocantos/tapper](https://github.com/marcelocantos/tapper). [marcelocantos/sprig](https://github.com/marcelocantos/sprig) rejects a clonefile result that is not a shared clone and adopts a dirty Git checkout without touching it, and [marcelocantos/keyalive](https://github.com/marcelocantos/keyalive) shows the hours left on the GhostKey keep-awake blink (🎯T25).

---

## Commercial

**[minicadesmobile/stock-car-racing](https://github.com/minicadesmobile/stock-car-racing)** — 32 commits. **[squz/esfera2](https://github.com/squz/esfera2)** — 31 commits. **[squz/yourworld](https://github.com/squz/yourworld)** — 27 commits. **[squz/yourworld2](https://github.com/squz/yourworld2)** — 23 commits. **[squz/multimaze2](https://github.com/squz/multimaze2)** — 6 commits. Full narrative: [private week 2026-12-13](https://github.com/marcelocantos/progress-reports-private/blob/master/reports/weekly-report-2026-12-13.md).

---

## In-Flight / Work-in-Progress (unmerged — not counted in shipped totals)

- **[marcelocantos/jevons](https://github.com/marcelocantos/jevons)**: 756 commits on branches. **[canticode/orthograph](https://github.com/canticode/orthograph)**: 511. **[marcelocantos/gouml](https://github.com/marcelocantos/gouml)**: 180. **[marcelocantos/vellum](https://github.com/marcelocantos/vellum)**: 123. **[marcelocantos/pigeon](https://github.com/marcelocantos/pigeon)**: 94. **[squz/ge](https://github.com/squz/ge)**: 74. **[marcelocantos/spyder](https://github.com/marcelocantos/spyder)**: 64. Across all repositories, 2,070 commits sit on unmerged branches.

---
## Metrics

*All metrics below reflect Marcelo Cantos's contributions only.*

### Aggregate

| Metric | Value |
|--------|-------|
| Repositories touched (landed) | **52** |
| Total landed commits | **1,705** |
| Total lines added (landed, filtered) | <span style="color:#1a7f37">+594,284</span>‡ |
| Total lines removed (landed, filtered) | <span style="color:#cf222e">−57,625</span>‡ |
| Net new lines (landed, filtered) | <span style="color:#1a7f37">+536,659</span>‡ |
| File changes | 10,235 (summed per commit; a path touched twice counts twice) |
| Bulk paths excluded from ☲ | <span style="color:#1a7f37">+20,745,231</span>/<span style="color:#cf222e">−1,727,344</span> on counted repos, dominated by jago's recorded JVM fixtures, census output and reviewer fixtures, with gouml's generated trees and captures |
| Releases published | **40** (spyder v0.116.0–v0.128.0; cv v0.18.0–v0.25.0; ge v0.92.0–v0.96.0; loadmon v0.12.0–v0.13.0; bullseye v0.66.0–v0.67.0; sqlpipe v0.37.0–v0.38.0; sawmill v0.21.0–v0.22.0; logitech-plugins v0.3.0–v0.4.0; pigeon v0.36.0; mnemo v0.120.0; vellum v0.51.0; orthograph v0.2.0) |
| Languages | Go, Java, Python, C, C++, Objective-C++, Swift, Rust, C#, Kotlin, TypeScript, TLA+, Shell, Markdown, YAML |
| Contributors | 1 (Marcelo Cantos) |

‡*☲ excludes `**/vendor/**`, `**/node_modules/**`, and the fleet `data/line-excludes.yaml` globs. **New this run:** jago `**/testdata/**`, `docs/census/**`, `docs/reviews/*/**`, `pilots/*/facts/**`, `pilots/*/reports/**`, `corpus/**/reference/**`, `rt/java/*_data.go` and `packs/models/jdk-coverage.tsv`; gouml `jlm/**`, `docs/packets/**/inputs/**` and `docs/packets/**/*.txt`; sqlpipe `dist/**` and the generated Go and Swift wrapper copies of `sqlpipe.cpp`, `sqlpipe.h` and `sqlpipe_pg.cpp`; pressgang `testdata/wake_ratchet.json`; esfera2 `research/engine/data/**`.*

### Per-Repository Breakdown

| Repo | Commits | Files changed | Lines added | Lines removed | Net |
|------|---------|---------------|-------------|---------------|-----|
| [marcelocantos/jago](https://github.com/marcelocantos/jago) | 576 | 2,503 | <span style="color:#1a7f37">+289,485</span> | <span style="color:#cf222e">−28,472</span> | <span style="color:#1a7f37">+261,013</span> |
| [marcelocantos/gouml](https://github.com/marcelocantos/gouml) | 263 | 872 | <span style="color:#1a7f37">+44,624</span> | <span style="color:#cf222e">−4,105</span> | <span style="color:#1a7f37">+40,519</span> |
| [marcelocantos/spyder](https://github.com/marcelocantos/spyder) | 158 | 888 | <span style="color:#1a7f37">+47,416</span> | <span style="color:#cf222e">−5,410</span> | <span style="color:#1a7f37">+42,006</span> |
| [marcelocantos/pigeon](https://github.com/marcelocantos/pigeon) | 144 | 3,328 | <span style="color:#1a7f37">+42,436</span> | <span style="color:#cf222e">−5,511</span> | <span style="color:#1a7f37">+36,925</span> |
| [squz/ge](https://github.com/squz/ge) | 108 | 382 | <span style="color:#1a7f37">+17,316</span> | <span style="color:#cf222e">−3,267</span> | <span style="color:#1a7f37">+14,049</span> |
| [marcelocantos/loadmon](https://github.com/marcelocantos/loadmon) | 69 | 252 | <span style="color:#1a7f37">+15,920</span> | <span style="color:#cf222e">−1,137</span> | <span style="color:#1a7f37">+14,783</span> |
| [marcelocantos/sqlpipe](https://github.com/marcelocantos/sqlpipe) | 44 | 371 | <span style="color:#1a7f37">+18,153</span> | <span style="color:#cf222e">−1,263</span> | <span style="color:#1a7f37">+16,890</span> |
| [marcelocantos/cv](https://github.com/marcelocantos/cv) | 43 | 159 | <span style="color:#1a7f37">+5,504</span> | <span style="color:#cf222e">−984</span> | <span style="color:#1a7f37">+4,520</span> |
| [marcelocantos/vellum](https://github.com/marcelocantos/vellum) | 33 | 309 | <span style="color:#1a7f37">+21,557</span> | <span style="color:#cf222e">−1,969</span> | <span style="color:#1a7f37">+19,588</span> |
| [minicadesmobile/stock-car-racing](https://github.com/minicadesmobile/stock-car-racing) | 32 | 42 | <span style="color:#1a7f37">+820</span> | <span style="color:#cf222e">−106</span> | <span style="color:#1a7f37">+714</span> |
| [squz/esfera2](https://github.com/squz/esfera2) | 31 | 120 | <span style="color:#1a7f37">+10,961</span> | <span style="color:#cf222e">−337</span> | <span style="color:#1a7f37">+10,624</span> |
| [squz/yourworld](https://github.com/squz/yourworld) | 27 | 59 | <span style="color:#1a7f37">+2,997</span> | <span style="color:#cf222e">−639</span> | <span style="color:#1a7f37">+2,358</span> |
| [squz/yourworld2](https://github.com/squz/yourworld2) | 23 | 52 | <span style="color:#1a7f37">+1,154</span> | <span style="color:#cf222e">−81</span> | <span style="color:#1a7f37">+1,073</span> |
| [canticode/orthograph](https://github.com/canticode/orthograph) | 17 | 71 | <span style="color:#1a7f37">+3,005</span> | <span style="color:#cf222e">−159</span> | <span style="color:#1a7f37">+2,846</span> |
| [marcelocantos/bullseye](https://github.com/marcelocantos/bullseye) | 17 | 32 | <span style="color:#1a7f37">+1,955</span> | <span style="color:#cf222e">−56</span> | <span style="color:#1a7f37">+1,899</span> |
| [marcelocantos/mnemo](https://github.com/marcelocantos/mnemo) | 13 | 48 | <span style="color:#1a7f37">+4,595</span> | <span style="color:#cf222e">−357</span> | <span style="color:#1a7f37">+4,238</span> |
| [marcelocantos/pressgang](https://github.com/marcelocantos/pressgang) | 12 | 33 | <span style="color:#1a7f37">+2,872</span> | <span style="color:#cf222e">−290</span> | <span style="color:#1a7f37">+2,582</span> |
| [canticode/dropship](https://github.com/canticode/dropship) | 11 | 234 | <span style="color:#1a7f37">+16,917</span> | <span style="color:#cf222e">−1,055</span> | <span style="color:#1a7f37">+15,862</span> |
| [marcelocantos/logitech-plugins](https://github.com/marcelocantos/logitech-plugins) | 9 | 29 | <span style="color:#1a7f37">+984</span> | <span style="color:#cf222e">−221</span> | <span style="color:#1a7f37">+763</span> |
| [marcelocantos/sawmill](https://github.com/marcelocantos/sawmill) | 9 | 166 | <span style="color:#1a7f37">+12,794</span> | <span style="color:#cf222e">−1,009</span> | <span style="color:#1a7f37">+11,785</span> |
| [marcelocantos/keyalive](https://github.com/marcelocantos/keyalive) | 7 | 17 | <span style="color:#1a7f37">+547</span> | <span style="color:#cf222e">−47</span> | <span style="color:#1a7f37">+500</span> |
| [squz/multimaze2](https://github.com/squz/multimaze2) | 6 | 15 | <span style="color:#1a7f37">+112</span> | <span style="color:#cf222e">−31</span> | <span style="color:#1a7f37">+81</span> |
| [marcelocantos/sprig](https://github.com/marcelocantos/sprig) | 5 | 25 | <span style="color:#1a7f37">+4,817</span> | <span style="color:#cf222e">−99</span> | <span style="color:#1a7f37">+4,718</span> |
| [marcelocantos/mcpbridge](https://github.com/marcelocantos/mcpbridge) | 4 | 20 | <span style="color:#1a7f37">+2,218</span> | <span style="color:#cf222e">−115</span> | <span style="color:#1a7f37">+2,103</span> |
| [marcelocantos/benchbook](https://github.com/marcelocantos/benchbook) | 3 | 12 | <span style="color:#1a7f37">+1,489</span> | <span style="color:#cf222e">−18</span> | <span style="color:#1a7f37">+1,471</span> |
| [marcelocantos/serviceboard](https://github.com/marcelocantos/serviceboard) | 3 | 11 | <span style="color:#1a7f37">+1,085</span> | <span style="color:#cf222e">−45</span> | <span style="color:#1a7f37">+1,040</span> |
| [marcelocantos/t3-plugins](https://github.com/marcelocantos/t3-plugins) | 3 | 16 | <span style="color:#1a7f37">+469</span> | <span style="color:#cf222e">−87</span> | <span style="color:#1a7f37">+382</span> |
| [marcelocantos/blurter](https://github.com/marcelocantos/blurter) | 2 | 7 | <span style="color:#1a7f37">+1,505</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+1,505</span> |
| [marcelocantos/falsify](https://github.com/marcelocantos/falsify) | 2 | 4 | <span style="color:#1a7f37">+1,037</span> | <span style="color:#cf222e">−2</span> | <span style="color:#1a7f37">+1,035</span> |
| [marcelocantos/fidelity](https://github.com/marcelocantos/fidelity) | 2 | 2 | <span style="color:#1a7f37">+292</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+292</span> |
| [marcelocantos/killset](https://github.com/marcelocantos/killset) | 2 | 11 | <span style="color:#1a7f37">+932</span> | <span style="color:#cf222e">−56</span> | <span style="color:#1a7f37">+876</span> |
| [marcelocantos/relic](https://github.com/marcelocantos/relic) | 2 | 11 | <span style="color:#1a7f37">+638</span> | <span style="color:#cf222e">−5</span> | <span style="color:#1a7f37">+633</span> |
| [marcelocantos/sentinel](https://github.com/marcelocantos/sentinel) | 2 | 7 | <span style="color:#1a7f37">+4,621</span> | <span style="color:#cf222e">−6</span> | <span style="color:#1a7f37">+4,615</span> |
| [marcelocantos/slacker](https://github.com/marcelocantos/slacker) | 2 | 3 | <span style="color:#1a7f37">+474</span> | <span style="color:#cf222e">−2</span> | <span style="color:#1a7f37">+472</span> |
| [marcelocantos/t3-open-with](https://github.com/marcelocantos/t3-open-with) | 2 | 27 | <span style="color:#1a7f37">+3,217</span> | <span style="color:#cf222e">−78</span> | <span style="color:#1a7f37">+3,139</span> |
| [marcelocantos/witness](https://github.com/marcelocantos/witness) | 2 | 3 | <span style="color:#1a7f37">+760</span> | <span style="color:#cf222e">−1</span> | <span style="color:#1a7f37">+759</span> |
| [marcelocantos/xbnf](https://github.com/marcelocantos/xbnf) | 2 | 2 | <span style="color:#1a7f37">+135</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+135</span> |
| [marcelocantos/chipwindow](https://github.com/marcelocantos/chipwindow) | 1 | 1 | <span style="color:#1a7f37">+72</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+72</span> |
| [marcelocantos/claudia](https://github.com/marcelocantos/claudia) | 1 | 3 | <span style="color:#1a7f37">+0</span> | <span style="color:#cf222e">−48</span> | <span style="color:#cf222e">−48</span> |
| [marcelocantos/holdstill](https://github.com/marcelocantos/holdstill) | 1 | 1 | <span style="color:#1a7f37">+54</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+54</span> |
| [marcelocantos/issuepipe](https://github.com/marcelocantos/issuepipe) | 1 | 15 | <span style="color:#1a7f37">+2,234</span> | <span style="color:#cf222e">−49</span> | <span style="color:#1a7f37">+2,185</span> |
| [marcelocantos/locum](https://github.com/marcelocantos/locum) | 1 | 1 | <span style="color:#1a7f37">+323</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+323</span> |
| [marcelocantos/membrane](https://github.com/marcelocantos/membrane) | 1 | 1 | <span style="color:#1a7f37">+112</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+112</span> |
| [marcelocantos/nightkernel](https://github.com/marcelocantos/nightkernel) | 1 | 1 | <span style="color:#1a7f37">+96</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+96</span> |
| [marcelocantos/openwindow](https://github.com/marcelocantos/openwindow) | 1 | 1 | <span style="color:#1a7f37">+53</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+53</span> |
| [marcelocantos/pageflip](https://github.com/marcelocantos/pageflip) | 1 | 51 | <span style="color:#1a7f37">+3,966</span> | <span style="color:#cf222e">−472</span> | <span style="color:#1a7f37">+3,494</span> |
| [marcelocantos/progress-reports](https://github.com/marcelocantos/progress-reports) | 1 | 3 | <span style="color:#1a7f37">+33</span> | <span style="color:#cf222e">−13</span> | <span style="color:#1a7f37">+20</span> |
| [marcelocantos/progress-reports-private](https://github.com/marcelocantos/progress-reports-private) | 1 | 0 | <span style="color:#1a7f37">+0</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+0</span> |
| [marcelocantos/reactionpath](https://github.com/marcelocantos/reactionpath) | 1 | 1 | <span style="color:#1a7f37">+82</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+82</span> |
| [marcelocantos/tapper](https://github.com/marcelocantos/tapper) | 1 | 10 | <span style="color:#1a7f37">+756</span> | <span style="color:#cf222e">−21</span> | <span style="color:#1a7f37">+735</span> |
| [marcelocantos/teddy](https://github.com/marcelocantos/teddy) | 1 | 1 | <span style="color:#1a7f37">+59</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+59</span> |
| [marcelocantos/threedee](https://github.com/marcelocantos/threedee) | 1 | 2 | <span style="color:#1a7f37">+631</span> | <span style="color:#cf222e">−2</span> | <span style="color:#1a7f37">+629</span> |

### Testing

| Repo | New tests | Notes |
|------|-----------|-------|
| [marcelocantos/spyder](https://github.com/marcelocantos/spyder) | ~450 | Standing orders, Wi-Fi devices, pairing and hermetic runs |
| [marcelocantos/jago](https://github.com/marcelocantos/jago) | ~330 | Runtime packs, oracle comparator, sweep and translator |
| [marcelocantos/pigeon](https://github.com/marcelocantos/pigeon) | ~200 | Tamper harness, model gates, protocol fixes |
| [marcelocantos/loadmon](https://github.com/marcelocantos/loadmon) | ~200 | Attribution, census, journeys under load |
| [marcelocantos/gouml](https://github.com/marcelocantos/gouml) | ~165 | TextLayout, JLaTeXMath, gate and fault suite |
| [squz/ge](https://github.com/squz/ge) | ~165 | Stream pacing, orientation, checks that can fail |
| [marcelocantos/vellum](https://github.com/marcelocantos/vellum) | ~140 | Contracts, Windows, skip census |
| [canticode/dropship](https://github.com/canticode/dropship) | ~140 | Protocol v1, authority, tenants |
| [marcelocantos/cv](https://github.com/marcelocantos/cv) | ~80 | Jobs, waits, leases and staleness |
| [marcelocantos/sawmill](https://github.com/marcelocantos/sawmill) | ~65 | gopls-backed verbs and refused edits |
| Other repos | ~150 | Lens characterisation, frontier fixes and sqlpipe machines |
| **Total** | **~2,085** | |

### Daily Activity

![Daily active repositories](daily-activity-2026-12-13.svg)

---

## Ideas & Innovations

### Convert the Seam, Not the Framework ([jago](https://github.com/marcelocantos/jago))

A Spring Boot application is a little application code on a very large framework, joined by a narrow declarative seam. jago **converts Spring's abstractions at their own level onto a Go runtime and translates only the application's own code**, so the framework never has to be ported. Whatever the transpiler cannot resolve becomes a question recorded as data, and an oracle that replays the original on the JVM decides whether the converted operation behaves the same.

### Record the JVM, Then Replay It ([jago](https://github.com/marcelocantos/jago))

Comparing a converted service with the original is only meaningful if the comparison knows what may legitimately differ. The oracle **records requests, responses and database traffic through a PostgreSQL wire proxy, with a noise model that bounds timestamps and freshness**, and computes coverage from the requests actually sent, so a mislabelled case is an error rather than a pass.

### Generate the Protocol, Then Model-Check the Generated Machine ([sqlpipe](https://github.com/marcelocantos/sqlpipe))

Hand-written session code drifts from its specification. sqlpipe **generates the replica and peer sessions from a state-machine definition and model-checks the generated machines with TLC**, which found defects in the sessions and more once restarts, failed effects and foreign commits were modelled. Recorded runs are then checked against `Sync.tla`.

### A Model Only Counts If Its Premises Are Reached ([pigeon](https://github.com/marcelocantos/pigeon))

A TLC model that never exercises its protocol passes trivially. Pigeon **fails any model unless its flow and premises are reached**, and pairs that with ProVerif models, a tamper harness across four client languages and a claims file that ties every published security claim to the checks that decide it and the red run of each check.

### Prove the Device Before Acting on It Unattended ([spyder](https://github.com/marcelocantos/spyder))

Standing orders change devices with nobody watching, and a device alias can come to point at different hardware. Spyder **routes every device change through one staged primitive, proves the device's identity before acting, and requires fresh authority at each unattended submission**, with unknown never treated as permission.

### Read the Assembly to Trust the Arithmetic ([gouml](https://github.com/marcelocantos/gouml))

Java rounds every floating-point operation, while a Go compiler may fuse a multiply and an add. Gouml **reads the assembly listing of its generated code with a compiler oracle** to confirm that no fused instruction changes a result, and checks the pinned JDK's native libraries, which do contract multiply-adds.

---

## Effort Estimate: Traditional vs. AI-Assisted

The week was dominated by a new transpiler built from research to a first oracle verdict in four days, alongside a fidelity campaign on a Java-to-Go port, a security campaign on an encrypted relay, device-lab automation and commercial store builds. The difficulty sat in reproducing Java and Spring semantics exactly, proving protocol security, and acting safely on physical devices.

### Per-Project Estimates

| Project | Person-days | Why it's hard |
|---------|-------------|---------------|
| jago | 90-140 | Spring configuration, MVC, Jackson, JDBC, transactions and security re-expressed in Go, a Java-faithful runtime, and an oracle comparing against the JVM. |
| gouml | 35-55 | TextLayout and shaping measured from a reference host, a JLaTeXMath transpilation, floating-point contraction, and a hardened parity gate. |
| pigeon | 25-40 | ProVerif and TLC modelling, tamper harnesses across four client languages, fuzzing and protocol edge cases. |
| spyder, ge | 40-62 | Unattended device authority, Wi-Fi device identity, headless and paced stream servers, foldables and store-ready templates. |
| sqlpipe | 14-22 | Sessions generated from state machines, TLC defect fixes, scoped replication and schema-change notification. |
| loadmon, cv, bullseye, mnemo, pressgang, plugins, sawmill | 30-46 | CPU and container attribution, job leases and waits, ledger attention, and gopls-backed refactoring. |
| vellum, orthograph, dropship | 16-26 | Rendering contracts, Windows test confinement, and a signed-command protocol with tenants and entitlements. |
| Lens passes and frontier fixes | 12-20 | Reading libraries for state, write-path and steady-state behaviour and fixing frontier defects. |
| Commercial work (Stock Cars, esfera2, yourworld, yourworld2, multimaze2) | 24-38 | Detail in the private companion. |

### The Diversity Tax

Spring Boot internals and the JVM's observable behaviour, Jackson and SnakeYAML, Java Unicode, regex and time semantics, PostgreSQL wire protocol, PlantUML and JLaTeXMath layout, HarfBuzz and OpenType shaping, floating-point contraction, ProVerif and TLA+, fuzzing, QUIC and relay admission, Android and iOS device automation, Play Billing, sokol streaming, SQLite replication and state-machine code generation, and the commercial products' own specialisms. No single specialist holds that range.

### Actual Human Effort This Week

| Project | Human hours | The human work |
|---------|-------------|----------------|
| jago | 8-13 | Design rulings, review adjudication and choosing pilots. |
| gouml | 5-8 | Rulings on host-dependent behaviour and drop lists. |
| pigeon | 3-5 | Deciding the security claims and review scope. |
| spyder, ge | 6-10 | Device checks and standing-order rules. |
| sqlpipe, loadmon, cv and other tooling | 6-10 | Release sign-off and design decisions. |
| vellum, orthograph, dropship | 3-5 | Product judgement and review. |
| Commercial work | 6-10 | Detail in the private companion. |
| Lens passes and frontier fixes | 2-4 | Choosing which findings to fix first. |

### What If It Were One Person?

The specialist band sums to roughly 286-449 person-days. A generalist would also need ramp-up on Spring internals, JVM semantics, protocol verification and mobile device automation.

### Bottom Line

| | Estimate |
|---|---|
| Single talented generalist (traditional) | **~356-548 person-days (~16.2-24.9 months)** |
| Specialist team (traditional) | **~286-449 person-days (~13.0-20.4 person-months)** |
| Actual human effort this week | **~39-65 hours (~4.9-8.1 person-days)** |
| **Multiplier vs. generalist** | **~44-112x** |
| **Multiplier vs. specialist team** | **~35-92x** |

The multiplier is highest on jago, where a large body of runtime behaviour had to be reproduced and checked against the JVM, and lowest where device checks, store processes and owner rulings set the pace.
