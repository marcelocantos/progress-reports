# Progress Reports

Weekly progress reports for Marcelo Cantos's AI-assisted development work.

Commercial work is included in the rolled-up metrics. Project-level detail for that work lives in a [private companion](https://github.com/marcelocantos/progress-reports-private); open-source `squz/ge` remains fully documented here.

## At a Glance

*48 weeks · 19 January – 20 December 2026*

- **~15,800 commits** landed to default branches across **42+ repositories** in **20+ languages**
- **~839–1,411 hours** of total human attention — the direction, review, and on-device testing a specification can't reach
- **~17.1–28.3 years** of a single talented generalist's full-time work, produced at a **19–112× multiplier**
- **~<span style="color:#1a7f37">+5.74M</span> net lines** of tracked change (excl. `vendor/` / `node_modules/` and the fleet `data/line-excludes.yaml` globs) — an activity signal, not hand-authored source

## The Journey So Far

Forty-eight weeks, from 19 January to 20 December 2026. About **15,800 commits** have landed on default branches across more than forty repositories and over twenty languages. A single talented generalist would need roughly **seventeen to twenty-eight years** to produce the same body of work, while the human attention behind it comes to about **840 to 1,410 hours**. The estimates are ranges, but the conclusion they support is firm: this is a volume and variety of engineering that one person does not deliver unaided.

The work has kept widening. It opened with games, engines, parsers and replication protocols, and grew into the tooling that lets many coding agents work at once: brokers, ledgers of targets, job runners, usage meters and device labs. Each tool was built by agents and then used to build the next, so capability compounded rather than merely accumulated.

What distinguishes the series is how seriously it treats proof. Formal models come with mutants that must fail, gates fail closed, and parity is measured against the real reference implementation rather than assumed. A growing share of effort goes to making checks able to fail and to recording what software does today before anyone decides whether it is right. When a port or a conversion is attempted, an oracle compares it with the original and its verdict is written down, including when the verdict is a failure.

The newest work goes deeper into other people's runtimes. A transpiler that rebuilds an enterprise Java application on a Go runtime now ships regular releases, renders the application's pages and forms, and is held to the histories the JVM records for workflow and messaging code. Alongside it, load monitors judge incidents only on time that was actually sampled, build gates measure against committed floors, and lab devices are kept current under rules that prove their authority. Games continue to stream to phones and foldables, and commercial titles move through store review.

The physical world still sets part of the pace. Device checks, store submissions and owner rulings cannot be hurried by more agents, and they are where the human hours go. The human role is direction and refusal: deciding what must be proved, rejecting what cannot be checked, and judging results on hardware. That is why the multiplier sits in the tens, and why the judgement that remains is the part that matters most.

![Daily active repositories — full timeline](reports/timeline.svg)

## Greatest Hits

The [top 50 achievements](docs/achievements.md) across all projects, ranked by meatiness.

## By Project

One page per repository, summarising its whole arc across the series: [docs/repos](docs/repos/README.md). Further journeys are in a [private companion](https://github.com/marcelocantos/progress-reports-private).

## Reports

<details>
<summary><a href="reports/weekly-report-2026-12-20.md"><b>2026-12-14…20</b></a> jago ten releases, PetClinic views and Temporal, loadmon incident windows, cv baselines, spyder install gates</summary>

<b>jago</b> shipped v0.1.0 through v0.10.0, rendered all 12 PetClinic templates, bound and validated its forms as Spring does, and built Go Temporal and Kafka workers whose histories match the JVM's. <b>loadmon</b> forecast the disk from one watched curve and judged incidents in sampled time, <b>cv</b> added committed, ratcheting baselines and fairer capacity drains, and <b>spyder</b> shipped seven releases with one owner of shared device state. 854 commits across 26 repos, ~8.2-12.7 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-12-13.md"><b>2026-12-07…13</b></a> jago Spring Boot to Go transpiler, gouml fidelity target achieved, pigeon security hardening, spyder standing orders, ge v0.92–v0.96</summary>

<b>jago</b> went from research to a first oracle verdict on converted Spring Boot code in four days, while <b>gouml</b> achieved its fidelity target 🎯T1.4 and <b>pigeon</b> hardened its protocol with ProVerif, TLC, tamper and fuzz testing. <b>spyder</b> shipped thirteen releases with standing orders for lab devices, <b>ge</b> five with headless, glass-paced stream servers, and <b>sqlpipe</b> generated its sessions from state machines. 1,705 commits across 52 repos, ~16.2-24.9 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-12-06.md"><b>2026-11-30…12-06</b></a> streamed games on devices, cv leases and gates, loadmon v0.3–v0.11, bullseye owner attention, gouml reference-host parity</summary>

<b>ge</b> and <b>spyder</b> stream a game's command stream, Opus audio and device effects to a player over <b>pigeon</b>, while <b>cv</b> shipped five releases built on SQLite leases and human gates, <b>loadmon</b> nine, and <b>bullseye</b> four. <b>gouml</b> measured fonts and Java semantics from its reference host, <b>orthograph</b> passed its Fold gate, and an audit sweep covered some thirty libraries. 633 commits across 57 repos, ~7.7-12.2 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-11-29.md"><b>2026-11-23…29</b></a> pigeon protocol v2, orthograph native 3D views, vellum v0.43–v0.49, spyder v0.112–v0.115, signed daemons, eight audit closures</summary>

<b>pigeon</b> moved to a Noise handshake implemented once in C and verified by models whose mutants must fail, while <b>orthograph</b> gained native 3D views, decals and replica-predicted undo. <b>vellum</b> shipped seven releases and <b>spyder</b> four, with <b>claudia</b>, <b>loadmon</b> and <b>tapper</b> one each. Eleven repositories now sign with a Developer ID and run daemons from a fixed signed copy, and eight libraries closed audit findings. 421 commits across 33 repos, ~6.8-10.7 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-11-22.md"><b>2026-11-16…22</b></a> gouml PlantUML parity gate, T3 Code fork releases v0.6–v0.7, spyder device health, den native installs, vellum viewer hardening</summary>

<b>gouml</b> ported a dozen more PlantUML diagram families behind a parity gate, and <b>t3code</b> shipped fork releases v0.6.0 and v0.7.0 with a repeatable upstream merge. <b>spyder</b> v0.111.0 reports device power and lock health, <b>den</b> installs Go module paths and reads formula dependencies natively, and <b>vellum</b> hardened its viewer so nothing a document names is fetched. <b>xbnf</b>, <b>ytt</b>, <b>vendep</b> and <b>sqlpipe</b> closed defect hunts, and nine daemons left supervisord. 298 commits across 29 repos, ~4.1-6.6 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-11-15.md"><b>2026-11-09…15</b></a> T3 Code plugin platform, bullseye T3 panels, orthograph v0.1.0 and Android, spyder simulator leases, go-decimal kernel performance, loadmon load accounting</summary>

<b>t3code</b> gained an external plugin protocol, and <b>bullseye</b> v0.59–v0.61 became its first daemon-hosted plugin. <b>orthograph</b> shipped v0.1.0 with an Android companion, <b>spyder</b> v0.105–v0.110 leases and prunes simulators, and <b>loadmon</b> became a load-accounting daemon. <b>go-decimal-proposal</b> tuned its decimal kernel through twelve pinned revisions, and <b>mnemo</b>, <b>vellum</b> and <b>claudia</b> shipped eight more releases. 487 commits across 20 repos, ~4.8-7.6 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-11-08.md"><b>2026-11-02…08</b></a> rustuml parity-recovery campaign, gouml Java-to-Go transpiler, claudia v0.81–v0.85 fleet autonomy, eighteen oracle-first repositories, sqlpipe Postgres runtime</summary>

<b>rustuml</b> ran a 680-commit parity campaign that made its gates fail closed. <b>gouml</b> began as a mechanical Java-to-Go transpiler for PlantUML. <b>claudia</b> shipped five releases of fleet-agent messaging, authority and interrupts, and <b>sqlpipe</b>, <b>mnemo</b>, <b>spyder</b>, <b>bullseye</b> and <b>vellum</b> shipped eight more. Eighteen new repositories, among them <b>killset</b>, <b>quorum</b>, <b>witness</b> and <b>relic</b>, were built around frozen exams. 1,099 commits across 42 repos, ~4.4-6.8 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-11-01.md"><b>2026-10-26…11-01</b></a> den goes Homebrew-free in three releases, fifteen claudia releases, jevons gated push, pigeon on Android</summary>

<b>den</b> v0.14–v0.16 installs and updates itself without Homebrew, builds from source in a sandbox under its own prefix, and refuses packages upstream disabled. <b>claudia</b> v0.66–v0.80 makes stops stop and guards shared clones. <b>jevons</b> replaced pull requests with a gated push whose gate fell from about two hours to eight minutes. <b>pigeon</b> v0.34–v0.35 runs its relay on Android over ngtcp2 and JNI. 572 commits across 29 repos, ~4.4-6.7 months traditional equivalent.
</details>

<details>
<summary><a href="reports/weekly-report-2026-10-25.md"><b>2026-10-19…25</b></a> jevons reaches a usable state, claudia restart-safe broker, spyder resident iOS agent, bullseye commit mode, loadmon born</summary>

<b>jevons</b> squash-landed its usable-state train (#74). <b>claudia</b> v0.58–v0.65 keeps seats alive across broker restarts. <b>spyder</b> v0.98–v0.102 runs a resident iOS agent per tethered iPhone. <b>bullseye</b> gained a commit mode, and <b>loadmon</b> began as a menu-bar load monitor. <b>vellum</b> shipped v0.29–v0.35, and <b>sqlpipe</b> shipped v0.33. 292 commits across 13 repos, ~2.9-4.5 months traditional equivalent.
</details>

<details>
<summary><a href="reports/weekly-report-2026-10-18.md"><b>2026-10-12…18</b></a> claudia in-place model switch and CLI era deleted, jevons fleet train landed, spyder XCTest agent, vellum on Windows</summary>

<b>claudia</b> v0.53–v0.56 lets a seat switch provider or model in place, deletes the tmux backend and legacy CLI transport after refusing every remaining spawn path, and records receipts and every physical provider attempt. <b>jevons</b> landed its long in-flight fleet train in two squash merges. <b>spyder</b> supervises one reusable XCTest agent per tethered iPhone; <b>vellum</b> v0.28.0 ships Windows; <b>serviceboard</b> cut v0.1.0. 173 commits across 12 repos, ~2.9-4.4 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-10-11.md"><b>2026-10-05…11</b></a> claudia request identity, sentinel disk trie, xbnf arr.ai parse, spyder USB channel, vellum offline KaTeX</summary>

<b>claudia</b> v0.49–v0.51 carries a host RequestID on the broker wire, stamps TurnID and FragmentSeq on OMP events, and refuses a payload that does not correlate. <b>sentinel</b> attributes disk fill to a per-volume size trie fed by FSEvents, with the root observer on stdio and Touch ID actually offered. <b>xbnf</b> made the arr.ai grammar's trees and greediness match wbnf, and a leaf alternation cut one file from 7.8 s to 84 ms. <b>spyder</b> routes the Android app channel over adb reverse; <b>vellum</b> v0.26.0 vendors KaTeX instead of fetching it. 136 commits across 13 repos, ~2.3-3.5 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-10-04.md"><b>2026-09-28…10-04</b></a> jevons control plane, claudia sidecar lifetime, spyder owner-review, memento</summary>

<b>jevons</b> v0.14–v0.15 landed last week's in-flight train: one seat Authority, worktree isolation with a merge-tree integrator, rename-proof mission bounds, and reap-not-park. <b>claudia</b> v0.45–v0.48 sealed the OMP sidecar to the broker that started it and put one access token per plan under a broker-owned refresh lock. <b>spyder</b> Verify became an owner-review product; <b>memento</b> and <b>jevons-mobile</b> founded. 562 commits across 15 repos, ~4.5-7.0 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-09-27.md"><b>2026-09-21…27</b></a> claudia OMP/Task/migration, spyder verify, sentinel, serviceboard, finance ledger, mnemo /health ~2ms</summary>

<b>claudia</b> v0.42–v0.44 sealed plan credentials into an encrypted file (never argv), advertised Bash/Read/Write/Glob/Grep on OMP seats, and made seat migration Claudia-owned with retained successor identity. <b>spyder</b> shipped <code>verify</code> — daemon-wide DAG workflows with live dashboard gates and unattended owner replay. <b>sentinel</b> and <b>serviceboard</b> founded; <b>finance</b> landed a dual-stream mid-cycle ledger; <b>mnemo</b> serves <code>/health</code> in ~2&nbsp;ms from the scheduler snapshot. 354 commits across many repos, ~3.5-5.5 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-09-20.md"><b>2026-09-14…20</b></a> claudia Resolve/pool/live-gates v0.32–v0.41, jevons survival oracles, continuous Lifeboat, threedee port closed, ge source-only, bullseye checks gate</summary>

<b>claudia</b> ran ten tags (v0.32–v0.41): Resolve as the sole placement chooser, a daemon pool for Acquire/Release, and live gates that stopped wall-clock weather deciding hermetic verdicts. <b>jevons</b> hardened seat-reap and Grok <code>GOAL_STATUS</code> closing. <b>csp</b> drove continuous Lifeboat choreography; <b>threedee</b> closed the OpenSCAD→build123d port under a mesh oracle; <b>ge</b> adopted source-only cook; <b>bullseye</b> made declared checks a real gate. 206 commits across 12 repos, ~2.8-4.3 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-09-13.md"><b>2026-09-07…13</b></a> arrai 42× evaluator, claudia host daemon, Lifeboat CSP demo, xbnf replaces wbnf, mnemo health without a fast tier</summary>

<b>arrai</b> closed the evaluator overhaul at 42× end-to-end against the v0.338.0 reconstruct baseline, then evaluated relation rows in-place under a seedless 64-bit hash. <b>claudia</b> v0.31.0 became a host daemon that parents every provider process and reclaims seats by name; <b>jevons</b> consumes it. <b>csp</b> shipped Lifeboat, a live orbital-dock demo of real CSP imps. <b>xbnf</b> can replace wbnf for arr.ai and emits an event stream that tiles the input. 115 commits across 12 repos, ~2.6-4.1 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-09-06.md"><b>2026-08-31…09-06</b></a> xbnf GLL+DFA engine, seven-language oracles, jevons vanilla retired, bullseye apply over HTTP, mnemo argv+zstd backups</summary>

<b>xbnf</b> went from empty repo to a GLL+DFA parser generator with seven live language tracks Failed=0 against present oracles and a KEEP-gated 2.88× JSON parse. <b>jevons</b> retired the vanilla cockpit and stopped treating Stop-Launch as a model switch. <b>bullseye</b> collapsed nine write verbs onto one apply engine and made HTTP the only transport. <b>mnemo</b> dropped stdio and compressed backups with zstd. 244 commits across 9 repos, ~2.8-4.3 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-08-30.md"><b>2026-08-24…30</b></a> React daily cockpit, model ladder fallback, mnemo compressed and weighed, interned arr.ai shapes, tapper ships the tap</summary>

<b>jevons</b> made the React cockpit the daily UI, persisted coalesced transcripts in SQLite, and taught an exhausted model to fall down its ladder rather than be re-briefed; the tmux anchor pane is what holds the fleet server open. <b>mnemo</b> compressed hot fields, cut backup retain from seven to one, and weighed the tool surface in bytes. <b>arr.ai</b> rebuilt tuples as interned shapes; <b>orthograph</b> became a Canticode product published through a new <b>tapper</b> rather than a CI secret; <b>finance</b> is a statement-transcript oracle with no data in the repo. 183 commits across 18 repos, ~3.0-4.8 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-08-23.md"><b>2026-08-17…23</b></a> host-owned MCP and a host-closed Session Goal, Exclusive MCP, bullseye stopped auto-commit, ytt split clocks, USB speed ratchet</summary>

<b>jevons</b> made the fleet interpretable — host-owned MCP, a Session Goal the host can close, Codex Session over app-server — and <b>claudia</b> cut five releases that are that substrate: an HTTP MCP proxy that never stores tokens, Exclusive mode, and host CloseGoal. <b>bullseye</b> stopped auto-committing the ledger; <b>ytt</b> split paced download from unthrottled analysis; <b>spyder</b> reports USB link speed as a ratchet. A Saturday entropy-audit documentation pass then touched sixty-eight other repositories. 411 commits across 78 repos (10 product), ~2.8-4.3 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-08-16.md"><b>2026-08-10…16</b></a> ghost Claude fleet recovered, mutual daemon/watchdog supervision, Claude cache-read ceiling, Codex provider, bullseye hang and SHA stability</summary>

<b>jevons</b> spent the week surviving a host-down incident: leftover Claude tmux windows rematerialised on every bounce until a 128 GB machine sat at load 267. Upgrade now adopts leftovers; the daemon and a launchd watchdog supervise each other. Last week's context ceiling started working once Claude's cached reads counted as context, then needed hysteresis so it would not become a treadmill. <b>claudia</b> v0.21.0 added Codex and a capability matrix that refuses fields a path cannot honour. <b>bullseye</b> v0.45.0 ended a UTF-8 hang. 263 commits across 8 repos, ~2.4-3.8 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-08-09.md"><b>2026-08-03…09</b></a> orthograph shared sketch surface built and shipped, jevons fleet spend oracle and context ceiling, worker write and commit guards, slacker browser OAuth, mnemo 70→18 tools</summary>

<b>orthograph</b> went from an empty repository to a <code>brew install</code>-able product in six days: a Pencil-first iPad sketch surface whose vector document lives on the Mac, readable and writable by agents over MCP. <b>jevons</b> landed 80 commits largely by supervising itself — a spend oracle decomposing cost as turns × calls × context, a hard context ceiling, wake coalescing after over half its costliest agent's prompts proved to be machine noise, a compare-and-swap write guard, and a <code>GIT_INDEX_FILE</code> commit gate. <b>slacker</b> replaced paste-a-token with browser OAuth over a TLS loopback callback; <b>mnemo</b> cut 70 MCP tools to 18; <b>mcpbridge</b> ended a self-feeding reload loop. 297 commits across 19 repos, ~2.3-3.8 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-08-02.md"><b>2026-07-27…08-02</b></a> summariser containment after a 4.3-billion-token runaway, ge gesture-hint service and tile pyramid, csp ARM64 stack analyser, mnemo cost engine, 40 releases</summary>

<b>mnemo</b> had its largest week of the series — fourteen releases — carrying streaming topic segmentation, a token-cost engine derived from published pricing, and the fix for a real incident: a summariser obeyed an instruction inside a transcript and spawned roughly 33,000 subagents. Closing it needed <b>claudia</b> v0.20.0 first, whose Task mode had never applied the tool restrictions the package documented. <b>ge</b> cut eight tags including a gesture-hint service where one timeline both draws an SDF hand and injects real touch events, and a tile-pyramid format whose coarse packs are byte prefixes of the fine ones. <b>csp</b> shipped an ARM64 stack analyser; <b>ytt</b> was ported to Go and lost a dependency doing it. 115 commits, 19 repos, 40 releases, ~1.1-1.8 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-07-26.md"><b>2026-07-20…26</b></a> writ declared-intent execution sandbox, blurter spool-first daemon released same-day, ge compressed textures + metrics ring, csp ~3× scheduler fix + Windows gate, ytt 16-day silent outage closed</summary>

<b>writ</b> went from empty repo to working MVP in four days: a declared intent manifest compiled into a macOS seatbelt profile, a manifest-keyed egress proxy, and a drift audit whose declared-versus-actual diff doubles as a prompt-injection detector — then hardened against its own red team. <b>blurter</b> was created and released the same day, inverting notification durability so delivery is recorded only once a sink confirms. <b>ge</b> cut four tags (engine-owned ASTC/ETC2 texture cook-and-load, a zero-I/O frame-metrics ring, SDL3 3.4.12), exposed through <b>spyder</b> as semantic hit-target and metrics tools. <b>csp</b> shipped a ~3× scheduler-thrash fix and a two-tier Windows gate; <b>ytt</b> ended a sixteen-day silent outage; <b>jevons</b> cut chat load from 15–20 s to ~1.5 s. 63 commits across 16 repos, ~0.8-1.3 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-07-19.md"><b>2026-07-13…19</b></a> ge Emscripten/WebGL2 browser platform, spyder wasm command-stream player, jevons MCP attach + fail-closed durability, csp ~146 ns channel hot-path, mnemo vault/plugins, sawmill 18-language matrix</summary>

<b>ge</b> shipped a fourth direct-mode platform (Emscripten/WebGL2, Asyncify-safe run loop) and a location-transparent command stream; <b>spyder</b> compiled the same player tree to a browser glass at ~55–60 fps SP2S plus health monitoring and host Starlark scripts. <b>jevons</b>/<b>claudia</b> closed silent toolless-overseer boots (session-scoped MCP attach, fail-closed resume, embedded web UI). <b>csp</b> flattened channel rendezvous to ~146 ns after measuring 16× negative scaling; <b>mnemo</b> vault wing + plugin system; <b>sawmill</b> 18-language matrix. 96 commits across 18 repos, ~0.7-1.2 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-07-12.md"><b>2026-07-06…12</b></a> pigeon crypto remediation, jevons v0.5.0 cockpit + live cost governance, ged→spyder control-plane migration, Grok provider rollout, bullseye four-tool ledger API</summary>

<b>pigeon</b> shipped six releases fixing a confirmed AES-GCM nonce-reuse race and re-architecting per-flow AEAD channels with a ZRTP-style SAS commit-reveal round. <b>jevons</b> v0.5.0 became a real fleet cockpit — a durable Butler/CEO thread model and a token-spend clamp-down born from a live money-loss incident. "Plateau P" retired the entire <b>ged</b> daemon and console and made <b>spyder</b> the sole control plane, streaming H.264 dev video end-to-end; <b>claudia</b> gained a Grok Task+Session provider (v0.15→v0.17) consumed by jevons and <b>mnemo</b>; <b>bullseye</b> collapsed to a four-tool ledger API. 120 commits across ~20 substantive repos, ~0.8-1.4 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-07-05.md"><b>2026-06-29…07-05</b></a> fleet-wide Fable-5 security audit + same-week remediation, ge bgfx eradication + TiltBuggy differential oracle, rustuml parity honesty ratchet, mnemo menu-bar navigator, sawmill discovery/retrieval tier</summary>

An AI-driven security and correctness audit swept eight repos, surfacing genuine criticals (a pigeon nonce-reuse race, a mnemo read-guard bypass, a sawmill root-escape) and shipping verify-first fixes the same week. <b>ge</b> finished eradicating bgfx (sokol_gfx the sole renderer, a −42.7k purge) and built a differential oracle harness making the revived 2013 <b>TiltBuggy</b> the executable ground truth for its box2d port. <b>rustuml</b> added a no-oracle parity ratchet that fails on unrecorded improvement; <b>mnemo</b> shipped a macOS menu-bar navigator and Codex ingest; <b>sawmill</b> landed an FTS5+PageRank+vector discovery tier; <b>claudia</b> shipped session rewind. 169 commits across 19 repos, ~0.7-1.2 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-06-28.md"><b>2026-06-22…28</b></a> den v1.0.0 release candidate, ge headless render-to-PNG + camera-basis GlobeController, rustuml real-world swimlane parity lock-down, mnemo daemon idle-CPU elimination</summary>

<b>den</b> reached its v1.0.0 release candidate — trust model, SAT-solver dependency resolution, source-build plus taps, and perf benchmarks clearing the v1 blockers. <b>ge</b> turned its GPU pipeline into a deterministic offline renderer (<code>ge::renderToPng</code> + <code>tiltbuggy render</code>, golden-image fixtures) and made <code>GlobeController</code> camera-orientation-agnostic; <b>rustuml</b> locked real-world swimlane parity (restaurant, shopping-cart, onboarding, approval, expense) atop last week's engine; <b>mnemo</b> eliminated daemon idle-CPU burn; <b>bullseye</b> v0.36 fixed an invariants-hook timeout hang. 74 commits across 11 substantive repos, ~0.9-1.4 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-06-21.md"><b>2026-06-15…21</b></a> rustuml second-generation swimlane layout engine, mnemo reliability suite (compaction healing, three-tier tests), bullseye five releases + GitHub issue mirror</summary>

The biggest week of the series. <b>rustuml</b> built its second-generation swimlane activity-layout engine — connector lane-tagging, per-lane MinMax columns, a cross-lane router, and N-branch fork-lane routing from simple through six-branch. <b>mnemo</b> healed the compaction-failure ratio and added a three-tier test architecture and a self-diagnostics suite; <b>bullseye</b> cut five releases including a GitHub issue mirror and CLI/MCP parity; <b>den</b> stood up its RC harness and publishing pipeline; <b>csp</b> completed the pull-based streaming cutover. 217 commits across 12 substantive repos, ~1.6-2.6 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-06-14.md"><b>2026-06-08…14</b></a> spyder iOS ≤16 automation over lockdown, csp pull-based io::source streaming, bullseye git-history ID allocator, ge SpriteBatch buffer-pool + app-channel telemetry, rustuml whole-diagram compression engine, vellum rich-text import</summary>

<b>spyder</b> shipped deploy, launch, and screenshot for iOS ≤16 devices over the lockdown protocol — no Developer-mode tunnel required — plus agent-consumable app-channel state slices with server-side jq filtering. <b>csp</b> inverted its networking to a pull-based <code>io::source</code> threaded through TLS and HTTP bodies; <b>bullseye</b> v0.30 derived target IDs from git history so parallel worktrees never collide; <b>ge</b> added a SpriteBatch overflow buffer-pool and blessed its app-channel telemetry pipe; <b>rustuml</b> ported PlantUML's whole-diagram ON_X compression engine and locked a long tail of golden parity; <b>vellum</b> v0.5.0 imports rich-text formats to Markdown. 75 commits across 8 substantive repos, ~1.2-1.9 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-06-07.md"><b>2026-06-01…07</b></a> rustuml PlantUML activity-diagram layout parity, ge eleven-release diagnostics + RPC-channel sprint, spyder bidirectional RPC channel, mnemo stuck-watcher fix</summary>

An authoring-heavy week led by <b>rustuml</b>, which committed fresh PlantUML activity-diagram layout parity straight to master — whole-diagram compression, branch/loop/switch tile geometry, sequence layout, swimlane lane-widths, and an ArchiMate rewrite, with 173 new tests. <b>ge</b> ran an eleven-release sprint adding a diagnostic render overlay, the app side of spyder's MessagePack-RPC channel, presentation-tilt, a simulator command-buffer-leak fix, and Android Vulkan/GLES backend selection. <b>spyder</b> shipped the bidirectional RPC channel and per-session log listener; <b>mnemo</b> killed a false stuck-watcher warning; <b>pigeon</b> landed a real-QUIC JNI transport. 432 commits across 11 repos, ~1.1-1.9 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-05-31.md"><b>2026-05-25…31</b></a> rustuml v0.7.0 strict-XML-parity merge (last week's in-flight work lands), ge bgfx→sokol_gfx renderer migration + prebuilt-vendor-lib cutover, cv v0.9.0 discovered-dependencies build model, mnemo compactor data-plane hardening</summary>

A consolidation-and-hardening week; the methodology now counts landed commits only, with in-flight work reported separately. Much of the raw total is <b>rustuml</b>'s v0.7.0 merge of the strict-XML-parity work previewed last week — the shipping event, not fresh authorship. <b>ge</b> migrated its renderer from bgfx to sokol_gfx, cut the iOS/Android build over to prebuilt vendor static libraries, moved the iOS build onto the xcodeproj-gem builder, and added simulator Metal-shader support. <b>cv</b> (renamed from mk) shipped v0.9.0 with a discovered-dependencies build model. <b>mnemo</b> hardened the compaction data plane, including a covering index taking a candidate query from ~30 min to 142 ms. Smaller landings across spyder, pigeon, and csp. 332 commits across 10 repos, ~0.7-1.3 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-05-24.md"><b>2026-05-18…24</b></a> mnemo eight releases (backup primitive + additive-only schema + daemon-boot workers), spyder self-healing tunnel + log-capture, ge sixteen-blocker mega-PR + IAP preps, pigeon seven-target cross-language fan-out, den PackageProvider abstraction</summary>

Twenty-one repositories landed work across library infrastructure, game-engine ship plumbing, and mobile release engineering. <b>mnemo</b> shipped eight releases building a backup primitive, an additive-only schema, eager daemon-boot workers, and a sweep of compactor/store hardening. <b>spyder</b> culminated in a tunnel daemon that self-heals on device-lifeline death, plus managed log-capture and usbmuxd wedge auto-recovery. <b>ge</b> landed a mega-PR closing sixteen release-blocker targets at once, plus IAP release preps with a StoreKit 2 Swift bridge. <b>den</b> shipped a PackageProvider abstraction making Homebrew one provider among many. <b>pigeon</b> ran a seven-target fan-out exercising its wire format across five language runtimes. Releases also landed for csp, sqlift, sqldeep, bullseye, and claudia. 124 commits across 21 repos, ~3.5-5 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-05-17.md"><b>2026-05-11…17</b></a> bullseye second schema simplification in two weeks (kind enum removed), ge::iap cross-platform module (StoreKit + Play Billing), pigeon five-language wire-format codegen, csp per-protocol dist split</summary>

<b>bullseye</b> shipped its second schema simplification in two weeks, retiring the kind enum, its edges, budgets, and tools in favour of fanout ordering — the conceptual shift being bullseye-the-tool as minimal substrate. <b>ge</b> added a cross-platform IAP module with StoreKit and Play Billing backends, a debug panel, and tiltbuggy as a real consumer. <b>pigeon</b> drove session activation through the generated state machine and shipped protogen wire-format codegen across Go/C/Swift/Kotlin/TypeScript with verified-identical byte vectors. <b>csp</b> split the dist amalgamation into six per-protocol drop-ins backed by linker dead-code elimination. Further landings across rustuml, mnemo, vellum, sawmill, sqldeep, and den. 142 commits across 18 repos, ~4.5-7.5 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-05-10.md"><b>2026-05-04…10</b></a> ge eighteen-release sprint building the canonical 2D/UI surface in five days, spyder pmd3-bridge wholesale deletion for direct go-ios binding, crosshair v0.1.0 public release</summary>

An eighteen-release sprint for <b>ge</b> built out the canonical 2D/UI surface in five days: physical-size sizing, device-tilt parallax, a canonical Activity, an SVG rasteriser, and the asset/sprite pipeline, with a compile-time public-surface audit. <b>spyder</b> shipped the architectural inversion — pmd3-bridge and devicectl decommissioned wholesale in favour of go-ios bound directly into the daemon with a device cache. <b>crosshair</b> shipped v0.1.0 as a public release — a Rust convergence-executor daemon for bullseye targets. Further work across sawmill, bullseye, sqlift, mnemo, pigeon, and csp. 158 commits across 16 repos, ~4-7 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-05-03.md"><b>2026-04-27…05-03</b></a> spyder eleven releases (transport recoverable/fatal split + pool redesign), csp QUIC transport on ngtcp2, ge v0.2-v0.4 Android lifecycle + iOS orientation lock, pigeon multi-client mux relay, sawmill AST-aware three-way merge</summary>

An eleven-release run for <b>spyder</b>: a bridge-transport recoverable-vs-fatal split killing the periodic daemon-panic wedge, autoawake opt-out, and a SQLite-ledger-backed adopt-from-live pool. <b>csp</b> v0.13.0 landed a working QUIC transport on ngtcp2 + PicoTLS with integration tests and six runnable example apps. <b>ge</b> shipped v0.2-v0.4 with Android background/foreground swap-chain survival, a dual renderer, and iOS orientation lock. <b>pigeon</b> landed the multi-channel API and multi-client mux relay; <b>sawmill</b> shipped an AST-aware three-way merge engine; <b>bullseye</b> cut three releases. <b>rustuml</b> extracted PlantUML font metrics from 125,710 text elements. New repos: <b>crosshair</b> and <b>mcpsafe</b>. 253 commits across 31 repos, ~5-8 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-04-26.md"><b>2026-04-20…26</b></a> mnemo eleven releases (Windows MSI + ARM64 + mTLS federation + four MCP tools), spyder ten releases completing the pmd3-bridge migration, bullseye six releases</summary>

An eleven-release week for <b>mnemo</b>: a Windows double-click installer, llvm-mingw ARM64, per-user Windows Service registration, mTLS federation across linked instances, an idempotent indexer, and four new MCP tools. <b>spyder</b> completed the KeepAwake-to-bundled-pmd3-bridge migration across ten releases. <b>bullseye</b> shipped the envelope-leak validation guard, the set-aside status, and the validate split. <b>sawmill</b> shipped a SQLite-backed git AST index, semantic blame and bisect, the pattern-equivalence pillar, and an auto-fix loop. Further releases across csp, pigeon, mcpbridge, doit, ytt, and vellum. 355 commits across 20 repos, ~5-8 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-04-19.md"><b>2026-04-13…19</b></a> pageflip + spyder launched (2 new brew-installable products), mnemo v0.16-v0.21 (image/OCR/CLIP indexing + live compaction + connection identity + HTTP transport collapse + Windows), pigeon TLA+-verified cutover + ngtcp2 QUIC C + multi-client pairing, ge v0.1.0 with engine/render/bridge split, bullseye per-repo storage redesign</summary>

Greenfield-plus-depth week: <b>pageflip</b> shipped v0.1.0 as a Rust+Go meeting-capture pipeline with macOS Vision face-blur, OCR PII redaction, ScreenCaptureKit audio with compile-time egress gate via sealed types, WhisperX+pyannote diarisation, and a Go meetcat shell spawning 5 claudia-backed specialist agents (skeptic/constructive/neutral/dejargoniser/contradictions) with artefact writer. <b>spyder</b> shipped v0.1.0→v0.5.0 in 3 days as an HTTP MCP server for cross-platform mobile orchestration with iOS (pymobiledevice3+CoreDevice) and Android (adb) adapters, reservation system, screen recording, crash collection, network shaping, and run artefacts. <b>mnemo</b> climbed v0.16→v0.21 (6 releases) adding image/OCR/CLIP indexing via Anthropic vision API, a live compaction lifecycle with claudia.Task LLM summariser, a connection-identity pivot that re-keyed session chains around daemon connections, HTTP MCP transport collapse, and native Windows support. <b>pigeon</b> v0.17.0 added a TLA+-verified (159K states) drain-window cutover protocol, ngtcp2 QUIC C transport vtable, one-time-token multi-client pairing. <b>squz/ge</b> v0.1.0 with engine/render/bridge subsystem split, Android text rendering (SDL_ttf vendored), GPU YUV colour-space conversion, physical-device matrix cells passing on iOS+Android. <b>bullseye</b> v0.15→v0.17 redesigned storage from machine-wide to per-repo path-driven discovery. <b>doit</b> v0.6.0 added shell-script SHA-256 approval gate, process-group timeouts, and audit-log-driven duration anomaly detection. <b>jevons</b> v0.4.0 added mTLS CA + device provisioning + cross-repo active-work dashboard. 391 commits across 21 repos. ~5.5-9 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-04-12.md"><b>2026-04-06…12</b></a> bullseye v0.5-v0.14 (portfolio WSJF, cross-repo convergence), mnemo v0.4-v0.15 (11 new tools, session chains), pigeon pure C client library, claudia bootstrap to tmux agent pool, sawmill git history indexing</summary>

MCP ecosystem maturation week: <b>bullseye</b> reached v0.14.0 with portfolio-level WSJF ranking, cross-repo dependency edges, and convergence gap analysis (75 commits, 10 releases). <b>mnemo</b> climbed from v0.4.0 to v0.15.0 with 11 new tools including session chains, CI indexing, and self-healing streams (81 commits). <b>pigeon</b> gained a pure C client library with amalgamated distribution and cross-language crypto vector tests (v0.16.0). <b>claudia</b> went from bootstrap to tmux-backed agent pool with warm spawning and session chains (v0.6.0). <b>sawmill</b> added git history AST indexing, 7 new MCP tools, and global daemon (v0.9.0). 646 commits across 28 repos. ~6-9 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-04-05.md"><b>2026-03-30…04-05</b></a> sawmill Rust-to-Go rewrite + open-source (11 frontier milestones), pigeon session protocol with generated state machines (Go/Swift/Kotlin/TS) + TLA+, sqldeep XML literals through 10 releases, csp v0.6-v0.8</summary>

<b>sawmill</b> complete Rust-to-Go rewrite with daemon architecture, open-sourced with 11 frontier milestones (Phases 2-6, Frontiers A-E, K), binary hash handshake, zero-project-footprint state, v0.2.0-v0.6.0. <b>pigeon</b> (renamed from tern) unified session protocol in YAML with code generators producing typed state machines in Go/Swift/Kotlin/TypeScript, TLA+ generator rewritten to pure TLA+ with channel elimination (121 states, &lt;1s), path-switching with chaos tests, v0.9.0-v0.14.0. <b>sqldeep</b> XML/HTML literal syntax, BLOB protocol, JSONML, JSX, boolean semantics, interactive CLI, v0.9.0-v0.18.0. <b>csp</b> fd_t, file I/O, 3 example apps, v0.6.0-v0.8.0. <b>ge</b> H.264 pivot, engine ownership. 432 commits across 15 repos. ~5-7 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-03-29.md"><b>2026-03-23…29</b></a> csp M:N-only scheduler (663/663 tests, quiescence scope, TLA+), rustuml 6 renderer rewrites for exact SVG parity, den Rust-to-C++ rewrite with 5 audit rounds, sqlpipe predicate VM + convergence loop, tern 97.5% protocol coverage + fault injection, ge NetworkBackend + H.264 streaming</summary>

<b>csp</b> M:N-only scheduler migration complete — 663/663 tests, quiescence scope primitive, fake_clock auto-advance, 6 TLA+ specs, 5 targets achieved, v0.5.0. <b>rustuml</b> 6 renderer rewrites for exact PlantUML SVG parity using Java AWT binary-fraction font metrics, oracle test framework, Graphviz integration, v0.3.0–v0.5.0. <b>den</b> complete Rust-to-C++ rewrite with independent package store, source builds via bundled Ruby, 5 adversarial audit rounds (100+ findings), v0.1.0–v0.3.0. <b>sqlpipe</b> relational algebra engine with predicate pushdown, bytecode VM, TLA+-verified convergence loop, v0.15.0–v0.17.0. <b>tern</b> coverage push to 97.5% protocol, faultproxy UDP fault injection, channel API, large datagram fragmentation, v0.3.0–v0.9.0. <b>ge</b> scene protocol E2E, NetworkBackend (bgfx RendererContextI over the wire), H.264 streaming with zero-copy IOSurface. <b>jevon</b> Grok Realtime voice bridge, desktop web UI, WKWebView native path. 574 commits across 9 repos. ~5-8 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-03-22.md"><b>2026-03-16…22</b></a> rustuml from zero to 12,500 golden tests (18 diagram types), tern extracted as standalone WebTransport relay (5-platform clients, Fly.io), cworkers C rewrite (35KB), jevon protocol state machine + TLA+, den bootstrapped</summary>

<b>rustuml</b> from initial commit to 18 diagram types with 12,500+ golden test pairs against Java PlantUML reference, TIM preprocessor, PNG/PDF/EPS output. <b>tern</b> extracted from jevon into standalone WebTransport relay with Go/Swift/Kotlin/TypeScript clients, raw QUIC + WebTransport, LAN direct upgrade, deployed to Fly.io. <b>cworkers</b> rewritten from Go to C (35KB binary) with Go TUI dashboard. <b>jevon</b> protocol state machine framework with TLA+ formal verification, research paper. <b>ge</b> Dawn removal complete, bgfx globe rendering, scene display list protocol, H.264 dev mode. <b>den</b> bootstrapped as Rust Homebrew reimplementation. 246 commits across 11 repos. ~6-9 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-03-15.md"><b>2026-03-09…15</b></a> GPU parity optimizer (JFA + differential evolution), server-driven iOS Lua runtime, cworkers v0.1-v0.9 in one week, sqldeep recursive tree construction, linq v2 iter.Seq migration</summary>

A GPU-accelerated visual parity optimizer — 5 WGSL compute shaders (Sobel, JFA, Chamfer distance), differential evolution tuning ~17 parameters at ~50 eval/sec. <b>cworkers</b> from initial commit to MCP server + Svelte dashboard across 9 releases. <b>jevon</b> server-driven Lua UI on iOS (26 SwiftUI builders, sqlpipe sync). <b>sqldeep</b> recursive tree construction via 3-CTE bracket injection (v0.6-v0.8). <b>linq</b> v2 iter.Seq migration. <b>csp</b> processor reuse fix + 3 research papers. 228 commits across 13 repos. ~5.5-9 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-03-08.md"><b>2026-03-02…08</b></a> csp channel use-after-free fix + buffered channels, jevon iOS app + QR discovery, frozen zero-alloc reads</summary>

<b>csp</b> channel use-after-free fix, buffered channels, CI flake resolution, Windows port completion (v0.3.0). <b>jevon</b> renamed from dais with iOS app, QR server discovery, filesystem session discovery, trust model. <b>frozen</b> zero-alloc read path (v1.10.0, v1.11.0). <b>ge</b> protocol v4 with orientation pipeline and reconnect reliability. SQL stack: sqldeep PostgreSQL backend, sqlift C-only API, sqlpipe Go wrapper. 305 commits across 15 repos. ~5-9 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-03-01.md"><b>2026-02-23…03-01</b></a> csp 5-phase Windows port + TLA+ verification, frozen H128 500x equality speedup, sqldeep transpiler from scratch, dais + doit new Claude Code tools, Unity 6 + null-ref audit</summary>

<b>csp</b> completed a full 5-phase Windows port (kqueue/epoll/Windows thread pool reactors), TLA+ formal verification for 4 concurrent protocols, and ARM64 thread-local corruption fix. <b>frozen</b> H128 128-bit content hash + recursive XOR hash (h0) delivering 500x set inequality speedup. <b>sqldeep</b> built from scratch as SQL transpiler with FK-guided join path algebra (4 releases). <b>dais</b> multi-session Claude Code orchestrator and <b>doit</b> three-level capability broker both designed and shipped. <b>sqlift</b> Go port with cross-language hash verification (6 releases). A Unity 6 upgrade landed with a 61-finding null-ref audit. 364 commits across 13 repos. ~6-10 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-02-22.md"><b>2026-02-16…22</b></a> csp extraction-to-platform (133 commits, 100+ combinators, topology surgery, TLA+, C++23), mk build tool from scratch to Homebrew, sqlift + sqlpipe new libraries</summary>

<b>csp</b> went from M:N scheduler to full platform: 100+ stream combinators, channel topology surgery (swap/fuse/splice/tap), cancellation framework with cancel-aware TLS, kqueue I/O, TLA+ verification (9+ models), C++23 migration, demand-paged stacks, dynamic scoping, 6-paper engineering series. <b>mk</b> built from scratch as a modern build tool (pattern rules, parallel execution, stdlib) and shipped 5 releases to Homebrew. Two new C++ libraries: <b>sqlift</b> (declarative SQLite migration) and <b>sqlpipe</b> (streaming SQLite replication). The game engine was rebranded from sq to <b>ge</b>. 313 commits across 11 repos. ~10-17 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-02-15.md"><b>2026-02-09…15</b></a> csp library born (M:N threading, timers, sanitizers), gg CLI overhaul, universal grammar research</summary>

<b>csp</b> extracted and rapidly expanded with timer channels, M:N scheduling, sanitizer support, and microbenchmarking. <b>gg</b> comprehensive CLI overhaul (interactive installer, shell injection elimination, 27 integration tests, CI). <b>wbnf</b> universal grammar research paper. <b>arrai</b> strategic analysis. 129 commits across 10 repos. ~6-11 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-02-08.md"><b>2026-02-02…08</b></a> wire-based remote rendering architecture, engine extraction completion, bgfx-to-Dawn migration, progressive mip streaming with ASTC compression, RAII live resize</summary>

Engine work dominated: completed engine extraction into the sq submodule (the forerunner of ge), migrated from bgfx to Dawn/WebGPU, built wire-based remote rendering with headless server and mobile receivers, progressive mipmapped texture streaming with ASTC compression (4x faster startup), mip cache probe protocol. iOS and Android receiver support. 77 commits across 1 repo. ~3-5 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-02-01.md"><b>2026-01-26…02-01</b></a> 60-commit explosion (GPU atlas, RAII architecture, constrained Delaunay, damped rotation, engine extraction begins)</summary>

A globe prototype exploded from 8 commits to a full application: GPU texture atlas generation with two-pass antimeridian handling, RAII resource architecture, Triangle-based constrained Delaunay triangulation replacing earcut, JSON manifest + binary mesh pack asset pipeline, damped globe rotation with frame-rate-independent decay, translucent bathymetry ocean, visual regression tests, and engine extraction into sq/ directory. 61 commits across 2 repos. ~2-4 months traditional equivalent.

</details>

<details>
<summary><a href="reports/weekly-report-2026-01-25.md"><b>2026-01-19…25</b></a> first week of AI-assisted development, globe prototype born, Android 16KB page compliance, iOS resolution fix</summary>

First week of AI-assisted development. A globe rendering prototype was born with bgfx/SDL3, ESRI shapefile parsing, country outline rendering, and pImpl architecture from day one. Android build stabilisation: Gradle cache debugging, Facebook SDK regression workaround, version code bump. An iPhone resolution scaling fix and project documentation. 15 commits across 3 repos. ~1-2 months traditional equivalent.

</details>

## Metrics

Figures come from qualitative per-repository reads of the actual commits, scored on four axes (impact, platform depth, correctness surface, scope) and converted into traditional-development equivalents under both a single-generalist and specialist-team model. Every number is a range. See [docs/methodology.md](docs/methodology.md) for the full derivation.

Each row packs the period stats into one cell — commits (ℂ), lines added/removed in kloc (☲), actual human hours (**AI**), single-generalist months-equivalent (**H**), and gain multiplier (×).

| Week&nbsp;ℂommits&nbsp;☲±kloc<br>AI&nbsp;Human&nbsp;boost× | Highlights |
|--------|------------|
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-12-20.md">12-14</a>&nbsp;ℂ854&nbsp;☲<span style="color:#1a7f37">+230</span><span style="color:#cf222e">-46</span>\*<br><b>AI</b>28-46h&nbsp;<b>H</b>8.2-12.7mo&nbsp;31-80× | jago ten releases, PetClinic views and Temporal, loadmon incident windows, cv baselines. \*new globs: jago measurements, replay reports and try reports |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-12-13.md">12-07</a>&nbsp;ℂ1705&nbsp;☲<span style="color:#1a7f37">+594</span><span style="color:#cf222e">-58</span>\*<br><b>AI</b>39-65h&nbsp;<b>H</b>16.2-24.9mo&nbsp;44-112× | jago Spring-to-Go transpiler, gouml fidelity target, pigeon security hardening, spyder standing orders. \*new globs: jago fixtures, gouml jlm |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-12-06.md">11-30</a>&nbsp;ℂ633&nbsp;☲<span style="color:#1a7f37">+194</span><span style="color:#cf222e">-16</span>\*<br><b>AI</b>32-52h&nbsp;<b>H</b>7.7-12.2mo&nbsp;26-67× | streamed games on devices, cv leases and gates, loadmon nine releases, bullseye owner attention, audit sweep. \*new globs: gouml triage and captures, yourworld2 cubemap dumps |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-11-29.md">11-23</a>&nbsp;ℂ421&nbsp;☲<span style="color:#1a7f37">+218</span><span style="color:#cf222e">-58</span>\*<br><b>AI</b>28-46h&nbsp;<b>H</b>6.8-10.7mo&nbsp;26-66× | pigeon protocol v2, orthograph native 3D, vellum seven releases, signed daemons, audit closures. \*new globs: pigeon dist, orthograph testdata, hms generated |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-11-22.md">11-16</a>&nbsp;ℂ298&nbsp;☲<span style="color:#1a7f37">+160</span><span style="color:#cf222e">-26</span>\*<br><b>AI</b>22-38h&nbsp;<b>H</b>4.1-6.6mo&nbsp;19-52× | gouml parity gate, T3 Code fork releases, spyder device health, den native installs, vellum viewer hardening. \*new glob: den test corpus |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-11-15.md">11-09</a>&nbsp;ℂ487&nbsp;☲<span style="color:#1a7f37">+189</span><span style="color:#cf222e">-28</span>\*<br><b>AI</b>20-36h&nbsp;<b>H</b>4.8-7.6mo&nbsp;23-65× | T3 Code plugins, bullseye T3 panels, orthograph v0.1.0, spyder simulator leases, decimal kernel tuning. \*new globs: t3code Vendor, decimal benchmark dumps |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-11-08.md">11-02</a>&nbsp;ℂ1099&nbsp;☲<span style="color:#1a7f37">+385</span><span style="color:#cf222e">-34</span>\*<br><b>AI</b>20-38h&nbsp;<b>H</b>4.4-6.8mo&nbsp;20-55× | rustuml parity campaign, gouml transpiler, claudia v0.81–v0.85, eighteen oracle-first repos, sqlpipe Postgres. \*new globs: rustuml reviews, gouml pu |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-11-01.md">10-26</a>&nbsp;ℂ572&nbsp;☲<span style="color:#1a7f37">+211</span><span style="color:#cf222e">-33</span>\*<br><b>AI</b>18-35h&nbsp;<b>H</b>4.4-6.7mo&nbsp;20-60× | den Homebrew-free v0.14–v0.16, claudia v0.66–v0.80, jevons gated push, pigeon Android. \*new glob: jevons Android native vendored C/C++ |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-10-25.md">10-19</a>&nbsp;ℂ292&nbsp;☲<span style="color:#1a7f37">+86</span><span style="color:#cf222e">-16</span><br><b>AI</b>13-24h&nbsp;<b>H</b>2.9-4.5mo&nbsp;20-55× | jevons usable state, claudia v0.58–v0.65 restart-safe broker, spyder resident iOS agent, bullseye commit mode, loadmon. |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-10-18.md">10-12</a>&nbsp;ℂ173&nbsp;☲<span style="color:#1a7f37">+61</span><span style="color:#cf222e">-58</span>\*<br><b>AI</b>12-21h&nbsp;<b>H</b>2.9-4.4mo&nbsp;25-55× | claudia v0.53–v0.56 in-place switch and CLI deletion, jevons train landed, spyder XCTest agent, vellum Windows. \*think vault excluded |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-10-11.md">10-05</a>&nbsp;ℂ136&nbsp;☲<span style="color:#1a7f37">+16</span><span style="color:#cf222e">-1</span>\*<br><b>AI</b>14-24h&nbsp;<b>H</b>2.3-3.5mo&nbsp;25-40× | claudia v0.49–v0.51 request identity, sentinel disk trie, xbnf greedy parse, vellum offline KaTeX. \*xbnf stdlib pin excluded |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-10-04.md">09-28</a>&nbsp;ℂ562&nbsp;☲<span style="color:#1a7f37">+99</span><span style="color:#cf222e">-13</span>\*<br><b>AI</b>24-40h&nbsp;<b>H</b>4.5-7.0mo&nbsp;30-50× | jevons control plane, claudia sidecar lifetime, spyder owner-review. \*new globs: pubspec.lock, Unity Tracks |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-09-27.md">09-21</a>&nbsp;ℂ354&nbsp;☲<span style="color:#1a7f37">+55</span><span style="color:#cf222e">-6</span>\*<br><b>AI</b>19-32h&nbsp;<b>H</b>3.5-5.5mo&nbsp;30-55× | claudia OMP/Task/migration, spyder verify, sentinel, serviceboard, finance, mnemo /health ~2ms. \*new glob: skills/synced/** |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-09-20.md">09-14</a>&nbsp;ℂ206&nbsp;☲<span style="color:#1a7f37">+47</span><span style="color:#cf222e">-12</span><br><b>AI</b>16-27h&nbsp;<b>H</b>2.8-4.3mo&nbsp;30-55× | claudia Resolve/pool/live-gates v0.32–v0.41, jevons survival, continuous Lifeboat, threedee port closed, ge source-only, bullseye checks. |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-09-13.md">09-07</a>&nbsp;ℂ115&nbsp;☲<span style="color:#1a7f37">+49</span><span style="color:#cf222e">-8</span>\*<br><b>AI</b>16-28h&nbsp;<b>H</b>2.6-4.1mo&nbsp;35-60× | arrai 42× evaluator, claudia broker daemon, Lifeboat, xbnf replaces wbnf. \*new glob: arrai reconstruct pb+vendor |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-09-06.md">08-31</a>&nbsp;ℂ244&nbsp;☲<span style="color:#1a7f37">+69</span><span style="color:#cf222e">-80</span>\*<br><b>AI</b>16-26h&nbsp;<b>H</b>2.8-4.3mo&nbsp;40-70× | xbnf GLL+DFA, vanilla retired, bullseye apply/HTTP, mnemo argv+zstd. \*new globs: xbnf corpora, jevons audit JSON; jevons −52k vanilla delete |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-08-30.md">08-24</a>&nbsp;ℂ183&nbsp;☲<span style="color:#1a7f37">+116</span><span style="color:#cf222e">-8</span>\*<br><b>AI</b>18-30h&nbsp;<b>H</b>3.0-4.8mo&nbsp;40-70× | React daily + statedb, ladder fallback, mnemo retain=1, interned arr.ai shapes, tapper. \*new globs: mnemo zstd, housekeeping snapshots; orthograph +41k conversion squash |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-08-23.md">08-17</a>&nbsp;ℂ411&nbsp;☲<span style="color:#1a7f37">+99</span><span style="color:#cf222e">-63</span>\*<br><b>AI</b>16-26h&nbsp;<b>H</b>2.8-4.3mo&nbsp;40-70× | host-owned MCP + CloseGoal, Exclusive MCP, bullseye dirty-ledger, ytt split clocks. \*sawmill wipe +1/−55k; no new globs; +8.0k/−2.1k lockfile and ledger omitted |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-08-16.md">08-10</a>&nbsp;ℂ263&nbsp;☲<span style="color:#1a7f37">+83</span><span style="color:#cf222e">-10</span>\*<br><b>AI</b>14-24h&nbsp;<b>H</b>2.4-3.8mo&nbsp;40-70× | ghost-fleet adopt + mutual supervision, Claude cache-read ceiling, Codex refusal matrix, bullseye SHA. \*no new exclude globs; +5.3k/−0.6k lockfile and ledger omitted |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-08-09.md">08-03</a>&nbsp;ℂ297&nbsp;☲<span style="color:#1a7f37">+252</span><span style="color:#cf222e">-14</span>\*<br><b>AI</b>18-30h&nbsp;<b>H</b>2.3-3.8mo&nbsp;60-95× | orthograph 0→brew in six days, jevons spend oracle + context ceiling + worker write/commit guards, slacker TLS OAuth, mnemo 70→18 tools. \*three new exclude globs: orthograph SPM build tree, both report repos' `reports/`+`docs/` (history rewrite re-added the back-catalogue) — +72k/−4.9k omitted |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-08-02.md">07-27</a>&nbsp;ℂ115&nbsp;☲<span style="color:#1a7f37">+82</span><span style="color:#cf222e">-9</span>\*<br><b>AI</b>14-24h&nbsp;<b>H</b>1.1-1.8mo&nbsp;35-60× | summariser containment after a 4.3B-token runaway, ge gesture hints + tile pyramid, csp ARM64 stack analyser, mnemo cost engine, ytt Go port. 40 releases. \*+8.2k/−2.8k bulk omitted; no new globs |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-07-26.md">07-20</a>&nbsp;ℂ63&nbsp;☲<span style="color:#1a7f37">+27</span><span style="color:#cf222e">-7</span>\*<br><b>AI</b>12-20h&nbsp;<b>H</b>0.8-1.3mo&nbsp;30-50× | writ declared-intent sandbox, blurter released same-day, ge textures + metrics ring (4 tags), csp ~3× scheduler fix + Windows gate, ytt 16-day outage closed. \*six new exclude globs this week: ge `headers/`+`prebuilt/`, csp `dist/`, lockfiles, `bullseye.yaml` (+2.9k/−1.2k omitted) |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-07-19.md">07-13</a>&nbsp;ℂ96&nbsp;☲<span style="color:#1a7f37">+132</span><span style="color:#cf222e">-13</span>\*<br><b>AI</b>11-18h&nbsp;<b>H</b>0.7-1.2mo&nbsp;30-55× | ge web platform (Emscripten/WebGL2), spyder wasm command-stream glass, jevons MCP attach + fail-closed durability, csp ~146 ns hot-path, mnemo vault/plugins, sawmill 18-language matrix. \*+770k vendor omitted (spyder +731k, ge +38k); goldens + ge verdicts still in ☲ |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-07-12.md">07-06</a>&nbsp;ℂ120&nbsp;☲<span style="color:#1a7f37">+93</span><span style="color:#cf222e">-33</span>\*<br><b>AI</b>14-24h&nbsp;<b>H</b>0.8-1.4mo&nbsp;35-60× | pigeon crypto remediation (AES-GCM nonce-reuse), jevons v0.5.0 cockpit + cost governance, ged→spyder Plateau P, Grok provider rollout, bullseye four-tool API. \*+35k vendor omitted (bullseye +29k, +5k elsewhere) |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-07-05.md">06-29</a>&nbsp;ℂ169&nbsp;☲<span style="color:#1a7f37">+55</span><span style="color:#cf222e">-50</span><br><b>AI</b>13-23h&nbsp;<b>H</b>0.7-1.2mo&nbsp;30-55× | fleet-wide Fable-5 security audit + remediation (8 repos), ge bgfx eradication + TiltBuggy differential oracle, rustuml parity honesty ratchet, mnemo menu-bar navigator, sawmill discovery/retrieval tier. |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-06-28.md">06-22</a>&nbsp;ℂ74&nbsp;☲<span style="color:#1a7f37">+334</span><span style="color:#cf222e">-20</span>\*<br><b>AI</b>9-15h&nbsp;<b>H</b>0.9-1.4mo&nbsp;20-40× | den v1.0.0 RC (trust model, SAT solver), ge headless render-to-PNG + GlobeController, rustuml real-world swimlane parity, mnemo idle-CPU elimination. \*Unity-regenerated assets still in ☲ |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-06-21.md">06-15</a>&nbsp;ℂ217&nbsp;☲<span style="color:#1a7f37">+40</span><span style="color:#cf222e">-10</span><br><b>AI</b>14-24h&nbsp;<b>H</b>1.6-2.6mo&nbsp;28-46× | rustuml swimlane-v2 engine, mnemo reliability suite (compaction/three-tier), bullseye five releases + issue mirror. |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-06-14.md">06-08</a>&nbsp;ℂ75&nbsp;☲<span style="color:#1a7f37">+25</span><span style="color:#cf222e">-4</span><br><b>AI</b>9-15h&nbsp;<b>H</b>1.2-1.9mo&nbsp;18-30× | spyder iOS ≤16 lockdown, csp pull-based io::source, bullseye git-history ID allocator, ge SpriteBatch pooling, rustuml compression-engine port, vellum rich-text import. |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-06-07.md">06-01</a>&nbsp;ℂ432&nbsp;☲<span style="color:#1a7f37">+54</span><span style="color:#cf222e">-11</span><br><b>AI</b>9-15h&nbsp;<b>H</b>1.1-1.9mo&nbsp;25-45× | rustuml PlantUML activity-diagram layout parity, ge eleven-release diagnostics/RPC sprint, spyder bidirectional RPC channel. |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-05-31.md">05-25</a>&nbsp;ℂ332\*&nbsp;☲<span style="color:#1a7f37">+445</span><span style="color:#cf222e">-16</span>\*<br><b>AI</b>6-10h&nbsp;<b>H</b>0.7-1.3mo&nbsp;20-35× | rustuml v0.7.0 XML-parity merge, ge bgfx→sokol_gfx migration + prebuilt-vendor cutover, cv discovered-dependencies build model, mnemo compactor data-plane hardening. \*landed-only; 269 are rustuml's previewed-last-week merge; +27k vendor omitted (ge +27k); ge prebuilt/header bulk outside vendor/ still in ☲ |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-05-24.md">05-18</a>&nbsp;ℂ124&nbsp;☲<span style="color:#1a7f37">+121</span><span style="color:#cf222e">-31</span><br><b>AI</b>18-28h&nbsp;<b>H</b>3.5-5mo&nbsp;30-50× | mnemo eight releases (backup + schema + workers), spyder self-healing tunnel, ge sixteen-blocker mega-PR, pigeon five-runtime fan-out, den PackageProvider. |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-05-17.md">05-11</a>&nbsp;ℂ142&nbsp;☲<span style="color:#1a7f37">+40</span><span style="color:#cf222e">-16</span><br><b>AI</b>13-25h&nbsp;<b>H</b>4.5-7.5mo&nbsp;30-65× | bullseye kind-enum removal (second schema cut in two weeks), ge::iap cross-platform module, pigeon five-language wire-format codegen. |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-05-10.md">05-04</a>&nbsp;ℂ158&nbsp;☲<span style="color:#1a7f37">+28</span><span style="color:#cf222e">-18</span><br><b>AI</b>19-33h&nbsp;<b>H</b>4-7mo&nbsp;30-55× | ge eighteen-release canonical 2D/UI surface in five days, spyder pmd3-bridge deletion for direct go-ios, crosshair v0.1.0 release. |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-05-03.md">04-27</a>&nbsp;ℂ253&nbsp;☲<span style="color:#1a7f37">+87</span><span style="color:#cf222e">-39</span><br><b>AI</b>22-36h&nbsp;<b>H</b>5-8mo&nbsp;25-50× | spyder eleven releases (transport split), csp QUIC on ngtcp2, ge Android lifecycle + iOS orientation, sawmill AST-aware merge. |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-04-26.md">04-20</a>&nbsp;ℂ355&nbsp;☲<span style="color:#1a7f37">+91</span><span style="color:#cf222e">-19</span><br><b>AI</b>20-32h&nbsp;<b>H</b>5-8mo&nbsp;30-50× | mnemo eleven releases (Windows + ARM64 + mTLS federation + four tools), spyder pmd3-bridge migration complete. |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-04-19.md">04-13</a>&nbsp;ℂ391&nbsp;☲<span style="color:#1a7f37">+98</span><span style="color:#cf222e">-16</span><br><b>AI</b>18-28h&nbsp;<b>H</b>5.5-9mo&nbsp;35-55× | pageflip + spyder launched, mnemo v0.16-v0.21 (images/CLIP/compaction/connection identity/HTTP), pigeon TLA+ cutover + ngtcp2 QUIC C, ge v0.1.0 engine split, bullseye per-repo storage. |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-04-12.md">04-06</a>&nbsp;ℂ646&nbsp;☲<span style="color:#1a7f37">+206</span><span style="color:#cf222e">-83</span>\*<br><b>AI</b>21-32h&nbsp;<b>H</b>6-9mo&nbsp;30-55× | bullseye 10 releases (portfolio WSJF, cross-repo convergence), mnemo 12 releases (11 tools, session chains), pigeon pure C client, claudia tmux pool. \*+29k vendor omitted (csp +11k, ge +9k) |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-04-05.md">03-30</a>&nbsp;ℂ432&nbsp;☲<span style="color:#1a7f37">+1050</span><span style="color:#cf222e">-521</span>\*<br><b>AI</b>21-31h&nbsp;<b>H</b>5-7mo&nbsp;25-45× | sawmill Rust→Go + open-source (11 frontiers), pigeon session state machines (4 langs + TLA+), sqldeep XML literals (10 releases). \*+56k vendor omitted (sqldeep +33k, ge +19k); den/sqldeep non-vendor bulk still in ☲ |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-03-29.md">03-23</a>&nbsp;ℂ574&nbsp;☲<span style="color:#1a7f37">+119</span><span style="color:#cf222e">-59</span>\*<br><b>AI</b>19-29h&nbsp;<b>H</b>5-8mo&nbsp;25-45× | csp M:N-only (663 tests, quiescence, TLA+), rustuml SVG parity (6 renderers), den C++ rewrite + 5 audits, sqlpipe predicate VM, tern 97.5% coverage. \*+122k vendor omitted (rustuml +76k, den +45k) |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-03-22.md">03-16</a>&nbsp;ℂ246&nbsp;☲<span style="color:#1a7f37">+718</span><span style="color:#cf222e">-9</span>\*<br><b>AI</b>22-32h&nbsp;<b>H</b>6-9mo&nbsp;30-50× | rustuml 12,500 golden tests, tern 5-platform relay, cworkers C rewrite, jevon TLA+. \*+307k vendor omitted (jevons +306k); goldens/codegen bulk still in ☲ |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-03-15.md">03-09</a>&nbsp;ℂ228&nbsp;☲<span style="color:#1a7f37">+30</span><span style="color:#cf222e">-4</span>\*<br><b>AI</b>23-33h&nbsp;<b>H</b>5.5-9mo&nbsp;28-45× | GPU parity optimizer (JFA + Chamfer), Lua iOS runtime, cworkers v0.1-v0.9, sqldeep RECURSE ON, linq v2. \*+7k vendor omitted (ge +7k) |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-03-08.md">03-02</a>&nbsp;ℂ305&nbsp;☲<span style="color:#1a7f37">+54</span><span style="color:#cf222e">-18</span>\*<br><b>AI</b>21-32h&nbsp;<b>H</b>5-9mo&nbsp;25-45× | csp channel fix + buffered channels, jevon iOS app, frozen zero-alloc. \*+43k vendor omitted (sqlpipe +28k, sqldeep +14k) |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-03-01.md">02-23</a>&nbsp;ℂ364&nbsp;☲<span style="color:#1a7f37">+79</span><span style="color:#cf222e">-15</span>\*<br><b>AI</b>24-42h&nbsp;<b>H</b>6-10mo&nbsp;25-50× | csp Windows port + TLA+, frozen H128 500x speedup, sqldeep transpiler, dais + doit, Unity 6 audit. \*+296k vendor omitted (sqldeep +281k, sqlift +10k) |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-02-22.md">02-16</a>&nbsp;ℂ313&nbsp;☲<span style="color:#1a7f37">+108</span><span style="color:#cf222e">-25</span>\*<br><b>AI</b>25-46h&nbsp;<b>H</b>10-17mo&nbsp;30-60× | csp 133 commits (100+ combinators, topology surgery, TLA+, C++23), mk to Homebrew, sqlift + sqlpipe. \*+310k vendor omitted (sqlpipe +281k, sqlift +24k) |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-02-15.md">02-09</a>&nbsp;ℂ129&nbsp;☲<span style="color:#1a7f37">+50</span><span style="color:#cf222e">-14</span>\*<br><b>AI</b>17-35h&nbsp;<b>H</b>6-11mo&nbsp;30-90× | csp born (M:N + timers + sanitizers), gg CLI overhaul, carousel + audio. \*+266k vendor omitted (ge +266k) |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-02-08.md">02-02</a>&nbsp;ℂ77&nbsp;☲<span style="color:#1a7f37">+14</span><span style="color:#cf222e">-9</span>\*<br><b>AI</b>8-15h&nbsp;<b>H</b>3-5mo&nbsp;25-50× | Wire rendering architecture, engine extraction, bgfx-to-Dawn, progressive mip streaming + ASTC. \*+402k vendor omitted (ge +367k, +34k elsewhere) |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-02-01.md">01-26</a>&nbsp;ℂ61&nbsp;☲<span style="color:#1a7f37">+8</span><span style="color:#cf222e">-3</span>\*<br><b>AI</b>8-15h&nbsp;<b>H</b>2-4mo&nbsp;25-50× | 60-commit explosion (GPU atlas, RAII, Delaunay, damped rotation). \*+309k vendor omitted (+308k in one repo) |
| <a href="/marcelocantos/progress-reports/blob/master/reports/weekly-report-2026-01-25.md">01-19</a>&nbsp;ℂ15&nbsp;☲<span style="color:#1a7f37">+2</span><span style="color:#cf222e">-1</span><br><b>AI</b>6-11h&nbsp;<b>H</b>1-2mo&nbsp;10-25× | globe prototype born, Android 16KB compliance, iOS resolution fix. |
| **Totals**&nbsp;ℂ**~15,800**\*&nbsp;**☲<span style="color:#1a7f37">+7400</span><span style="color:#cf222e">-1661</span>**<br><b>AI</b>**839-1411h**&nbsp;<b>H</b>**17.1-28.3y** | \*landed commits only; ☲ excludes `**/vendor/**` and `**/node_modules/**` across the whole series (~+2985k vendor omitted), plus the fleet `data/line-excludes.yaml` globs from 07-20 onward (earlier weeks not restamped for those; `skills/synced/**` from 09-21; `pubspec.lock` and Unity `Assets/Tracks/**` from 09-28; xbnf `fromwbnf/testdata/arrai/stdlib/**` from 10-05; `marcelocantos/think` vault excluded from 10-12, with `knowledge/youtube/**` globbed; canticode/certs `profiles/**` and `certs/**` encrypted signing blobs from 10-19; `.jevons-worktrees-*` clones excluded from 10-19; jevons `mobile/android/app/src/main/cpp/` vendored sqlite3/json/lz4/sqlpipe/deepparser from 10-26; rustuml `docs/parity-reviews/**`, `tools/font-chain-reference/**` and `third_party/**`, gouml `pu/**` and lifted third-party trees, tooling evidence, portsets and generated stubs, and think `analysis/**` from 11-02; t3code `Vendor/**`, go-decimal-proposal benchmark result dumps, orthograph `licenses/**`, bullseye `THIRDPARTY.txt` and vellum `THIRD_PARTY_LICENSES.txt` from 11-09; den `tests/corpus/**` from 11-16; pigeon `dist/**`, orthograph `internal/*/testdata/**` and the translated application's generated `.g.cs`, `borland-units.json` and `vendor_slices/**` from 11-23; gouml `docs/triage/**` and `rt/internal/fontgen/captures/**`, and yourworld2 `docs/cubemap-*.json` from 11-30). Remaining activity-signal inflation: Unity garage/UI/scenes, goldens/fixtures, prebuilts outside vendor/, codegen, committed sprites. |


## Guide

See [docs/guide.md](docs/guide.md) for detailed instructions on generating these reports. Project-level directives are in [CLAUDE.md](CLAUDE.md).
