# Weekly Progress Report — 2026-11-30…12-06

## Executive Summary

**Fifty-seven repositories** landed **633 commits** across streamed-game players on real devices, a SQLite-backed job runner, device and host monitoring, an owner-attention ledger, a font-metric parity campaign, a sweep of defect hunts and test-honesty audits over some thirty libraries, and commercial products. **[squz/ge](https://github.com/squz/ge)** and **[marcelocantos/spyder](https://github.com/marcelocantos/spyder)** now stream a game's sokol command stream, its Opus audio and the glass's gyroscope, haptics, clipboard, text input and purchases between a server and a player on a phone, with **[marcelocantos/pigeon](https://github.com/marcelocantos/pigeon)** carrying the link over QUIC, a LAN upgrade and a TCP fallback. **[marcelocantos/cv](https://github.com/marcelocantos/cv)** shipped five releases (v0.13.0–v0.17.0) that turn pool slots into SQLite leases and add human gates, **[marcelocantos/loadmon](https://github.com/marcelocantos/loadmon)** nine (v0.3.0–v0.11.0), and **[marcelocantos/bullseye](https://github.com/marcelocantos/bullseye)** four (v0.62.0–v0.65.0) that wake product owners on actionable ledger events. **[marcelocantos/gouml](https://github.com/marcelocantos/gouml)** closed font-advance and Java-exception parity gaps against pinned references, **[canticode/orthograph](https://github.com/canticode/orthograph)** passed its Pixel Fold performance gate, and commercial work on translation, store releases and an iOS beta continued in the private companion.

**633 commits** | **+178,004 net lines** | **~170-268 person-days traditional equivalent** | **~26-67x multiplier**

### Major Achievements & Innovations

- **A job runner that leases its slots** ([marcelocantos/cv](https://github.com/marcelocantos/cv) v0.13.0–v0.17.0). Pool slots are leases in a SQLite ledger admitted by priority, with live machine-capacity gating through loadmon (`[needs: mem=8G cpu=4 disk=10G]`), rule-level preemption (`[preempt: kill | pause | never]`), a restart-safe `cv -daemon`, ledger-backed liveness and UUID-verified process kills (🎯T6). A read-only MCP interface answers which jobs need attention (🎯T7), a live job page shows a step checklist (🎯T11), and a `[gate:]` rule annotation holds a job until its `[until:]` check passes or the owner answers Proceed or Stop (🎯T12).
- **Nine monitor releases** ([marcelocantos/loadmon](https://github.com/marcelocantos/loadmon) v0.3.0–v0.11.0). Opt-in system-wide monitoring through a root probe, a Culprits view that names what is straining the machine and the workloads behind it, Docker engine discovery and container CPU attribution inside the runtime budget, per-device CoreSimulator load, history capture with replay after a daemon interruption, and a native Windows collector run as a service. Signed archives publish through Tapper.
- **Owner attention in the ledger** ([marcelocantos/bullseye](https://github.com/marcelocantos/bullseye) v0.62.0–v0.65.0). Actionable ledger events wake the nominated product owner, GitHub issues stay synchronised as targets with local triage, PO dispositions are recorded without waking anyone, reports are bounded below the T3 webhook payload limit, and `bullseye:` references render as cards in T3's composer (🎯T212).
- **Usage and keypad plugins** ([marcelocantos/t3-plugins](https://github.com/marcelocantos/t3-plugins) v0.1.0–v0.2.0, [marcelocantos/logitech-plugins](https://github.com/marcelocantos/logitech-plugins) v0.1.0–v0.2.0, [marcelocantos/t3code](https://github.com/marcelocantos/t3code) v0.8.0–v0.11.0). A usage daemon serves plan-usage snapshots from memory with burn charts, a served pace line and Antigravity limits read from `agy -p /usage`; the Creative Console keypad shows Loadmon workload cards and a full-key T3 usage widget; the fork's plugins complete `@` and `#` queries in the composer and add bounded agent instructions.
- **Other releases** ([marcelocantos/mnemo](https://github.com/marcelocantos/mnemo) v0.119.0, [marcelocantos/vellum](https://github.com/marcelocantos/vellum) v0.50.0). Mnemo's release gate found two Windows faults, fixed along with two tests that assumed POSIX, and v0.120.0 is prepared with a lower steady-state daemon CPU; vellum widens T3 document cards.

### Significant Progress

- **Streamed games on real devices** ([squz/ge](https://github.com/squz/ge), [marcelocantos/spyder](https://github.com/marcelocantos/spyder), [marcelocantos/pigeon](https://github.com/marcelocantos/pigeon)). All four games build and run as stream servers (🎯T204.1), a capture oracle with fault injection checks the command stream (🎯T204.7), and the Android player replays sokol on Vulkan or GLES3 (🎯T256.3) beside a macOS Metal replay (🎯T256.1). Game audio travels as Opus (SP2O, 🎯T218), the glass's sensors and device effects act on the player (🎯T219), and protocol v12 records them in one history entry. A spyder daemon is now a pigeon backend that a player binds once and plays any server from (🎯T93).
- **A Java-faithful runtime** ([marcelocantos/gouml](https://github.com/marcelocantos/gouml)). Text widths and glyph shaping are measured from the reference host's captures: U+2400 (🎯T1.2.4), Helvetica-Light, Hack, Courier New and Lucida, HarfBuzz mark advances and dotted circles (🎯T1.2.5), and a gate scores every diagram against regenerated references (🎯T3.2).
- **One GPU renderer for the canvas** ([canticode/orthograph](https://github.com/canticode/orthograph)). The design makes the client one ge app on every platform, with the pen as a ge capability and a latency spike that says go (🎯T118, 🎯T119).
- **A translated application and an iOS beta** (commercial). Detail in the [private companion](https://github.com/marcelocantos/progress-reports-private/blob/master/reports/weekly-report-2026-12-06.md).

### Tough Challenges Overcome

- **A relay that Fly can never wake for UDP** ([marcelocantos/pigeon](https://github.com/marcelocantos/pigeon), 🎯T93, 🎯T94). QUIC traffic cannot keep a Fly machine awake and some networks block UDP. The relay now never auto-stops, binds its UDP listeners to `fly-global-services`, and serves QUIC framed over TCP, while the C client upgrades a session onto the LAN path (`pigeon_connect`) and a silent LAN address cannot hold the connect.
- **Streamed audio that stays in sync** ([squz/ge](https://github.com/squz/ge), [marcelocantos/spyder](https://github.com/marcelocantos/spyder), 🎯T218). The player schedules audio on one playout lag off the render loop, applies a 15 ms jitter floor, counts underruns and trims the rate with an integral term, measured against an A/V pulse probe that flashes and tones together.
- **Whose fault is a slow second?** ([squz/ge](https://github.com/squz/ge), [marcelocantos/spyder](https://github.com/marcelocantos/spyder), 🎯T220). The glass labels each streamed second network-, render- or server-bound: a stalling server is server-bound, a backlog no server pause explains is network-bound, small low-rate deficits are not loss, and link loss outranks a slow server.
- **A macOS runner that wedged** ([marcelocantos/cv](https://github.com/marcelocantos/cv), 🎯T8). A stalled lock holder stopped in the test's own process group froze the CI runner. It is now stopped in its own group, release CI runs the tests in a session of their own, and a hang dumps its stacks.
- **Counting container CPU honestly** ([marcelocantos/loadmon](https://github.com/marcelocantos/loadmon)). Container CPU is attributed within the runtime's budget and preserved across a missed poll, and graph smoothing conserves elapsed-time area by weighting bins by sample overlap.
- **Font widths that match the reference host** ([marcelocantos/gouml](https://github.com/marcelocantos/gouml), 🎯T1.2.4). A character the face maps takes the face's own advance, U+2400's SansSerif width is read from a capture, and a corpus-width ratchet skips a partial reference tree instead of failing it.

### Contributors

- Marcelo Cantos (AI co-authors — Claude, Grok, Cursor, Codex — on trailers throughout).

---

## Streamed Games & Device Tooling

### [squz/ge](https://github.com/squz/ge), [marcelocantos/spyder](https://github.com/marcelocantos/spyder) and [marcelocantos/pigeon](https://github.com/marcelocantos/pigeon) — Games on the Glass (63 + 66 + 31 commits)

**The biggest effort of the week.** A game runs as a server on a Mac and a player on a phone or tablet draws what the server records.

- **Command stream**: the server records the full sokol dispatch with multi-backend shaders, player-cap textures and viewer-native sizing (🎯T128.2.2, 🎯T204.3); large assets chunk as `Op::BlobChunk`; SP2S blobs compress and land in a durable player cache with a resync after a miss (🎯T204.9); per-session servers wait for the player's `DeviceInfo` and versioned `PlayerCapabilities` (SP2K) before the game starts (🎯T128.9.1). A parity oracle with fault injection checks the stream (🎯T204.7) and all four games run as stream servers (🎯T204.1, 🎯T204.2).
- **Players**: macOS replays on Metal and the Android player on Vulkan or GLES3 (🎯T256.1, 🎯T256.3), with buffer updates coalesced per sokol frame; Android decodes H.264 on the hardware decoder (🎯T255) and the native players use the sokol rung, H.264 staying the web rung. The player declares platform stream features in one place and grants itself Android 17 local-network access before launch (🎯T269).
- **Audio and sensors**: the server streams game audio as Opus (SP2O, libopus v1.5.2, 🎯T218); the player's gyroscope and attitude stream to the server as SP2Q, haptics and clipboard act locally (SP2U, 🎯T219.1, 🎯T219.2, 🎯T219.5), text input raises the player's keyboard (SP2J, 🎯T219.3) and a streamed game's purchases confirm on the glass (SP2P, 🎯T219.4). Protocol v12 holds them in one history entry.
- **Performance attribution**: the server reports its own production rate and a throttling relay checks network-bound cases (🎯T220).
- **Pigeon link**: spyder's daemon is a pigeon backend, a player binds once and picks a server from the catalogue, spyder forwards the relay to USB devices with `adb reverse` or a usbmux relay, and four games ran over the public relay and the LAN path on Jevons and a Pixel Tablet (🎯T93.2–T93.4). Pigeon's relay serves QUIC framed over TCP, the C client upgrades to the LAN (🎯T94), and a physical-iPhone device oracle queues in the lab (🎯T76).
- **Hygiene**: spyder discovers the engine's audio mute controls so launched apps start silent, flags Android devices that go one-way dark on Wi-Fi (🎯T260) and keeps hermetic tests off the real `adb`; pigeon pins every CI action to a commit and adds CodeQL (🎯T75).

### [marcelocantos/cv](https://github.com/marcelocantos/cv) — Leases, Gates and Five Releases (29 commits, v0.13.0–v0.17.0)

- **Ledger**: pool slots are SQLite leases admitted by priority with the ledger linking SQLite through cgo, jobs are launched exactly once even if the launcher dies after claiming one, and a draining daemon sends each T3 notice once (🎯T6).
- **Gates and observation**: one gate primitive covers approval and action; the Touch ID key and `-gate-enroll` gave way to plain Proceed and Stop buttons with a stated rule for agents (🎯T12). `cv -observe` files missed notices and stranded work, a dry run leaves no state, and `cv_support` shows any agent how to report a problem (🎯T9, 🎯T10).
- **Integration**: variables can name several outputs and a recipe-free `[once]` alias keeps its dependents cached (🎯T15, 🎯T16). Long jobs in other repos now run as detached cv jobs, not Pueue tasks.

### [marcelocantos/loadmon](https://github.com/marcelocantos/loadmon), [marcelocantos/logitech-plugins](https://github.com/marcelocantos/logitech-plugins), [marcelocantos/t3-plugins](https://github.com/marcelocantos/t3-plugins), [marcelocantos/pressgang](https://github.com/marcelocantos/pressgang) and [marcelocantos/t3code](https://github.com/marcelocantos/t3code) — Meters and Keypads (71 + 27 + 9 + 21 + 4 commits)

- **loadmon**: v0.3.0 to v0.11.0 add Culprits, Docker, Windows and CoreSimulator attribution, hourly history behind capture replay, a persisted disk census, a combined system-trends chart and a pinned graph sample so the culprit list stays put.
- **logitech-plugins**: a shared repository for the Loadmon Creative Console plugin (v0.1.0) and a live T3 Usage key with pace lines and optically balanced provider logos (v0.2.0).
- **t3-plugins**: the usage daemon and sidebar panel (v0.1.0), burn charts with hover lines in the pace colour, and a served pace line that is the single source of pace (v0.2.0).
- **pressgang**: catch-up reads the meter's served gap and computes no pace of its own, wakes only for a backlog that gains a member, judges Cursor on its own band, and reads machine jobs from cv.
- **t3code**: one fork build named T3 Code+ with a safe installer, plugin `@` and `#` completion, bounded agent instructions, and agents that keep their own thread identity (v0.8.0–v0.11.0).

### [marcelocantos/bullseye](https://github.com/marcelocantos/bullseye), [marcelocantos/mnemo](https://github.com/marcelocantos/mnemo) and [marcelocantos/vellum](https://github.com/marcelocantos/vellum) — Attention and Memory (25 + 13 + 3 commits)

- **bullseye**: v0.62.0–v0.65.0 wake nominated owners for actionable events, link GitHub ledger sources, bound attention reports below the webhook limit, honour listener failure and late owner-route cancellation, and sort target ids as numeric segments. The deployed CV owner-attention pilot is recorded as accepted.
- **mnemo**: v0.119.0 and v0.120.0 prep; single-flight image OCR with a cooldown breaker replaces a permanent abort latch, steady-state CPU falls across `source_state`, segmentation, poll and rescan, `mnemo_hours` discloses an incomplete first T3 scan and `mnemo_rework_history` serves on the federated endpoint (🎯T279, 🎯T280).
- **vellum**: v0.50.0 widens T3 document cards.

---

## Language Parity & Drawing

### [marcelocantos/gouml](https://github.com/marcelocantos/gouml) — Reference-Host Fidelity (58 commits)

- **Typography**: widths and shapes come from the clerk's captures of the reference host rather than guesses: U+2400, Helvetica-Light, Hack from the host's font files, Courier New and Times New Roman missing glyphs, a captured centred-glyph table, HarfBuzz zeroing a captured mark's advance, 16.16 advances and a dotted circle for a broken Devanagari cluster (🎯T1.2.4, 🎯T1.2.5, 🎯T1.2.7).
- **Java semantics**: `Float.parseFloat` rounds the decimal once to float, `java.io.File` keeps the abstract pathname, a field read before a call keeps the value Java reads, null checks carry JDK 21's helpful message and a virtual call on null is a `NullPointerException` (🎯T1.6.16, 🎯T1.6.17, 🎯T1.6.20).
- **Gate**: parity scores every diagram against regenerated references with Java failures judged on a meaningful error, and the achieved targets include the delivery (🎯T3.1, 🎯T3.2). Gantt charts with a language line, weekday and month names from the pinned JDK, and OpenIcon transpile.

### [canticode/orthograph](https://github.com/canticode/orthograph) — Fold Gate and Push (17 commits)

- **Performance**: the Fold's gate passes with 3D p90 at 28–30 ms (🎯T111), closed meshes skip back faces and 3D pictures get GPU priority, and orbit pictures are submitted during input and cached for in-place updates (🎯T114).
- **Product**: remote push notifications through APNs and FCM (🎯T86), per-document addressing, contextual search, an in-app document browser and push approval (🎯T83, 🎯T17, 🎯T10.3).
- **Design**: one GPU renderer for the canvas on ge, and a client built on ge's buttons, hit targets and render-on-demand (🎯T118, 🎯T119).

### [marcelocantos/go-decimal-proposal](https://github.com/marcelocantos/go-decimal-proposal) — Pinned Remeasurement (5 commits)

The proposal's pin moves to c2429c435c and then d6ca40c174, with IEEE 754-2019 rounding-direction names, `Round05Up` and a direction at every `Quantize`, a corrected C23 hex-input claim (`strtod64` may round twice), `IsSignaling` and the signed-NaN divergence recorded.

---

## Libraries & Hardening

### Audit Sweep — Twenty-Six Libraries (82 commits)

The same three moves ran across the fleet: a defect hunt by reading, a test-honesty and doc-drift audit that files targets, and a fix pass whose tests fail first. This week's repos are [marcelocantos/chipwindow](https://github.com/marcelocantos/chipwindow), [marcelocantos/fidelity](https://github.com/marcelocantos/fidelity), [marcelocantos/holdstill](https://github.com/marcelocantos/holdstill), [marcelocantos/inkline](https://github.com/marcelocantos/inkline), [marcelocantos/benchbook](https://github.com/marcelocantos/benchbook), [marcelocantos/reactionpath](https://github.com/marcelocantos/reactionpath), [marcelocantos/openwindow](https://github.com/marcelocantos/openwindow), [marcelocantos/falsify](https://github.com/marcelocantos/falsify), [marcelocantos/membrane](https://github.com/marcelocantos/membrane), [marcelocantos/teddy](https://github.com/marcelocantos/teddy), [marcelocantos/headroom](https://github.com/marcelocantos/headroom), [marcelocantos/relic](https://github.com/marcelocantos/relic), [marcelocantos/gist](https://github.com/marcelocantos/gist), [marcelocantos/memento](https://github.com/marcelocantos/memento), [marcelocantos/killset](https://github.com/marcelocantos/killset), [marcelocantos/turnaround](https://github.com/marcelocantos/turnaround), [marcelocantos/nightkernel](https://github.com/marcelocantos/nightkernel), [marcelocantos/witness](https://github.com/marcelocantos/witness), [marcelocantos/tapper](https://github.com/marcelocantos/tapper), [marcelocantos/t3-open-with](https://github.com/marcelocantos/t3-open-with), [marcelocantos/mcpbridge](https://github.com/marcelocantos/mcpbridge), [marcelocantos/serviceboard](https://github.com/marcelocantos/serviceboard), [marcelocantos/housekeeping](https://github.com/marcelocantos/housekeeping), [marcelocantos/sysinfo-mcp](https://github.com/marcelocantos/sysinfo-mcp), [arr-ai/arrai](https://github.com/arr-ai/arrai) and [arr-ai/frozen](https://github.com/arr-ai/frozen).

- **fidelity**: frontier targets T11, T12, T15 and T20–T22 and the four hunt defects T24–T27 are fixed, and `make test` now fails when an oracle gate fails.
- **mcpbridge**: HTTP reads are bounded by one deadline and no descriptor or child leaks on wrapper death.
- **openwindow**: frontier targets T6–T10 are fixed and oracle expectations that omit their verdict fields are rejected.
- **killset**: the exam is scored from binaries built from the tree under test.
- **housekeeping**: `bench.py` and the repo inventory cannot report a false speed or a false safe (🎯T2, 🎯T6).
- **frozen**: the T30–T45 test-honesty checks are made able to fail.
- **State-machines lens**: [marcelocantos/blurter](https://github.com/marcelocantos/blurter), [marcelocantos/quorum](https://github.com/marcelocantos/quorum), [marcelocantos/sentinel](https://github.com/marcelocantos/sentinel), [marcelocantos/sqlpipe](https://github.com/marcelocantos/sqlpipe), [marcelocantos/mnemo](https://github.com/marcelocantos/mnemo), [marcelocantos/pressgang](https://github.com/marcelocantos/pressgang), [marcelocantos/loadmon](https://github.com/marcelocantos/loadmon), [marcelocantos/threedee](https://github.com/marcelocantos/threedee) and [marcelocantos/spyder](https://github.com/marcelocantos/spyder) record a lens pass and pin today's transitions in characterisation tests (blurter 🎯T46, quorum 🎯T7, sentinel 🎯T55, sqlpipe 🎯T100, mnemo 🎯T281).

---

## Hardware & Personal Tools

### [marcelocantos/gadgets](https://github.com/marcelocantos/gadgets) — Desk Meter (10 commits)

- **deskmeter**: a usage overview runs on an emulated ESP32-S3, stale readings are striped and unreadable windows hatched, tapping a bar opens a full-screen burn chart, and staleness and elapsed time are judged on the device (🎯T27).
- **Daemon**: the usage daemon serves its snapshot from memory and tracks its cost per snapshot request (🎯T28).

### [marcelocantos/threedee](https://github.com/marcelocantos/threedee), [marcelocantos/keyalive](https://github.com/marcelocantos/keyalive) and [canticode/canticode.github.io](https://github.com/canticode/canticode.github.io) — Small Things (4 + 1 + 5 commits)

- **threedee**: a dress-dummy foot replacement (v6, printed and fitted) and audit targets T74.1–T74.8 and T75–T79 fixed.
- **keyalive**: the tests, ledger and docs audit files targets T7–T22.
- **canticode.github.io**: the call-and-response logo replaces the plain C, the small c opens like the big C, the favicon matches its weight, and a variant puts a centre line behind the letters.

---

## Commercial

**[squz/yourworld2](https://github.com/squz/yourworld2)** — 31 commits, <span style="color:#1a7f37">+15,110</span>/<span style="color:#cf222e">−1,250</span> after the golden, verdict, layout-report and cubemap-study excludes. **[Health-Management-Systems/hms](https://github.com/Health-Management-Systems/hms)** — 37 commits. **[minicadesmobile/stock-car-racing](https://github.com/minicadesmobile/stock-car-racing)** — 5 commits. **[squz/multimaze2](https://github.com/squz/multimaze2)**, **[squz/esfera2](https://github.com/squz/esfera2)** and **[squz/squz.com](https://github.com/squz/squz.com)** — 5 commits between them. Full narrative: [private week 2026-12-06](https://github.com/marcelocantos/progress-reports-private/blob/master/reports/weekly-report-2026-12-06.md).

---

## In-Flight / Work-in-Progress (unmerged — not counted in shipped totals)

- **[marcelocantos/den](https://github.com/marcelocantos/den)**: 44 commits on branches. **[marcelocantos/gouml](https://github.com/marcelocantos/gouml)**: 42. **[marcelocantos/fidelity](https://github.com/marcelocantos/fidelity)**: 40. **[marcelocantos/openwindow](https://github.com/marcelocantos/openwindow)**: 37. **[marcelocantos/inkline](https://github.com/marcelocantos/inkline)**: 35. **[squz/ge](https://github.com/squz/ge)**: 32. **[marcelocantos/pageflip](https://github.com/marcelocantos/pageflip)**: 29. **[marcelocantos/membrane](https://github.com/marcelocantos/membrane)** and **[marcelocantos/mcpbridge](https://github.com/marcelocantos/mcpbridge)**: 28 each. Across all repositories, 923 commits sit on unmerged branches.

---
## Metrics

*All metrics below reflect Marcelo Cantos's contributions only.*

### Aggregate

| Metric | Value |
|--------|-------|
| Repositories touched (landed) | **57** |
| Total landed commits | **633** |
| Total lines added (landed, filtered) | <span style="color:#1a7f37">+193,789</span>‡ |
| Total lines removed (landed, filtered) | <span style="color:#cf222e">−15,785</span>‡ |
| Net new lines (landed, filtered) | <span style="color:#1a7f37">+178,004</span>‡ |
| File changes | 3,407 (summed per commit; a path touched twice counts twice) |
| Bulk paths excluded from ☲ | <span style="color:#1a7f37">+202,646</span>/<span style="color:#cf222e">−31,743</span> on counted repos, dominated by spyder's vendored player libraries, gouml's triage and font captures, the translated application's evidence and generated stubs, and cubemap study dumps |
| Releases published | **28** (cv v0.13.0–v0.17.0; loadmon v0.3.0–v0.11.0; bullseye v0.62.0–v0.65.0; t3code v0.8.0–v0.11.0; t3-plugins v0.1.0–v0.2.0; logitech-plugins v0.1.0–v0.2.0; mnemo v0.119.0; vellum v0.50.0) |
| Languages | Go, Rust, C, C++, Objective-C++, Swift, Kotlin, TypeScript, Python, Shell, Delphi/Pascal, C#, Markdown, YAML |
| Contributors | 1 (Marcelo Cantos) |

‡*☲ excludes `**/vendor/**`, `**/node_modules/**`, and the fleet `data/line-excludes.yaml` globs. **New this run:** gouml `docs/triage/**` (verdict TSVs) and `rt/internal/fontgen/captures/**` (captured font-advance dumps), and yourworld2 `docs/cubemap-*.json` (cubemap study and validation dumps).*

### Per-Repository Breakdown

| Repo | Commits | Files changed | Lines added | Lines removed | Net |
|------|---------|---------------|-------------|---------------|-----|
| [marcelocantos/loadmon](https://github.com/marcelocantos/loadmon) | 71 | 293 | <span style="color:#1a7f37">+8,510</span> | <span style="color:#cf222e">−919</span> | <span style="color:#1a7f37">+7,591</span> |
| [marcelocantos/spyder](https://github.com/marcelocantos/spyder) | 66 | 347 | <span style="color:#1a7f37">+25,441</span> | <span style="color:#cf222e">−409</span> | <span style="color:#1a7f37">+25,032</span> |
| [squz/ge](https://github.com/squz/ge) | 63 | 228 | <span style="color:#1a7f37">+17,910</span> | <span style="color:#cf222e">−513</span> | <span style="color:#1a7f37">+17,397</span> |
| [marcelocantos/gouml](https://github.com/marcelocantos/gouml) | 58 | 171 | <span style="color:#1a7f37">+6,555</span> | <span style="color:#cf222e">−1,769</span> | <span style="color:#1a7f37">+4,786</span> |
| [Health-Management-Systems/hms](https://github.com/Health-Management-Systems/hms) | 37 | 209 | <span style="color:#1a7f37">+3,194</span> | <span style="color:#cf222e">−1,426</span> | <span style="color:#1a7f37">+1,768</span> |
| [marcelocantos/pigeon](https://github.com/marcelocantos/pigeon) | 31 | 90 | <span style="color:#1a7f37">+3,607</span> | <span style="color:#cf222e">−1,947</span> | <span style="color:#1a7f37">+1,660</span> |
| [squz/yourworld2](https://github.com/squz/yourworld2) | 31 | 271 | <span style="color:#1a7f37">+15,110</span> | <span style="color:#cf222e">−1,250</span> | <span style="color:#1a7f37">+13,860</span> |
| [marcelocantos/cv](https://github.com/marcelocantos/cv) | 29 | 197 | <span style="color:#1a7f37">+15,153</span> | <span style="color:#cf222e">−1,290</span> | <span style="color:#1a7f37">+13,863</span> |
| [marcelocantos/logitech-plugins](https://github.com/marcelocantos/logitech-plugins) | 27 | 62 | <span style="color:#1a7f37">+1,389</span> | <span style="color:#cf222e">−255</span> | <span style="color:#1a7f37">+1,134</span> |
| [marcelocantos/bullseye](https://github.com/marcelocantos/bullseye) | 25 | 134 | <span style="color:#1a7f37">+7,482</span> | <span style="color:#cf222e">−575</span> | <span style="color:#1a7f37">+6,907</span> |
| [marcelocantos/pressgang](https://github.com/marcelocantos/pressgang) | 21 | 64 | <span style="color:#1a7f37">+2,727</span> | <span style="color:#cf222e">−351</span> | <span style="color:#1a7f37">+2,376</span> |
| [canticode/orthograph](https://github.com/canticode/orthograph) | 17 | 98 | <span style="color:#1a7f37">+7,458</span> | <span style="color:#cf222e">−246</span> | <span style="color:#1a7f37">+7,212</span> |
| [marcelocantos/mnemo](https://github.com/marcelocantos/mnemo) | 13 | 86 | <span style="color:#1a7f37">+4,088</span> | <span style="color:#cf222e">−627</span> | <span style="color:#1a7f37">+3,461</span> |
| [marcelocantos/gadgets](https://github.com/marcelocantos/gadgets) | 10 | 65 | <span style="color:#1a7f37">+3,609</span> | <span style="color:#cf222e">−290</span> | <span style="color:#1a7f37">+3,319</span> |
| [marcelocantos/t3-plugins](https://github.com/marcelocantos/t3-plugins) | 9 | 84 | <span style="color:#1a7f37">+6,653</span> | <span style="color:#cf222e">−625</span> | <span style="color:#1a7f37">+6,028</span> |
| [marcelocantos/fidelity](https://github.com/marcelocantos/fidelity) | 6 | 209 | <span style="color:#1a7f37">+4,954</span> | <span style="color:#cf222e">−380</span> | <span style="color:#1a7f37">+4,574</span> |
| [canticode/canticode.github.io](https://github.com/canticode/canticode.github.io) | 5 | 10 | <span style="color:#1a7f37">+35</span> | <span style="color:#cf222e">−14</span> | <span style="color:#1a7f37">+21</span> |
| [marcelocantos/go-decimal-proposal](https://github.com/marcelocantos/go-decimal-proposal) | 5 | 35 | <span style="color:#1a7f37">+1,608</span> | <span style="color:#cf222e">−565</span> | <span style="color:#1a7f37">+1,043</span> |
| [marcelocantos/openwindow](https://github.com/marcelocantos/openwindow) | 5 | 46 | <span style="color:#1a7f37">+3,561</span> | <span style="color:#cf222e">−98</span> | <span style="color:#1a7f37">+3,463</span> |
| [marcelocantos/reactionpath](https://github.com/marcelocantos/reactionpath) | 5 | 27 | <span style="color:#1a7f37">+3,255</span> | <span style="color:#cf222e">−91</span> | <span style="color:#1a7f37">+3,164</span> |
| [marcelocantos/teddy](https://github.com/marcelocantos/teddy) | 5 | 49 | <span style="color:#1a7f37">+4,220</span> | <span style="color:#cf222e">−169</span> | <span style="color:#1a7f37">+4,051</span> |
| [minicadesmobile/stock-car-racing](https://github.com/minicadesmobile/stock-car-racing) | 5 | 27 | <span style="color:#1a7f37">+1,561</span> | <span style="color:#cf222e">−43</span> | <span style="color:#1a7f37">+1,518</span> |
| [marcelocantos/headroom](https://github.com/marcelocantos/headroom) | 4 | 28 | <span style="color:#1a7f37">+1,961</span> | <span style="color:#cf222e">−52</span> | <span style="color:#1a7f37">+1,909</span> |
| [marcelocantos/inkline](https://github.com/marcelocantos/inkline) | 4 | 33 | <span style="color:#1a7f37">+2,997</span> | <span style="color:#cf222e">−111</span> | <span style="color:#1a7f37">+2,886</span> |
| [marcelocantos/membrane](https://github.com/marcelocantos/membrane) | 4 | 46 | <span style="color:#1a7f37">+2,619</span> | <span style="color:#cf222e">−103</span> | <span style="color:#1a7f37">+2,516</span> |
| [marcelocantos/relic](https://github.com/marcelocantos/relic) | 4 | 28 | <span style="color:#1a7f37">+1,611</span> | <span style="color:#cf222e">−78</span> | <span style="color:#1a7f37">+1,533</span> |
| [marcelocantos/t3code](https://github.com/marcelocantos/t3code) | 4 | 141 | <span style="color:#1a7f37">+2,842</span> | <span style="color:#cf222e">−254</span> | <span style="color:#1a7f37">+2,588</span> |
| [marcelocantos/threedee](https://github.com/marcelocantos/threedee) | 4 | 32 | <span style="color:#1a7f37">+2,695</span> | <span style="color:#cf222e">−59</span> | <span style="color:#1a7f37">+2,636</span> |
| [marcelocantos/benchbook](https://github.com/marcelocantos/benchbook) | 3 | 33 | <span style="color:#1a7f37">+2,059</span> | <span style="color:#cf222e">−100</span> | <span style="color:#1a7f37">+1,959</span> |
| [marcelocantos/chipwindow](https://github.com/marcelocantos/chipwindow) | 3 | 21 | <span style="color:#1a7f37">+1,835</span> | <span style="color:#cf222e">−89</span> | <span style="color:#1a7f37">+1,746</span> |
| [marcelocantos/falsify](https://github.com/marcelocantos/falsify) | 3 | 22 | <span style="color:#1a7f37">+1,592</span> | <span style="color:#cf222e">−58</span> | <span style="color:#1a7f37">+1,534</span> |
| [marcelocantos/gist](https://github.com/marcelocantos/gist) | 3 | 16 | <span style="color:#1a7f37">+1,711</span> | <span style="color:#cf222e">−87</span> | <span style="color:#1a7f37">+1,624</span> |
| [marcelocantos/holdstill](https://github.com/marcelocantos/holdstill) | 3 | 30 | <span style="color:#1a7f37">+1,238</span> | <span style="color:#cf222e">−57</span> | <span style="color:#1a7f37">+1,181</span> |
| [marcelocantos/killset](https://github.com/marcelocantos/killset) | 3 | 12 | <span style="color:#1a7f37">+2,672</span> | <span style="color:#cf222e">−47</span> | <span style="color:#1a7f37">+2,625</span> |
| [marcelocantos/mcpbridge](https://github.com/marcelocantos/mcpbridge) | 3 | 35 | <span style="color:#1a7f37">+3,409</span> | <span style="color:#cf222e">−237</span> | <span style="color:#1a7f37">+3,172</span> |
| [marcelocantos/memento](https://github.com/marcelocantos/memento) | 3 | 10 | <span style="color:#1a7f37">+931</span> | <span style="color:#cf222e">−70</span> | <span style="color:#1a7f37">+861</span> |
| [marcelocantos/nightkernel](https://github.com/marcelocantos/nightkernel) | 3 | 9 | <span style="color:#1a7f37">+1,078</span> | <span style="color:#cf222e">−18</span> | <span style="color:#1a7f37">+1,060</span> |
| [marcelocantos/quorum](https://github.com/marcelocantos/quorum) | 3 | 5 | <span style="color:#1a7f37">+1,924</span> | <span style="color:#cf222e">−3</span> | <span style="color:#1a7f37">+1,921</span> |
| [marcelocantos/turnaround](https://github.com/marcelocantos/turnaround) | 3 | 10 | <span style="color:#1a7f37">+840</span> | <span style="color:#cf222e">−72</span> | <span style="color:#1a7f37">+768</span> |
| [marcelocantos/vellum](https://github.com/marcelocantos/vellum) | 3 | 4 | <span style="color:#1a7f37">+10</span> | <span style="color:#cf222e">−7</span> | <span style="color:#1a7f37">+3</span> |
| [arr-ai/arrai](https://github.com/arr-ai/arrai) | 2 | 27 | <span style="color:#1a7f37">+1,663</span> | <span style="color:#cf222e">−159</span> | <span style="color:#1a7f37">+1,504</span> |
| [arr-ai/frozen](https://github.com/arr-ai/frozen) | 2 | 22 | <span style="color:#1a7f37">+1,241</span> | <span style="color:#cf222e">−127</span> | <span style="color:#1a7f37">+1,114</span> |
| [marcelocantos/blurter](https://github.com/marcelocantos/blurter) | 2 | 2 | <span style="color:#1a7f37">+761</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+761</span> |
| [marcelocantos/housekeeping](https://github.com/marcelocantos/housekeeping) | 2 | 6 | <span style="color:#1a7f37">+1,405</span> | <span style="color:#cf222e">−34</span> | <span style="color:#1a7f37">+1,371</span> |
| [marcelocantos/sentinel](https://github.com/marcelocantos/sentinel) | 2 | 2 | <span style="color:#1a7f37">+929</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+929</span> |
| [marcelocantos/serviceboard](https://github.com/marcelocantos/serviceboard) | 2 | 4 | <span style="color:#1a7f37">+573</span> | <span style="color:#cf222e">−15</span> | <span style="color:#1a7f37">+558</span> |
| [marcelocantos/sqlpipe](https://github.com/marcelocantos/sqlpipe) | 2 | 2 | <span style="color:#1a7f37">+1,932</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+1,932</span> |
| [marcelocantos/t3-open-with](https://github.com/marcelocantos/t3-open-with) | 2 | 3 | <span style="color:#1a7f37">+716</span> | <span style="color:#cf222e">−4</span> | <span style="color:#1a7f37">+712</span> |
| [marcelocantos/tapper](https://github.com/marcelocantos/tapper) | 2 | 5 | <span style="color:#1a7f37">+612</span> | <span style="color:#cf222e">−10</span> | <span style="color:#1a7f37">+602</span> |
| [marcelocantos/witness](https://github.com/marcelocantos/witness) | 2 | 5 | <span style="color:#1a7f37">+696</span> | <span style="color:#cf222e">−16</span> | <span style="color:#1a7f37">+680</span> |
| [squz/esfera2](https://github.com/squz/esfera2) | 2 | 1 | <span style="color:#1a7f37">+12</span> | <span style="color:#cf222e">−12</span> | <span style="color:#1a7f37">+0</span> |
| [squz/multimaze2](https://github.com/squz/multimaze2) | 2 | 1 | <span style="color:#1a7f37">+4</span> | <span style="color:#cf222e">−4</span> | <span style="color:#1a7f37">+0</span> |
| [marcelocantos/keyalive](https://github.com/marcelocantos/keyalive) | 1 | 4 | <span style="color:#1a7f37">+523</span> | <span style="color:#cf222e">−30</span> | <span style="color:#1a7f37">+493</span> |
| [marcelocantos/progress-reports](https://github.com/marcelocantos/progress-reports) | 1 | 3 | <span style="color:#1a7f37">+33</span> | <span style="color:#cf222e">−11</span> | <span style="color:#1a7f37">+22</span> |
| [marcelocantos/progress-reports-private](https://github.com/marcelocantos/progress-reports-private) | 1 | 0 | <span style="color:#1a7f37">+0</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+0</span> |
| [marcelocantos/sysinfo-mcp](https://github.com/marcelocantos/sysinfo-mcp) | 1 | 1 | <span style="color:#1a7f37">+560</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+560</span> |
| [squz/squz.com](https://github.com/squz/squz.com) | 1 | 2 | <span style="color:#1a7f37">+25</span> | <span style="color:#cf222e">−9</span> | <span style="color:#1a7f37">+16</span> |

### Testing

| Repo | New tests | Notes |
|------|-----------|-------|
| [marcelocantos/cv](https://github.com/marcelocantos/cv) | ~99 | Leases, gates, observation and MCP |
| [marcelocantos/loadmon](https://github.com/marcelocantos/loadmon) | ~66 | Attribution, history replay, Windows collector |
| [squz/ge](https://github.com/squz/ge) | ~64 | Command-stream parity oracle, effects, audio |
| [marcelocantos/chipwindow](https://github.com/marcelocantos/chipwindow) | ~49 | Intake defects with pinning tests |
| [marcelocantos/spyder](https://github.com/marcelocantos/spyder) | ~44 | Player replay, pigeon link, attribution |
| [marcelocantos/mnemo](https://github.com/marcelocantos/mnemo) | ~40 | Release gate, OCR breaker, federation parity |
| [marcelocantos/bullseye](https://github.com/marcelocantos/bullseye) | ~38 | Owner attention and GitHub issue sync |
| [marcelocantos/fidelity](https://github.com/marcelocantos/fidelity) | ~37 | Frontier and hunt defects |
| [marcelocantos/gouml](https://github.com/marcelocantos/gouml) | ~35 | Typography and Java-semantics parity |
| [marcelocantos/holdstill](https://github.com/marcelocantos/holdstill) | ~34 | Failing-first intake tests |
| [marcelocantos/inkline](https://github.com/marcelocantos/inkline) | ~33 | Frontier and hunt defects |
| [marcelocantos/benchbook](https://github.com/marcelocantos/benchbook) | ~33 | Audit targets |
| [marcelocantos/reactionpath](https://github.com/marcelocantos/reactionpath) | ~31 | Hunt defects in both ports |
| [squz/yourworld2](https://github.com/squz/yourworld2) | ~28 | Commercial; see private companion |
| [marcelocantos/openwindow](https://github.com/marcelocantos/openwindow) | ~28 | Frontier targets and oracle verdicts |
| [marcelocantos/falsify](https://github.com/marcelocantos/falsify) | ~27 | Hunt defects |
| [marcelocantos/membrane](https://github.com/marcelocantos/membrane) | ~26 | Canon quoting and cursors |
| [marcelocantos/t3code](https://github.com/marcelocantos/t3code) | ~25 | Plugin completion and instructions |
| [marcelocantos/teddy](https://github.com/marcelocantos/teddy) | ~21 | Frontier defects |
| [marcelocantos/threedee](https://github.com/marcelocantos/threedee) | ~20 | Audit targets |
| [marcelocantos/t3-plugins](https://github.com/marcelocantos/t3-plugins) | ~19 | Usage daemon and pace |
| [marcelocantos/headroom](https://github.com/marcelocantos/headroom) | ~19 | Audit and hunt defects |
| [canticode/orthograph](https://github.com/canticode/orthograph) | ~17 | Fold performance gate, push |
| 20 other repos | ~153 | Audit sweep, state-machine characterisation and plugins |
| **Total** | **~986** | |

### Daily Activity

![Daily active repositories](daily-activity-2026-12-06.svg)

---

## Ideas & Innovations

### Leases Instead of Locks for a Job Pool ([cv](https://github.com/marcelocantos/cv))

A pool of build slots shared by many agents invites stale locks: a launcher dies and the slot stays taken. Cv **makes every slot a lease row in a SQLite ledger, admitted by priority**, so liveness is a query rather than a convention. A job whose launcher dies after claiming it is still launched exactly once, a draining daemon stops admitting, and a process kill is verified by UUID before it fires.

### A Gate Is a Rule With a Check ([cv](https://github.com/marcelocantos/cv))

Human approval usually arrives as a CLI flag or a prompt that nothing can inspect. Cv expresses it as **a `[gate:]` annotation on a cvfile rule whose `[until:]` check says when the human work is done**, so approving and reporting done are the same answer and an action's completion is detected wherever it can be. The notification opens the gate's entry on the job page, and `/gates` lists what is open.

### Label Every Second With Its Culprit ([ge](https://github.com/squz/ge), [spyder](https://github.com/marcelocantos/spyder))

A streamed game that stutters has three suspects: the network, the player's renderer and the server. The glass **labels each second network-, render- or server-bound from the evidence it already holds**: a backlog that no server pause explains is network-bound, a stalling server is server-bound, and link loss outranks a slow server. Nobody has to guess which machine to profile.

### Frame UDP Inside TCP When the Network Says No ([pigeon](https://github.com/marcelocantos/pigeon))

Some networks drop UDP and a Fly machine never wakes for it, which makes QUIC an unreliable default. The relay **serves the same QUIC framed over a TCP stream**, so the session layer above is unchanged and a native client falls back to it when the datagram path is silent. A LAN upgrade then moves the session to the direct path once it proves reachable.

### Pin Today's Transitions Before Judging Them ([blurter](https://github.com/marcelocantos/blurter), [sentinel](https://github.com/marcelocantos/sentinel), [sqlpipe](https://github.com/marcelocantos/sqlpipe))

A state-machines lens pass finds transitions that nobody wrote down. Rather than argue which are right, each repo **pins the transitions it makes today in characterisation tests** and files the doubtful ones as targets, so a later fix changes a named test and not an unknown behaviour.

### Measure the Reference Host, Do Not Model It ([gouml](https://github.com/marcelocantos/gouml))

Matching Java's text layout by reasoning about fonts fails on the odd characters. Gouml **asks the reference host to capture the advance, glyph or raster it actually produced** and reads widths from that capture, with a ratchet that skips a partial reference tree rather than failing it.

---

## Effort Estimate: Traditional vs. AI-Assisted

The week mixed a streamed-game stack that crosses a server, a relay and four player platforms with a SQLite-leased job runner, nine monitor releases, an owner-attention ledger, a font-parity campaign and a defect-hunt sweep over some thirty libraries, alongside commercial work. The difficulty sat in real-time audio and command-stream correctness, network paths that fail in different ways, and keeping many small tools honest at once.

### Per-Project Estimates

| Project | Person-days | Why it's hard |
|---------|-------------|---------------|
| Commercial work (HMS, yourworld2, Stock Cars, others) | 38-60 | Detail in the private companion. |
| ge and spyder (streamed games) | 30-46 | A sokol command-stream recorder and replayer on Metal, Vulkan and GLES3, Opus audio with playout scheduling, device effects across a wire protocol, and a relay that must work over QUIC, TCP and the LAN. |
| orthograph | 10-16 | A 3D performance gate on a foldable phone, APNs and FCM push, and a renderer design that moves the client onto ge. |
| cv, loadmon, bullseye, mnemo, pressgang, plugins, t3code | 42-66 | SQLite lease ledgers and preemption, container and VM CPU attribution, a Windows collector, owner-attention routing, signed releases and a plugin API. |
| pigeon (relay transport and LAN) | 8-12 | QUIC over TCP framing, Fly UDP binding, LAN upgrade from a C client and a physical-iPhone oracle. |
| gouml, go-decimal-proposal | 14-22 | Font advances and HarfBuzz shaping measured from a reference host, Java rounding and null semantics, and IEEE 754-2019 rounding rules. |
| Audit sweep (some thirty libraries) | 20-32 | Reading code for defects, writing failing-first tests and making oracles able to fail. |
| gadgets, threedee, keyalive, canticode.github.io | 8-14 | An ESP32-S3 display, a printed and fitted part and a logo. |

### The Diversity Tax

Game-engine command recording and replay on Metal, Vulkan and GLES3, Opus audio and jitter scheduling, QUIC, relay hosting on Fly, SQLite lease semantics, process groups and macOS CI runners, container and VM accounting, a Windows service, ledger and webhook design, HarfBuzz and font metrics, Java runtime semantics, IEEE 754 decimal arithmetic, foldable-phone GPU profiling, push notification services, ESP32 firmware, and the commercial products' own specialisms. No single specialist holds that range.

### Actual Human Effort This Week

| Project | Human hours | The human work |
|---------|-------------|----------------|
| Commercial work | 7-11 | Detail in the private companion. |
| ge, spyder | 5-8 | Device checks on a phone and tablet, and deciding what the glass does locally. |
| orthograph | 3-5 | Fold and tablet checks and the renderer decision. |
| cv, loadmon, bullseye, mnemo, pressgang and others | 6-10 | Gate design, release sign-off and owner-attention rules. |
| pigeon | 2-3 | Choosing the TCP fallback and the LAN upgrade. |
| gouml | 2-3 | Deciding which reference captures to request. |
| Audit sweep | 4-7 | Choosing which findings to fix first. |
| gadgets, threedee, keyalive, canticode.github.io | 3-5 | Display checks, a fitting and logo judgement. |

### What If It Were One Person?

The specialist band sums to roughly 117-185 person-days. A generalist would also need ramp-up on sokol replay, Opus and jitter buffers, SQLite lease protocols, container accounting and HarfBuzz shaping. Landed activity ran on all seven days.

### Bottom Line

| | Estimate |
|---|---|
| Single talented generalist (traditional) | **~170-268 person-days (~7.7-12.2 months)** |
| Specialist team (traditional) | **~117-185 person-days (~5.3-8.4 person-months)** |
| Actual human effort this week | **~32-52 hours (~4-6.5 person-days)** |
| **Multiplier vs. generalist** | **~26-67x** |
| **Multiplier vs. specialist team** | **~18-46x** |

The multiplier is highest on the audit sweep and the monitoring releases, where a failing test, a ledger or a release gate absorbs most of the cost. It is lowest on the streamed-game players and the commercial products, where devices and a human eye set the pace. The human contribution concentrated on deciding what counts as evidence: a gate must have a check, a model of a slow second must name its culprit, and a reference must be measured rather than guessed.
