# [marcelocantos/vellum](https://github.com/marcelocantos/vellum)

A Go MCP server and CLI that converts Markdown to styled PDF via goldmark and WeasyPrint (with Prince as an opt-in backend), delivers the result to the macOS pasteboard as RTF, HTML and plain text in one transaction, and imports rich-text documents back to Markdown.

## The journey

vellum was created in mid-April as a new Go MCP server for Markdown-to-PDF conversion, built on [goldmark](https://github.com/yuin/goldmark) and [Prince](https://www.princexml.com/), with KaTeX maths, Mermaid diagrams and GitHub-flavoured CSS. It arrived fully dressed rather than as a prototype — CLAUDE.md, README, STABILITY.md, an agents guide, HANDOVER.md, Apache 2.0 licensing, CI and release workflows and a test suite all landed in the same six commits as v0.1.0. It shares its problem domain with [mpe2pdf](mpe2pdf.md), which gained an MCP mode the same week.

The distinguishing feature came a fortnight later. v0.2.0's `convert_to_clipboard` (🎯T7) puts RTF, HTML and plain text on the macOS pasteboard in **one atomic NSPasteboard transaction** — a single `declareTypes:` / `setData:forType:` pair — with RTF and plain text derived in-process from the assembled HTML via `NSAttributedString`. That required splitting `Render` / `RenderFile` out of the convert pipeline so callers can obtain the HTML page without invoking Prince at all. It replaced a `textutil` + `osascript` pipeline that was single-representation, lossy on round-trip and offered no commit confirmation; NSPasteboard's synchronous API guarantees `Write` returns only after `changeCount` advances. A cgo round-trip test reads each representation back and asserts the RTF carries the `{\rtf` signature and that plain text does not leak RTF source. Linux and Windows backends return `ErrUnsupported`.

Two rounds of delivery mechanics followed. v0.3.0 replaced v0.2.0's launchd-`PATH`-via-service-block fix with an install-time shell wrapper at `bin/vellum` that prepends `HOMEBREW_PREFIX/bin`, `/usr/local/bin` and the usual user tool directories before exec'ing `bin/vellum-bin` — the same problem (node, mmdc and prince must resolve however vellum is launched) solved for terminal invocation, MCP clients with a stripped launchd Aqua context, and `brew services`, where the service block had only ever covered the third. The release workflow gained `CGO_ENABLED=1` on darwin, since the clipboard backend links Cocoa through `objc/foundation` bindings.

The last two releases broadened the surface. v0.4.0 made **WeasyPrint the default** and Prince an opt-in, behind a new `convert.Backend` interface, and expanded `convert.Style` into a 13-field customisation surface (font size, line height, font families, page size and margins, page numbers, running head, bookmarks, hyphenation, BCP-47 lang, PDF/A) resolved per-call over a `config/` package reading `~/.config/vellum/config.yaml` over built-in defaults, with a `--backend` CLI flag, `style`/`backend` options on the MCP tools, relative-path image resolution via `--baseurl`, and a Homebrew formula that `depends_on "weasyprint"` so the open-source path works out of the box. v0.5.0 closed the loop in the other direction with a rich-text importer converting RTF, DOCX, HTML, ODT, EPUB and related formats to Markdown. A localhost Markdown view with TOC, lightbox and theme followed, MCP hosted on the view daemon so brew-service clients do not spawn `vellum --mcp`, and shipping moved to local `cv release` / tapper — GitHub Actions workflows dropped. On macOS 26 the HTML importer is a launchd agent; conversion falls back to pandoc and names the route. v0.24.0 then **lifts Mermaid SVGs out of the document** — two small diagrams had been ~390 KB of inline SVG in a 10 KB page — serving each as `/_vellum/fragment` and fetching when they near the viewport.

v0.26.0 ships the KaTeX stylesheet and fonts with the binary and never fetches a CDN. Slide text is matched across pandoc's per-token code runs. A small authored Confluence layout corpus stays in the headline line count; the font files themselves do not. The same week recorded the 1.0 judgment and retired the settling clock.

v0.27.0 narrowed releases to darwin-arm64 and dropped Linux; v0.28.0 then **shipped Windows** — a pure-Go clipboard (CF_HTML, RTF, Unicode text, PDF, `CF_HDROP`), a Scheduled Task service, drive-letter paths and `file://` URLs, a rename-following poll watcher, and arm64/amd64 zips with a Scoop manifest. v0.26.1 bumped dependencies.

v0.29–v0.35 closed the Windows bookkeeping, moved the CLI and MCP converters onto one fail-fast dependency path, and added `make verify-release`, an end-to-end battery against the Homebrew install running under its supervisord release program. Same-page anchors now resolve and wide PDF artifacts fit the viewer.

v0.36.0 (week ending 1 Nov) pins a leading viewer title under the toolbar as the page scrolls.

## Highlights

- **Atomic macOS clipboard delivery** — v0.2.0's `convert_to_clipboard` writes RTF, HTML and plain text in one NSPasteboard transaction, replacing a lossy `textutil` + `osascript` pipeline. ([2026-04-26](../../reports/weekly-report-2026-04-26.md))
- **`Render` / `RenderFile` split** — callers can obtain the assembled HTML page without invoking Prince, which is what made in-process RTF derivation possible. ([2026-04-26](../../reports/weekly-report-2026-04-26.md))
- **v0.4.0 makes WeasyPrint the default** — a `convert.Backend` interface, a 13-field `convert.Style`, a `config/` package and per-call-over-config-over-default precedence, with Prince demoted to an opt-in. ([2026-05-17](../../reports/weekly-report-2026-05-17.md))
- **v0.5.0 rich-text import** — an importer converting RTF/DOCX/HTML/ODT/EPUB and friends to Markdown, with new MCP tools. ([2026-06-14](../../reports/weekly-report-2026-06-14.md))
- **v0.8.0 media-orthogonal `convert`** — four MCP tools collapse into one taking `from`/`to` media (file, content, clipboard, file reference), with legacy sugars expanding into the same router. ([2026-08-02](../../reports/weekly-report-2026-08-02.md))
- **A corpus that cannot verify its own producer** — import fixtures built from implementations with no pandoc lineage, enforced by a provenance test, which found a `.doc` binary being returned as Markdown content on its first run. ([2026-08-09](../../reports/weekly-report-2026-08-09.md))
- **AppKit's HTML importer is a launchd agent** — on macOS 26, `NSAttributedString` HTML init brokers to `com.apple.textkit.nsattributedstringagent`; vellum falls back to pandoc and names the route when that agent is unreachable. ([2026-08-16](../../reports/weekly-report-2026-08-16.md))
- **Localhost Markdown view** — TOC, lightbox, theme cycle, HTTP MCP on the view daemon; ship locally via tapper. ([2026-08-30](../../reports/weekly-report-2026-08-30.md))
- **Static TOC, live reload, consented task toggles** — in-document TOC for convert sinks; viewer live reload; checkbox consent modal (v0.18–v0.19). ([2026-09-13](../../reports/weekly-report-2026-09-13.md))
- **Lazy Mermaid fragments (v0.24.0)** — serve-time lift of every Mermaid SVG to `/_vellum/fragment`; fetch when they near the viewport. ([2026-10-04](../../reports/weekly-report-2026-10-04.md))
- **Offline KaTeX (v0.26.0)** — stylesheet and fonts ship with the binary; maths never fetches a CDN. ([2026-10-11](../../reports/weekly-report-2026-10-11.md))
- **Release-path proof (v0.29–v0.35)** — Windows bookkeeping closed; shared fail-fast converters; `make verify-release` against the Homebrew install. ([2026-10-25](../../reports/weekly-report-2026-10-25.md))
- **Seven releases in a week** — a redesigned viewer, SVG that grows to reading size, `viewer.folders` and a T3 Code plugin card (v0.43.0–v0.49.0). ([11-23](../../reports/weekly-report-2026-11-29.md))
- **The reader keeps their place** — the same passage through rewrites and navigation, remembered folds, and a sealed viewer bundle (v0.52.0–v0.57.0). ([12-14](../../reports/weekly-report-2026-12-20.md))

## Standouts

- **Three clipboard representations in one atomic transaction** — a single `declareTypes:` / `setData:forType:` pair puts RTF, HTML and plain text on the pasteboard together, with RTF and plain text derived in-process from the assembled HTML, replacing a `textutil` + `osascript` pipeline that was single-representation, lossy and gave no commit confirmation. ([2026-04-26](../../reports/weekly-report-2026-04-26.md))
- **One `PATH` fix for three launch contexts** — v0.3.0's install-time shell wrapper superseded the launchd service block, which had only ever covered `brew services`; terminal invocation and MCP clients with a stripped Aqua context now resolve node, mmdc and prince too. ([2026-05-03](../../reports/weekly-report-2026-05-03.md))
- **The commercial renderer demoted to opt-in** — v0.4.0 put WeasyPrint behind a new `convert.Backend` interface as the default, with a 13-field `convert.Style` and per-call-over-config-over-default precedence, so the open-source path works straight out of `brew install`. ([2026-05-17](../../reports/weekly-report-2026-05-17.md))
- **The importer is another process** — paired sandbox-exec oracles pin the clipboard failure to one mach service (deny TextKit → pandoc; deny WindowServer → still AppKit) and refute "AppKit needs a GUI session". ([2026-08-16](../../reports/weekly-report-2026-08-16.md))
- **Never a CDN** — KaTeX's stylesheet and fonts are vendored; a maths page renders with the network off. ([2026-10-11](../../reports/weekly-report-2026-10-11.md))

## Metrics

| Metric | Value |
|--------|-------|
| Weeks active | 24 |
| Commits | ~235 |
| Human attention | ~11–24 h |
| Traditional equivalent | ~1.6–2.8 months |
| Multiplier | ~18–95× |

## Weekly reports

[04-12](../../reports/weekly-report-2026-04-12.md), [04-26](../../reports/weekly-report-2026-04-26.md), [05-03](../../reports/weekly-report-2026-05-03.md), [05-10](../../reports/weekly-report-2026-05-10.md), [05-17](../../reports/weekly-report-2026-05-17.md), [06-14](../../reports/weekly-report-2026-06-14.md), [07-27](../../reports/weekly-report-2026-08-02.md), [08-03](../../reports/weekly-report-2026-08-09.md), [08-10](../../reports/weekly-report-2026-08-16.md), [08-17](../../reports/weekly-report-2026-08-23.md), [08-24](../../reports/weekly-report-2026-08-30.md), [09-07](../../reports/weekly-report-2026-09-13.md), [09-28](../../reports/weekly-report-2026-10-04.md), [10-05](../../reports/weekly-report-2026-10-11.md), [10-12](../../reports/weekly-report-2026-10-18.md), [10-19](../../reports/weekly-report-2026-10-25.md), [11-01](../../reports/weekly-report-2026-11-01.md), [11-02](../../reports/weekly-report-2026-11-08.md), [11-09](../../reports/weekly-report-2026-11-15.md), [11-16](../../reports/weekly-report-2026-11-22.md), [11-23](../../reports/weekly-report-2026-11-29.md), [11-30](../../reports/weekly-report-2026-12-06.md), [12-07](../../reports/weekly-report-2026-12-13.md), [12-14](../../reports/weekly-report-2026-12-20.md)
