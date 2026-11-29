# Weekly Progress Report — 2026-11-23…11-29

## Executive Summary

**Thirty-three repositories** landed **421 commits** across a secure-by-construction wire protocol, a pencil-and-3D drawing surface for agents, a document viewer, device and fleet tooling, defect-hunted libraries and commercial products. **[marcelocantos/pigeon](https://github.com/marcelocantos/pigeon)** moved to protocol v2, a Noise `IKpsk2` handshake in C and Go with Swift, Kotlin and WebAssembly clients on the same core, backed by ProVerif and TLA+ models whose mutants must fail. **[canticode/orthograph](https://github.com/canticode/orthograph)** gained native 3D views on the web, iPad, Android and the Mac, with decals, surface text, posed parametric models and an undo that predicts from a replica of the daemon's truth. **[marcelocantos/vellum](https://github.com/marcelocantos/vellum)** shipped seven releases (v0.43.0–v0.49.0), **[marcelocantos/spyder](https://github.com/marcelocantos/spyder)** four (v0.112.0–v0.115.0), and **[marcelocantos/claudia](https://github.com/marcelocantos/claudia)** v0.89.0, **[marcelocantos/loadmon](https://github.com/marcelocantos/loadmon)** v0.2.0 and **[marcelocantos/tapper](https://github.com/marcelocantos/tapper)** v0.3.0 each one. Eleven repositories now sign with Canticode's Developer ID, and their daemons run from a fixed signed copy, and a week of audits closed findings in eight libraries.

**421 commits** | **<span style="color:#1a7f37">+160,445</span> net lines** | **~148-232 person-days traditional equivalent** | **~26-66x multiplier**

### Major Achievements & Innovations

- **Protocol v2, secure by construction** ([marcelocantos/pigeon](https://github.com/marcelocantos/pigeon)). Pairing runs a Noise `Noise_IKpsk2_25519_ChaChaPoly_SHA256` handshake with a one-time pre-shared key carried by the QR code, reconnect runs the same handshake, and a session can only be built from a handshake: the raw-key C, Swift, Kotlin and JNI entry points are gone (🎯T73.2–T73.6). Swift and Kotlin run on the C core with no Swift crypto left, and the web SDK runs that core as WebAssembly (🎯T73.7–T73.9). The relay demands proof of the instance key to register or listen (🎯T73.10), and a TLS-verifying relay is the default on every SDK (🎯T72.2).
- **Native 3D in a sketch surface** ([canticode/orthograph](https://github.com/canticode/orthograph)). 3D spaces hold parametric models posed through joints, formulas, repeats and shared meshes, and agents explore a draft model before finalising it over MCP (🎯T12.2, 🎯T12.4). Each host draws its own 3D views: WebGL2 on the web, Metal on the iPad and the Mac Catalyst build, a per-view surface on Android where orbits on the Pixel Fold reach the screen in 8–10 ms (🎯T108), and decals and surface text paint on bodies in every renderer (🎯T109).
- **Seven viewer releases** ([marcelocantos/vellum](https://github.com/marcelocantos/vellum) v0.43.0–v0.49.0). A redesigned viewer with one top bar, a reading column, section tracking and dark diagrams; every standalone SVG grows to reading size and inline SVG is drawn again; `viewer.folders` lists folders that are always served; cloud-only files open under the service; and a T3 Code plugin shows Markdown links and SVGs in a card behind a policy gateway. Scoop manifests followed each release.
- **Device and daemon releases** ([marcelocantos/spyder](https://github.com/marcelocantos/spyder) v0.112.0–v0.115.0, [marcelocantos/loadmon](https://github.com/marcelocantos/loadmon) v0.2.0, [marcelocantos/claudia](https://github.com/marcelocantos/claudia) v0.89.0, [marcelocantos/tapper](https://github.com/marcelocantos/tapper) v0.3.0). Spyder keeps the iOS tunnel up across a graceful restart so resident runners survive (🎯T236) and stops the simulator's `callservicesd` so headless boots stop crackling the host's audio (🎯T241). Loadmon fixes sampling-window accounting and memory averaging (🎯T22–T26).
- **Signed daemons run from a pinned copy.** claudia, bullseye, mcpbridge, mnemo, spyder, loadmon, vellum, xbnf, ytt, tapper and t3-plugins sign with Canticode's Developer ID under fixed identifiers, and the long-running daemons run from a fixed, signed `daemon-pin` copy so that a rebuild keeps macOS privacy grants. Loadmon checks the package's signatures after the app is copied in (🎯T28).
- **Audits that close.** Eight libraries took a hunt pass and landed reviewed fixes as numbered targets: vendep keeps committed bytes and late edits (🎯T15–T25), sqlpipe fails stale diff rounds visibly (🎯T52–T66), xbnf bounds lookahead memory (🎯T124–T133), ytt keeps ingest identities and ledgers correct (🎯T59–T63), mnemo lands ingest and session fixes (🎯T210–T234), sysinfo-mcp fixes readings and RPC envelopes (🎯T9–T23), csp fixes channel transfers and shutdown (🎯T70–T75) and frozen stops allocating on map-entry hashing (🎯T11).

### Significant Progress

- **A translated application that runs vendor source** ([Health-Management-Systems/hms](https://github.com/Health-Management-Systems/hms)). Detail in the [private companion](https://github.com/marcelocantos/progress-reports-private/blob/master/reports/weekly-report-2026-11-29.md).

### Tough Challenges Overcome

- **Closing a connection that the relay must see** ([marcelocantos/pigeon](https://github.com/marcelocantos/pigeon), 🎯T73.13). A side that answered a close dropped the QUIC connection before the relay had drained it, which two dial stalls turned into the loaded-test flakes. The closing side now lingers for the peer's end, the answering side waits for the relay, and `Session.Done` and `Session.Err` say how a session ended.
- **A relay that cannot be made to hold everything** ([marcelocantos/pigeon](https://github.com/marcelocantos/pigeon), 🎯T72.5). The 28 November audit found that unauthenticated and authenticated peers could hold unbounded state. The relay now bounds each, the C transport credits on read, retains sent data and recycles stream slots, and libFuzzer harnesses cover the C core and the ngtcp2 receive path.
- **Formal models that could be vacuous** ([marcelocantos/pigeon](https://github.com/marcelocantos/pigeon), 🎯T73.11, 🎯T72.7). Some TLC man-in-the-middle invariants held trivially. They were dropped, every TLC run is now paired with a mutant that must fail, and a symbolic ProVerif model of the v2 handshake carries its own mutants.
- **Undo that feels instant over a replica** ([canticode/orthograph](https://github.com/canticode/orthograph), 🎯T79, 🎯T80). Undo, redo and strokes are predicted locally from a sqlpipe replica of the daemon's truth per pad session and reconciled by acknowledgement, with named undo steps and a report of where each predicted undo's time goes.
- **A viewer that kept losing macOS privacy grants** ([marcelocantos/vellum](https://github.com/marcelocantos/vellum), 🎯T86). Each rebuild changed the binary's identity and the grants went with it. The dev viewer and the release binary are now signed, and the release viewer runs from a fixed, signed copy.
- **Cloud-only files under launchd** ([marcelocantos/vellum](https://github.com/marcelocantos/vellum) v0.49.0). A service could not read dataless files that the same user could open. The dataless-materialisation policy is now set in-process before reads.

### Contributors

- Marcelo Cantos (AI co-authors — Claude, Grok, Cursor, Codex — on trailers throughout).

---

## Protocols & Drawing Surfaces

### [marcelocantos/pigeon](https://github.com/marcelocantos/pigeon) — Protocol v2 (63 commits)

**The biggest effort of the week.** A security audit on 28 November (🎯T72) became a protocol rewrite (🎯T73): the v1 pairing record, raw-key sessions and Swift crypto are replaced by one handshake implemented once in C.

- **Handshake**: protocol v2 is specified as a wire format and the C core implements `Noise_IKpsk2_25519_ChaChaPoly_SHA256` (🎯T73.1–T73.2). Pairing uses the one-time psk from the QR (🎯T73.5), `crypto.PairingRecord` is the stored record and `pigeon.PairingPipe` bridges the primary stream of a pairing connection. Reconnect runs the v2 session handshake in C and Go (🎯T73.4), and Go has no AEAD or channel of its own (🎯T73.6).
- **Sessions only from handshakes**: the C record layer builds `pigeon_session` only from a handshake and the raw-key C API is removed; JNI, Kotlin, Swift and cwire follow (🎯T73.3).
- **SDKs on one core**: Swift pairs and reconnects through the C core with a `PigeonCore`/`Pigeon` split (🎯T73.7), Kotlin does the same and cannot free under a call (🎯T73.8), and the web SDK runs the C core as WebAssembly (🎯T73.9).
- **Relay**: it requires proof of the instance key to register or listen and C, Swift and Kotlin clients answer the ownership challenge (🎯T73.10). It bounds what unauthenticated and authenticated peers can hold (🎯T72.5), `--cert-out` lets fixtures verify it, and Go, C, Swift and Kotlin verify its certificate and host by default (🎯T72.2).
- **Formal models**: a symbolic ProVerif model of the v2 handshake with mutants, TLC runs each paired with a mutant that must fail, and `tla2tools` pinned to an immutable release (🎯T73.11, 🎯T72.7).
- **Hardening**: libFuzzer harnesses for the C core and the ngtcp2 receive path run by `make fuzz` and CI, hardened C builds with `sodium_memzero` on every secret path, handshake deadlines armed in the core, and quic-go, webtransport-go, `x/net` and `x/text` bumped with a scan of the release binary (🎯T73.12, 🎯T72.6).
- **Journeys and documents**: `make journey` pairs, reconnects and closes every SDK through the relay binary and replays and tampers at the relay position (🎯T73.13); `SECURITY.md` and the protocol document say what v2 is and what is verified.

### [canticode/orthograph](https://github.com/canticode/orthograph) — 3D Spaces and Native Hosts (102 commits)

Continued work on the Pencil-first sketch surface that agents draw on over MCP.

- **3D spaces**: documents hold 3D spaces and their views and draw them in exports (🎯T12.4.1). Models pose from typed parameters through ball joints, translation controls, formulas, repeats and shared meshes (🎯T12.2.1–T12.2.6), and agents try a model as a draft, explore it and finalise it (🎯T12.2.2).
- **Native views**: the web host draws with WebGL2, the iPad with Metal, Android straight to a layer of its own, with the bundle switching to native views where a host declares `view3d` (🎯T12.4.1, 🎯T108). Orbits on the Pixel Fold reach the screen in 8–10 ms, and a lab switch draws the stage with the app's own renderer (🎯T111, 🎯T112).
- **Decals and surface text**: `orthograph_decal` puts images and text on bodies, the daemon's rasteriser paints them, and the `view3d` op carries decals with a fixed font set and one layout rule (🎯T109.1–T109.4).
- **Instant undo**: pad undo is local with an acknowledgement, based on sqlpipe prediction over a truth replica per pad session, and the iPad paints from its replica (🎯T79, 🎯T80).
- **Hosts and devices**: hosts declare the capabilities they offer (🎯T75, 🎯T76, 🎯T78), the Mac runs the app as a Mac Catalyst build that keeps its pairing (🎯T105), the store holds several documents (🎯T103), Android lays out the bundle's view tree and types on the canvas (🎯T53, 🎯T54), and the macOS daemon is signed with Canticode's Developer ID (🎯T85).
- **Drawing tools**: a selection panel follows the Pencil hand and a dragged object, corner handles resize a selection, ellipses split into arcs with swivelling handles (🎯T13.4), and a nearly square rectangle snaps exactly square (🎯T9.2.1). The app gets an icon (🎯T82), and a competitive-landscape report is added.

---

## Documents, Fleet & Device Tooling

### [marcelocantos/vellum](https://github.com/marcelocantos/vellum) — Seven Releases (37 commits, v0.43.0–v0.49.0)

- **Viewer**: the redesign (🎯T72, 🎯T33), SVG that grows to reading size when it stands alone and is drawn again when inline (🎯T79, 🎯T83, 🎯T84), a clearer folder refusal and `viewer.folders` (🎯T80, 🎯T81), and cloud-only files that open under the service (v0.49.0).
- **T3 Code plugin**: Markdown links open in the viewer inside T3, SVG images appear in a card behind a gateway that enforces the policy, and stamps travel in the query and the body (🎯T78).
- **Platform**: the macOS release is signed with Canticode's Developer ID (🎯T77), the confined Mermaid renderer starts on Windows (🎯T69), the gate runs the suite on the Windows VM too, and the release viewer runs from a signed `daemon-pin` copy.

### [marcelocantos/spyder](https://github.com/marcelocantos/spyder) and [marcelocantos/loadmon](https://github.com/marcelocantos/loadmon) — Device Health and Load Accounting (30 commits, 5 releases)

- **spyder** v0.112.0–v0.115.0: the iOS tunnel stays up across a graceful restart (🎯T236), the simulator's `callservicesd` is stopped for headless boots (🎯T241), and the DeviceKit `apps.state` patch the readiness probe needs is kept (🎯T240). The audit's findings are filed as targets (🎯T237–T239, 🎯T253, 🎯T254), and the daemon runs from a signed copy.
- **loadmon** v0.2.0: sampling-window accounting and system-memory averaging are fixed (🎯T22–T24, 🎯T26), the status-item tooltip is supplied on demand, every deployed and released program is signed (🎯T28), and the release package's signatures are checked.

### [marcelocantos/claudia](https://github.com/marcelocantos/claudia), [marcelocantos/mnemo](https://github.com/marcelocantos/mnemo), [marcelocantos/bullseye](https://github.com/marcelocantos/bullseye), [marcelocantos/pressgang](https://github.com/marcelocantos/pressgang) — Fleet Daemons (23 commits)

- **claudia** v0.89.0: darwin builds are signed with Canticode's Developer ID and the daemon runs from a `daemon-pin` signed copy.
- **mnemo**: ingest correctness fixes (🎯T210–T222), a busy store is backed up anyway and an unresponsive destination is reported (🎯T223, 🎯T224), reviewed hunt fixes (🎯T225–T234) and the daemon under its own LaunchAgent from a signed copy (🎯T236).
- **bullseye**: the 25 November hunt findings are fixed across ledger writes, locks and gates (🎯T136–T155), and the daemon is signed (🎯T158).
- **pressgang**: a dry-run daemon automates spare-capacity checks, with review fixes for filler hygiene, a latch released after an uncertain send, and scoped T3 orchestration auth.

### [marcelocantos/mcpbridge](https://github.com/marcelocantos/mcpbridge), [marcelocantos/tapper](https://github.com/marcelocantos/tapper), [marcelocantos/t3-plugins](https://github.com/marcelocantos/t3-plugins), [marcelocantos/t3code](https://github.com/marcelocantos/t3code) — Signing and Plugin Cards (7 commits)

- **Signing**: mcpbridge, tapper and t3-plugins sign macOS binaries with Canticode's Developer ID, mcpbridge runs from a signed copy, and tapper v0.3.0 fixes its caveats heredoc.
- **t3code**: plugin hover cards stay put when their list scrolls (#12).

---

## Libraries & Hardening

### [marcelocantos/xbnf](https://github.com/marcelocantos/xbnf), [marcelocantos/ytt](https://github.com/marcelocantos/ytt), [marcelocantos/sqlpipe](https://github.com/marcelocantos/sqlpipe), [marcelocantos/vendep](https://github.com/marcelocantos/vendep) — Reviewed Fixes (18 commits)

- **xbnf**: lookahead memory is bounded and quadratic compile work removed, reviewed hunt fixes land (🎯T124–T133), and the allocation acceptance is reconciled with the parser ledger audit.
- **ytt**: ingest identities and ledgers stay correct (🎯T59–T63), synopsis policy and duplicate guards are verified (🎯T20.6, 🎯T20.10, 🎯T30, 🎯T31, 🎯T38), and the queue and cursor fixes from the 22 November analysis land after two reviews.
- **sqlpipe**: stale diff rounds fail visibly and completed-round duplicates are ignored (🎯T52, 🎯T59), foreign-key actions are skipped on live apply (🎯T58, 🎯T60), and reviewed replication fixes land (🎯T61–T66).
- **vendep**: vendoring transaction fixes (🎯T15–T21) and preserved committed bytes and late edits (🎯T22–T25).

### [marcelocantos/sysinfo-mcp](https://github.com/marcelocantos/sysinfo-mcp), [marcelocantos/csp](https://github.com/marcelocantos/csp), [arr-ai/frozen](https://github.com/arr-ai/frozen), [marcelocantos/gouml](https://github.com/marcelocantos/gouml), [marcelocantos/den](https://github.com/marcelocantos/den) — Audit Fixes (11 commits)

- **sysinfo-mcp**: analysis fixes D1–D7, F5 and F6 (🎯T9–T17) and system readings and RPC envelopes (🎯T18–T23).
- **csp**: channel transfers, I/O and shutdown are fixed (🎯T70–T75), and the examples are self-contained with isolated header namespaces (🎯T67.1, 🎯T68, 🎯T69).
- **frozen**: analysis fixes and regression repairs from the 23 November review, and map-entry hashing and comparison no longer allocate (🎯T11).
- **gouml**: SVG parity becomes the first milestone with the full-replacement goal filed (🎯T1, 🎯T5, 🎯T7), and emitter correctness for null switches, computed updates and class initialisation is fixed (G37).
- **den**: ledger claims are reconciled with the 28 November code audit.

---

## Hardware & Personal Tools

### [marcelocantos/keyalive](https://github.com/marcelocantos/keyalive) — GhostKey (10 commits, new)

An ESP32-S3 firmware project that keeps a Mac awake through a USB passthrough. The sshbox shell moved to its own repository and this one became keyalive.

- **Identity**: the firmware presents the attached keyboard's own identity to the Mac, supports keyboard hot-swap and hub keyboards, and ends keep-awake when typing starts.
- **Keep-awake**: tap count and wait are randomised, X test mode is added, and the stacked housing is wired with the reset line connected. The first board run of identity cloning is recorded.

### [marcelocantos/threedee](https://github.com/marcelocantos/threedee) — Print Protocols (9 commits)

- **Printing**: the print tools enforce material protocols and fit coupons first (🎯T47), the plate is warmed before PLA prints, and reviewed CAD and Bambu fixes land (🎯T35–T45).
- **Projects**: the housing moved to keyalive, and crocodile-clip sources and agent operating docs are added.

### [canticode/garmin-bridge](https://github.com/canticode/garmin-bridge) — Garmin Fetch (4 commits, initial)

A keychain-backed Garmin Personal API fetch for the Health app. `serve --auth=bearer` is the default on the tailnet, installs go to `~/.local/bin` with LaunchAgent templates rendered, and `make install` replaces the binary by rename so that a running copy is not killed.

### [marcelocantos/finance](https://github.com/marcelocantos/finance) — Statement Parsing (5 commits)

- **Statements**: live ANZ and CBA statement PDFs parse, OCR-era columns fill so live load can insert, and card statement signs follow the ledger convention.
- **Fetch**: an attended Chrome fetch runs through the Playwright extension.

---

## Commercial

**[minicadesmobile/stock-car-racing](https://github.com/minicadesmobile/stock-car-racing)** — 23 commits. **[Health-Management-Systems/hms](https://github.com/Health-Management-Systems/hms)** — 71 commits, <span style="color:#1a7f37">+31,732</span>/<span style="color:#cf222e">−6,465</span> after the `hms2/tools` evidence, generated-file and slice excludes. Full narrative: [private week 2026-11-29](https://github.com/marcelocantos/progress-reports-private/blob/master/reports/weekly-report-2026-11-29.md).

---

## In-Flight / Work-in-Progress (unmerged — not counted in shipped totals)

- **[marcelocantos/mnemo](https://github.com/marcelocantos/mnemo)**: 148 commits on branches. **[marcelocantos/sqlpipe](https://github.com/marcelocantos/sqlpipe)**: 99. **[marcelocantos/jevons](https://github.com/marcelocantos/jevons)**: 82. **[marcelocantos/bullseye](https://github.com/marcelocantos/bullseye)**: 81. **[arr-ai/frozen](https://github.com/arr-ai/frozen)**: 57. **[marcelocantos/claudia](https://github.com/marcelocantos/claudia)**: 56. **[marcelocantos/t3code](https://github.com/marcelocantos/t3code)**: 53. **[marcelocantos/den](https://github.com/marcelocantos/den)**: 50. **[marcelocantos/xbnf](https://github.com/marcelocantos/xbnf)**: 49. **[marcelocantos/csp](https://github.com/marcelocantos/csp)**: 48. **[marcelocantos/vellum](https://github.com/marcelocantos/vellum)**: 47. Commercial in-flight work is in the private companion.

---
## Metrics

*All metrics below reflect Marcelo Cantos's contributions only.*

### Aggregate

| Metric | Value |
|--------|-------|
| Repositories touched (landed) | **33** |
| Total landed commits | **421** |
| Total lines added (landed, filtered) | <span style="color:#1a7f37">+218,049</span>‡ |
| Total lines removed (landed, filtered) | <span style="color:#cf222e">−57,604</span>‡ |
| Net new lines (landed, filtered) | <span style="color:#1a7f37">+160,445</span>‡ |
| File changes | 2,997 (summed per commit; a path touched twice counts twice) |
| Bulk paths excluded from ☲ | <span style="color:#1a7f37">+253,012</span>/<span style="color:#cf222e">−40,702</span> on counted repos, dominated by the translated application's evidence, generated stubs and vendor slices |
| Releases published | **14** (vellum v0.43.0–v0.49.0; spyder v0.112.0–v0.115.0; claudia v0.89.0; loadmon v0.2.0; tapper v0.3.0) |
| Languages | Go, C, Swift, Kotlin, TypeScript, Luau, Delphi/Pascal, C#, Python, Shell, TLA+, ProVerif, Markdown, YAML |
| Contributors | 1 (Marcelo Cantos) |

‡*☲ excludes `**/vendor/**`, `**/node_modules/**`, and the fleet `data/line-excludes.yaml` globs. **New this run:** pigeon `dist/**` (the amalgamated C distribution), orthograph `internal/*/testdata/**` (test vectors), and the translated application's generated `Hms.Vcl/*.g.cs`, `pas2cs/borland-units.json` and `pas2cs/vendor_slices/**`.*

### Per-Repository Breakdown

| Repo | Commits | Files changed | Lines added | Lines removed | Net |
|------|---------|---------------|-------------|---------------|-----|
| [canticode/orthograph](https://github.com/canticode/orthograph) | 102 | 593 | <span style="color:#1a7f37">+48,445</span> | <span style="color:#cf222e">−2,858</span> | <span style="color:#1a7f37">+45,587</span> |
| [Health-Management-Systems/hms](https://github.com/Health-Management-Systems/hms) | 71 | 513 | <span style="color:#1a7f37">+31,732</span> | <span style="color:#cf222e">−6,465</span> | <span style="color:#1a7f37">+25,267</span> |
| [marcelocantos/pigeon](https://github.com/marcelocantos/pigeon) | 63 | 721 | <span style="color:#1a7f37">+48,531</span> | <span style="color:#cf222e">−35,140</span> | <span style="color:#1a7f37">+13,391</span> |
| [marcelocantos/vellum](https://github.com/marcelocantos/vellum) | 37 | 189 | <span style="color:#1a7f37">+10,075</span> | <span style="color:#cf222e">−1,217</span> | <span style="color:#1a7f37">+8,858</span> |
| [minicadesmobile/stock-car-racing](https://github.com/minicadesmobile/stock-car-racing) | 23 | 25 | <span style="color:#1a7f37">+940</span> | <span style="color:#cf222e">−117</span> | <span style="color:#1a7f37">+823</span> |
| [marcelocantos/spyder](https://github.com/marcelocantos/spyder) | 20 | 47 | <span style="color:#1a7f37">+2,532</span> | <span style="color:#cf222e">−169</span> | <span style="color:#1a7f37">+2,363</span> |
| [marcelocantos/keyalive](https://github.com/marcelocantos/keyalive) | 10 | 83 | <span style="color:#1a7f37">+4,077</span> | <span style="color:#cf222e">−7,598</span> | <span style="color:#cf222e">−3,521</span> |
| [marcelocantos/loadmon](https://github.com/marcelocantos/loadmon) | 10 | 25 | <span style="color:#1a7f37">+1,006</span> | <span style="color:#cf222e">−123</span> | <span style="color:#1a7f37">+883</span> |
| [marcelocantos/threedee](https://github.com/marcelocantos/threedee) | 9 | 57 | <span style="color:#1a7f37">+6,412</span> | <span style="color:#cf222e">−341</span> | <span style="color:#1a7f37">+6,071</span> |
| [marcelocantos/pressgang](https://github.com/marcelocantos/pressgang) | 8 | 50 | <span style="color:#1a7f37">+5,277</span> | <span style="color:#cf222e">−552</span> | <span style="color:#1a7f37">+4,725</span> |
| [marcelocantos/mnemo](https://github.com/marcelocantos/mnemo) | 6 | 128 | <span style="color:#1a7f37">+9,840</span> | <span style="color:#cf222e">−895</span> | <span style="color:#1a7f37">+8,945</span> |
| [marcelocantos/xbnf](https://github.com/marcelocantos/xbnf) | 6 | 57 | <span style="color:#1a7f37">+4,275</span> | <span style="color:#cf222e">−242</span> | <span style="color:#1a7f37">+4,033</span> |
| [marcelocantos/bullseye](https://github.com/marcelocantos/bullseye) | 5 | 49 | <span style="color:#1a7f37">+6,544</span> | <span style="color:#cf222e">−303</span> | <span style="color:#1a7f37">+6,241</span> |
| [marcelocantos/finance](https://github.com/marcelocantos/finance) | 5 | 42 | <span style="color:#1a7f37">+4,804</span> | <span style="color:#cf222e">−77</span> | <span style="color:#1a7f37">+4,727</span> |
| [marcelocantos/ytt](https://github.com/marcelocantos/ytt) | 5 | 50 | <span style="color:#1a7f37">+4,629</span> | <span style="color:#cf222e">−369</span> | <span style="color:#1a7f37">+4,260</span> |
| [canticode/garmin-bridge](https://github.com/canticode/garmin-bridge) | 4 | 58 | <span style="color:#1a7f37">+3,809</span> | <span style="color:#cf222e">−142</span> | <span style="color:#1a7f37">+3,667</span> |
| [marcelocantos/claudia](https://github.com/marcelocantos/claudia) | 4 | 6 | <span style="color:#1a7f37">+93</span> | <span style="color:#cf222e">−6</span> | <span style="color:#1a7f37">+87</span> |
| [marcelocantos/skills](https://github.com/marcelocantos/skills) | 4 | 0 | <span style="color:#1a7f37">+0</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+0</span> |
| [marcelocantos/sqlpipe](https://github.com/marcelocantos/sqlpipe) | 4 | 47 | <span style="color:#1a7f37">+4,300</span> | <span style="color:#cf222e">−196</span> | <span style="color:#1a7f37">+4,104</span> |
| [marcelocantos/gouml](https://github.com/marcelocantos/gouml) | 3 | 15 | <span style="color:#1a7f37">+2,498</span> | <span style="color:#cf222e">−79</span> | <span style="color:#1a7f37">+2,419</span> |
| [marcelocantos/tapper](https://github.com/marcelocantos/tapper) | 3 | 5 | <span style="color:#1a7f37">+59</span> | <span style="color:#cf222e">−29</span> | <span style="color:#1a7f37">+30</span> |
| [marcelocantos/vendep](https://github.com/marcelocantos/vendep) | 3 | 35 | <span style="color:#1a7f37">+3,049</span> | <span style="color:#cf222e">−47</span> | <span style="color:#1a7f37">+3,002</span> |
| [arr-ai/frozen](https://github.com/arr-ai/frozen) | 2 | 41 | <span style="color:#1a7f37">+1,483</span> | <span style="color:#cf222e">−156</span> | <span style="color:#1a7f37">+1,327</span> |
| [marcelocantos/csp](https://github.com/marcelocantos/csp) | 2 | 70 | <span style="color:#1a7f37">+2,226</span> | <span style="color:#cf222e">−277</span> | <span style="color:#1a7f37">+1,949</span> |
| [marcelocantos/den](https://github.com/marcelocantos/den) | 2 | 3 | <span style="color:#1a7f37">+1,101</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+1,101</span> |
| [marcelocantos/mcpbridge](https://github.com/marcelocantos/mcpbridge) | 2 | 5 | <span style="color:#1a7f37">+66</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+66</span> |
| [marcelocantos/sysinfo-mcp](https://github.com/marcelocantos/sysinfo-mcp) | 2 | 21 | <span style="color:#1a7f37">+1,473</span> | <span style="color:#cf222e">−178</span> | <span style="color:#1a7f37">+1,295</span> |
| [marcelocantos/gadgets](https://github.com/marcelocantos/gadgets) | 1 | 43 | <span style="color:#1a7f37">+7,474</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+7,474</span> |
| [marcelocantos/mpe2pdf](https://github.com/marcelocantos/mpe2pdf) | 1 | 3 | <span style="color:#1a7f37">+1,141</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+1,141</span> |
| [marcelocantos/progress-reports-private](https://github.com/marcelocantos/progress-reports-private) | 1 | 0 | <span style="color:#1a7f37">+0</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+0</span> |
| [marcelocantos/progress-reports](https://github.com/marcelocantos/progress-reports) | 1 | 3 | <span style="color:#1a7f37">+29</span> | <span style="color:#cf222e">−12</span> | <span style="color:#1a7f37">+17</span> |
| [marcelocantos/t3-plugins](https://github.com/marcelocantos/t3-plugins) | 1 | 3 | <span style="color:#1a7f37">+58</span> | <span style="color:#cf222e">−0</span> | <span style="color:#1a7f37">+58</span> |
| [marcelocantos/t3code](https://github.com/marcelocantos/t3code) | 1 | 10 | <span style="color:#1a7f37">+71</span> | <span style="color:#cf222e">−16</span> | <span style="color:#1a7f37">+55</span> |

### Testing

| Repo | New tests | Notes |
|------|-----------|-------|
| [canticode/orthograph](https://github.com/canticode/orthograph) | ~267 | 3D spaces, native views, decals, replica undo |
| [marcelocantos/pigeon](https://github.com/marcelocantos/pigeon) | ~232 | Protocol v2 handshake, relay proofs, fuzz and journey tests |
| [Health-Management-Systems/hms](https://github.com/Health-Management-Systems/hms) | ~206 | Commercial; see private companion |
| [marcelocantos/mnemo](https://github.com/marcelocantos/mnemo) | ~109 | Ingest, backup and session contracts |
| [canticode/garmin-bridge](https://github.com/canticode/garmin-bridge) | ~40 | Fetch, auth and install |
| [marcelocantos/vellum](https://github.com/marcelocantos/vellum) | ~39 | SVG sizing, folders, T3 plugin gateway |
| [marcelocantos/bullseye](https://github.com/marcelocantos/bullseye) | ~39 | Ledger writes, locks and gates |
| [marcelocantos/finance](https://github.com/marcelocantos/finance) | ~38 | Statement parsing and signs |
| [marcelocantos/xbnf](https://github.com/marcelocantos/xbnf) | ~36 | Lookahead bounds, hunt regressions |
| [marcelocantos/threedee](https://github.com/marcelocantos/threedee) | ~36 | Print protocols, CAD fixes |
| [arr-ai/frozen](https://github.com/arr-ai/frozen) | ~35 | Analysis regressions, allocation |
| [marcelocantos/sqlpipe](https://github.com/marcelocantos/sqlpipe) | ~34 | Stale rounds, foreign-key actions |
| [marcelocantos/ytt](https://github.com/marcelocantos/ytt) | ~33 | Ingest identities, queue and cursor |
| [marcelocantos/vendep](https://github.com/marcelocantos/vendep) | ~31 | Vendoring transactions, late edits |
| [marcelocantos/pressgang](https://github.com/marcelocantos/pressgang) | ~24 | Filler hygiene, latch |
| [marcelocantos/spyder](https://github.com/marcelocantos/spyder) | ~22 | Tunnel, simulator and readiness |
| [marcelocantos/csp](https://github.com/marcelocantos/csp) | ~20 | Channel transfers, shutdown |
| [marcelocantos/loadmon](https://github.com/marcelocantos/loadmon) | ~15 | Sampling windows, memory averages |
| [marcelocantos/keyalive](https://github.com/marcelocantos/keyalive) | ~15 | Firmware identity and keep-awake |
| [marcelocantos/den](https://github.com/marcelocantos/den) | ~9 | Ledger audit |
| [marcelocantos/gouml](https://github.com/marcelocantos/gouml) | ~8 | Emitter correctness |
| [minicadesmobile/stock-car-racing](https://github.com/minicadesmobile/stock-car-racing) | ~5 | Commercial; see private companion |
| **Total** | **~1,293** | |

### Daily Activity

![Daily active repositories](daily-activity-2026-11-29.svg)

---

## Ideas & Innovations

### One Handshake, Implemented Once ([pigeon](https://github.com/marcelocantos/pigeon))

Four SDKs each carrying their own crypto means four places for a protocol bug. Pigeon v2 **implements the Noise `IKpsk2` handshake once, in C, and makes every other language a thin client of that core**, with the web SDK running the same code as WebAssembly. Because a session can only be built from a handshake, the raw-key entry points that invited misuse no longer exist to be called.

### A Model Must Be Able to Fail ([pigeon](https://github.com/marcelocantos/pigeon))

A formal model that accepts every mutant proves nothing. After finding man-in-the-middle invariants that held vacuously, **every TLC run is paired with a mutant that must fail and the ProVerif model carries its own mutants**, so the documents claim only what a failing mutant proves can be detected.

### Predict Undo From a Replica ([orthograph](https://github.com/canticode/orthograph))

Undo on a tablet feels broken at network latency. Orthograph **replicates the daemon's truth to each pad session with sqlpipe and predicts undo, redo and strokes locally**, reconciling by acknowledgement. The pad paints from its replica, and a report says where each predicted undo's time goes.

### Let the Host Draw Its Own 3D ([orthograph](https://github.com/canticode/orthograph))

One portable renderer would make every device equally mediocre. A host that declares `view3d` **draws 3D views natively, with WebGL2, Metal or an Android surface of its own, while the daemon's rasteriser covers exports and hosts without the capability**. One decal and surface-text contract, with a shared font set and layout rule, keeps the pictures agreeing across all of them.

### Run From a Copy That Never Changes Identity ([claudia](https://github.com/marcelocantos/claudia), [mnemo](https://github.com/marcelocantos/mnemo), [vellum](https://github.com/marcelocantos/vellum))

macOS ties privacy grants to a binary's signature and path, so every rebuild of a live daemon silently revoked what the user had granted. Daemons now **run from a fixed, signed `daemon-pin` copy under a Developer ID identity**, and a release program updates the copy deliberately. Rebuilding a development binary no longer changes what the running service is allowed to touch.

### Size a Drawing to What It Says ([vellum](https://github.com/marcelocantos/vellum))

An SVG in a document may be tiny, fixed or fluid. Vellum **grows a standalone drawing only until its text reaches reading size**, within the width available, and holds it to its container when it is drawn inline. The rule applies to inline, linked, figure, `data:` and remote images alike.

---

## Effort Estimate: Traditional vs. AI-Assisted

The week mixed a protocol rewrite with formal models, a cross-platform 3D drawing surface, a seven-release viewer train and a commercial translation campaign, with a fleet-wide signing change and audit closures across eight libraries. The difficulty sat in cryptographic correctness, native rendering on four hosts and keeping many small tools honest at once.

### Per-Project Estimates

| Project | Person-days | Why it's hard |
|---------|-------------|---------------|
| Commercial work (Stock Cars, HMS) | 40-62 | Detail in the private companion. |
| pigeon | 22-34 | A Noise `IKpsk2` handshake in C, relay ownership proofs, QUIC transport credit and slot lifecycle, fuzzing, and ProVerif and TLA+ models with mutants. |
| orthograph | 28-44 | Native 3D on WebGL2, Metal and Android surfaces, parametric posing through joints, rasterised decals and replica-predicted undo. |
| vellum | 8-12 | An SVG sizing rule, a policy gateway for a plugin, cloud-only files under launchd and signed releases on three platforms. |
| spyder, loadmon, claudia, mnemo, bullseye, pressgang and others | 14-22 | iOS tunnel and simulator lifecycle, sampling-window accounting, signed daemons that keep their privacy grants, and ledger locks. |
| xbnf, ytt, sqlpipe, vendep, sysinfo-mcp, csp, frozen, gouml, den | 22-36 | Parser memory bounds, ingest identities, replication rounds, vendoring transactions, channel shutdown and allocation-free hashing. |
| keyalive, threedee, garmin-bridge, finance | 14-22 | USB identity cloning on an ESP32-S3, print material protocols, keychain-backed API fetch and statement parsing. |

### The Diversity Tax

Authenticated key exchange and symbolic protocol verification, QUIC transport internals, fuzzing, WebAssembly, WebGL2, Metal and Android surface rendering, parametric CAD posing, SQLite replication, iOS and Android device internals, macOS code signing and launchd, SVG layout, parser theory, USB device descriptors and 3D printing, and the commercial products' own specialisms. No single specialist holds that range.

### Actual Human Effort This Week

| Project | Human hours | The human work |
|---------|-------------|----------------|
| Commercial work | 7-11 | Detail in the private companion. |
| pigeon | 4-7 | Reading the audit, choosing the v2 design and deciding what a model must prove. |
| orthograph | 5-8 | Pencil and device checks on iPad, Pixel Fold and Mac, and deciding where each host draws. |
| vellum | 2-3 | Viewer design judgement and release sign-off. |
| spyder, loadmon, claudia, mnemo, bullseye and others | 4-6 | Device checks, signing identity choices and release sign-off. |
| xbnf, ytt, sqlpipe, vendep, sysinfo-mcp, csp and others | 3-5 | Choosing which audit findings to fix first. |
| keyalive, threedee, garmin-bridge, finance | 3-6 | Board runs, prints and statement checks. |

### What If It Were One Person?

The specialist band sums to roughly 102-160 person-days. A generalist would also need ramp-up on Noise and ProVerif, native 3D pipelines on four hosts and macOS signing and privacy grants. Landed activity ran on all seven days.

### Bottom Line

| | Estimate |
|---|---|
| Single talented generalist (traditional) | **~148-232 person-days (~6.8-10.7 months)** |
| Specialist team (traditional) | **~102-160 person-days (~4.7-7.4 person-months)** |
| Actual human effort this week | **~28-46 hours (~3.5-5.75 person-days)** |
| **Multiplier vs. generalist** | **~26-66x** |
| **Multiplier vs. specialist team** | **~18-46x** |

The multiplier is highest on the protocol and hardening work, where a model, a fuzzer or a gate absorbs most of the cost. It is lowest on the drawing surface and the commercial products, where devices and a human eye set the pace. The human contribution concentrated on deciding what counts as proof: a handshake must be the only way to a session, a model must be able to fail, and a daemon must keep what it was granted.
