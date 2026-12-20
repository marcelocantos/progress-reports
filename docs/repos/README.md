# Per-Repo Pages

One summarised page per repository. Commercial detail for HMS, minicades, and non-`ge` Squz work lives in [progress-reports-private](https://github.com/marcelocantos/progress-reports-private); public pages keep names and links only. Each page distils that project's arc across
the whole series — organised by phases and themes, not week-by-week — with
highlights linking back to the weekly reports. Pages and this index are created
and maintained by the weekly report runs (see
[guide section 7](../guide.md#7-per-repo-pages)); a self-healing backfill sweep
on every run fills in anything missing.

A repository earns a page once it has two or more dedicated weekly-report
sections. Renamed projects are folded into one page: tern → [pigeon](pigeon.md),
mk → [cv](cv.md), dais → jevon → [jevons](jevons.md), targets →
[bullseye](bullseye.md), multimaze → multimaze2 (private), sq →
[ge](ge.md), marcelocantos/orthograph → [canticode/orthograph](orthograph.md).

## Games & Engines

- [squz/ge](ge.md) — cross-platform C++ game engine extracted from yourworld2; runs every squz title, now on four platforms
- **Commercial Squz titles** (detail private): [yourworld2](https://github.com/marcelocantos/progress-reports-private/blob/master/docs/repos/yourworld2.md), [yourworld](https://github.com/marcelocantos/progress-reports-private/blob/master/docs/repos/yourworld.md), [multimaze2](https://github.com/marcelocantos/progress-reports-private/blob/master/docs/repos/multimaze2.md), [esfera2](https://github.com/marcelocantos/progress-reports-private/blob/master/docs/repos/esfera2.md) — see [progress-reports-private](https://github.com/marcelocantos/progress-reports-private)


## Libraries & Infrastructure

- [marcelocantos/csp](csp.md) — C++ CSP concurrency library: M:N scheduler, channels, HTTP and QUIC stacks, TLA+ models
- [marcelocantos/pigeon](pigeon.md) — end-to-end encrypted relay with AEAD channels, QUIC transport, and five-language codegen; Android over JNI (11-01)
- [marcelocantos/gouml](gouml.md) — mechanical Java-to-Go transpiler for PlantUML with a Java-semantics runtime and a parity gate
- [marcelocantos/jago](jago.md) — Spring Boot to Go transpiler that converts Spring abstractions onto a Go runtime and checks converted code against the JVM
- [marcelocantos/sqlpipe](sqlpipe.md) — bidirectional SQLite replication with a TLA+-verified protocol and a predicate bytecode VM
- [marcelocantos/sqldeep](sqldeep.md) — SQL transpiler with FROM-first syntax and four-language bindings
- [marcelocantos/sqlift](sqlift.md) — schema migration in C and Go with cross-language verification
- [marcelocantos/rustuml](rustuml.md) — Rust PlantUML renderer pursuing pixel and XML parity with the Java original
- [arr-ai/frozen](frozen.md) — persistent immutable collections; frozen/v2 seedless hashing on a new module path
- [arr-ai/hash](hash.md) — hashing primitives behind frozen; seedless hash128 so nested values can cache
- [arr-ai/arrai](arrai.md) — relational programming language; interned tuples, arena rows, 42× evaluator overhaul
- [arr-ai/wbnf](wbnf.md) — grammar language behind the arr.ai ecosystem
- [marcelocantos/xbnf](xbnf.md) — scannerless GLL+DFA parser generator that succeeds wbnf; unordered alternation, seven-language oracles
- [marcelocantos/cworkers](cworkers.md) — worker broker rewritten from Go to C, 15 MB to 35 KB
- [marcelocantos/mcpbridge](mcpbridge.md) — Go library for bimodal MCP servers: daemon plus stdio proxy over a socket
- [marcelocantos/go-decimal-proposal](go-decimal-proposal.md) — IEEE 754 decimal64/128 proposal for the Go standard library
- [marcelocantos/threedee](threedee.md) — parametric 3D models; OpenSCAD→build123d port closed under a mesh oracle

## Agent & Fleet Tooling

- [marcelocantos/t3code](t3code.md) — T3 Code fork with an external plugin protocol and a repeatable upstream merge
- [marcelocantos/mnemo](mnemo.md) — indexes every agent transcript; search, compaction, federation, and a vault wing
- [marcelocantos/spyder](spyder.md) — mobile device orchestration and the game fleet's sole control plane
- [marcelocantos/jevons](jevons.md) — fleet cockpit: durable agent threads, cost governance, and a browser chat surface; usable state landed (10-25), gated push (11-01)
- [marcelocantos/jevons-mobile](jevons-mobile.md) — chrome-free Flutter cockpit shell, merged into jevons under `mobile/` (10-18)
- [marcelocantos/claudia](claudia.md) — Go library and host daemon for coding agents; every seat on one sidecar core, switchable in place
- [marcelocantos/loadmon](loadmon.md) — menu-bar load monitor with a root helper and a local API for agents
- [marcelocantos/blurter](blurter.md) — spool-first notification daemon; applications spool to disk, the daemon owns credential and policy
- [marcelocantos/sentinel](sentinel.md) — never-ending host-health loop via broker-admitted restricted tasks
- [marcelocantos/serviceboard](serviceboard.md) — loopback Supervisor/Homebrew service dashboard
- [marcelocantos/finance](finance.md) — personal dual-stream mid-cycle ledger with persistent transfer IDs; PocketSmith and IG Markets ingestion (11-01)
- [marcelocantos/bullseye](bullseye.md) — Rust MCP convergence-target ledger; the canonical record of followable work
- [marcelocantos/sawmill](sawmill.md) — structural code transformation over 18 languages, with a semantic git index
- [marcelocantos/cv](cv.md) — build tool with a content-hash graph and a discovered-dependencies model
- [marcelocantos/den](den.md) — universal development-environment manager; Homebrew-free install and self-update from v0.15 (11-01)
- [marcelocantos/doit](doit.md) — three-level capability broker with an audit log and a threat model
- [marcelocantos/crosshair](crosshair.md) — Rust convergence-executor daemon with a stateless tick loop
- [marcelocantos/mcpsafe](mcpsafe.md) — credential-injecting MCP proxy with Starlark request transforms
- [marcelocantos/ytt](ytt.md) — YouTube transcript ingest pipeline with self-healing scheduled runs
- [marcelocantos/vellum](vellum.md) — document conversion MCP server with atomic clipboard delivery, on macOS and Windows
- [marcelocantos/slacker](slacker.md) — multi-workspace Slack MCP; browser OAuth to the keychain, no secret ever a tool argument
- [canticode/orthograph](orthograph.md) — Pencil-first shared sketch surface; Mac daemon, MCP scene graph, iPad app; now a Canticode product
- [marcelocantos/pageflip](pageflip.md) — meeting capture behind a compile-time egress gate
- [marcelocantos/sysinfo-mcp](sysinfo-mcp.md) — C MCP server exposing macOS system metrics
- [marcelocantos/mpe2pdf](mpe2pdf.md) — Markdown to PDF conversion, later an MCP server

## Client Work

Detail for HMS and Minicades titles lives in the private sibling ([progress-reports-private](https://github.com/marcelocantos/progress-reports-private)):

- [Health-Management-Systems/hms](https://github.com/marcelocantos/progress-reports-private/blob/master/docs/repos/hms.md)
- [minicadesmobile/stock-car-racing](https://github.com/marcelocantos/progress-reports-private/blob/master/docs/repos/stock-car-racing.md)
- [minicadesmobile/kart-stars](https://github.com/marcelocantos/progress-reports-private/blob/master/docs/repos/kart-stars.md)
- [minicadesmobile/dragster-mayhem](https://github.com/marcelocantos/progress-reports-private/blob/master/docs/repos/dragster-mayhem.md)
- [minicadesmobile/mopar-drag-n-brag](https://github.com/marcelocantos/progress-reports-private/blob/master/docs/repos/mopar-drag-n-brag.md)
- [minicadesmobile/Minicadeskit](https://github.com/marcelocantos/progress-reports-private/blob/master/docs/repos/minicadeskit.md)


## Meta

- [marcelocantos/progress-reports](progress-reports.md) — this series, and the evolution of its measurement honesty
- [marcelocantos/skills](skills.md) — the published mirror of the shared agent skill tree
- [marcelocantos/homebrew-tap](homebrew-tap.md) — the fleet's Homebrew delivery endpoint

## Minor appearances

Repositories with a single dedicated section so far. They earn a page on their
second.

- marcelocantos/memento — rolling in-memory macOS screen history as 64×64 LZ4 tiles with no GOP
- canticode/canticode.github.io — company site: about, Orthograph, contact, privacy
- marcelocantos/marcelocantos.com — personal Hugo site; blog and an open-source products page
- marcelocantos/writ — declared-intent execution: manifests compiled into a seatbelt profile, egress proxy, and drift audit
- marcelocantos/marcelocantos.github.io — interactive maths and 3D demos on a shared Three.js shell
- marcelocantos/asc — App Store Connect client for sales, apps, and reviews without a browser
- marcelocantos/issuepipe — GitHub issue webhooks ingested into per-repo tables for local consumption
- marcelocantos/gg — Git CLI overhaul with a structured binary and shell boundary
- marcelocantos/real — language design exploration
- marcelocantos/pairdroid — seamless Android wireless ADB via a relay
- marcelocantos/protocol-app — Android health and habit tracker, prepared for open-sourcing
- marcelocantos/solarmon — solar inverter monitor
- marcelocantos/go-ios — fork carrying the tunnel self-heal used by spyder
- linqgo/linq — LINQ for Go, migrated to `iter.Seq` in v2
- marcelocantos/tapper — Homebrew tap publisher with per-tap keychain tokens and codesigned ACLs
- marcelocantos/downstream — incremental Markdown parser emitting Enter/Exit/Text/Attr events
- marcelocantos/housekeeping — disk-audit snapshots (486 GB reclaimed); authored findings only, dumps excluded from ☲
- squz/nostalgia — detail in [private](https://github.com/marcelocantos/progress-reports-private)
- squz/bricabrac — detail in [private](https://github.com/marcelocantos/progress-reports-private)
- unwisegames/tiltbuggy — the reference title behind ge's differential physics oracle
- golang/go — decimal128 ABI and DWARF support contributions
- anz-bank/decimal — arbitrary-precision decimal library bug fix
- marcelocantos/jv0 — spike for agent coordination with only start, send, stop and list on claudia's broker
- marcelocantos/headroom — allow, defer or deny check before an agent session starts
- marcelocantos/killset — frozen exam scoring a test suite by planted defect classes it kills
- marcelocantos/fidelity — certificates for migrations, driving legacy and port with the same tapes
- marcelocantos/witness — signed receipts for the tree a signer measured, checked at push
- marcelocantos/quorum — hash-chained attestations from an oracle the worker did not choose
- marcelocantos/relic — read-only SQLite over ledgers, receipts and git history
- marcelocantos/falsify — typed claims with runnable checks from a video-knowledge corpus
- marcelocantos/gist — fixed-size lossy agent memory with one lossless quote organ
- marcelocantos/teddy — stops a repeating agent until it writes a structured note
- marcelocantos/openwindow — trace checker that treats a spec accepting every mutant as vacuous
- marcelocantos/nightkernel — Lean 4 proof or counterexample drafting judged by the kernel
- marcelocantos/inkline — compiles an Orthograph scene into a structural invariant for Go code
- marcelocantos/membrane — one relational program placed across client, edge and server
- marcelocantos/benchbook — ledger of local-inference runs with host snapshots
- marcelocantos/holdstill — stop-motion bench accepting frames only when locked regions match
- marcelocantos/chipwindow — feeds-and-speeds calculator that stays inside a published window
- marcelocantos/turnaround — discrete-event launch-site toy with seeded golden logs
- marcelocantos/reactionpath — workholding puzzle gated by a planar statics solver
- marcelocantos/gadgets — ESP32-S3 sshbox shell and GhostKey USB passthrough firmware
- marcelocantos/keyalive — ESP32-S3 GhostKey firmware that presents the attached keyboard's identity and keeps a Mac awake
- marcelocantos/pressgang — dry-run daemon that checks spare agent capacity and keeps filler hygiene
- canticode/garmin-bridge — keychain-backed Garmin Personal API fetch served to Health on the tailnet
- marcelocantos/t3-plugins — collection of T3 Code plugins with an agent-focused authoring guide
- marcelocantos/logitech-plugins — Logitech Creative Console plugins for the Loadmon dashboard and a live T3 usage key
- canticode/dropship — preview admin console extracted from Stock Cars, with protocol v1 signed commands, tenants and entitlements
- marcelocantos/sprig — copy-on-write workspace cloning that rejects a clonefile result that is not a shared clone
