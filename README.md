# stvnadore-site (`https://stvnadore.org/`)

Public static HTML5 and CSS3 ecosystem hub for **Strongly Typed Value Notation (STVN 2.1.0 GA)**.

---

- Version: 2.1.0 - 2026.12.29

---

## Zero-Build Minimalist Architecture

`stvnadore-site` serves `https://stvnadore.org/` directly from the `main` branch via GitHub Pages with zero external runtime or build-tool dependencies:

* **Self-Contained Document (`index.html`):** Embeds semantic HTML5 landmarks, responsive CSS Grid layout rules, and an inline `:#` SVG data-URI favicon in a single file (`0` `package.json`, `0` Node.js build steps, `0` external `<script>` tags, `0` external stylesheets, and `0` web-font requests).
* **GitHub Pages Root Deployment (`CNAME` & `.nojekyll`):** `CNAME` binds custom apex domain `stvnadore.org` (`14` bytes: `stvnadore.org` + `0x0A` `LF`), and `.nojekyll` (`0` bytes) serves static root assets verbatim without Ruby/Jekyll processing.
* **Working-Tree Isolation (`.gitignore`):** Excludes `temp/` local engineering proposals and IDE/OS metadata files so non-public workspace artifacts are never staged or deployed under `.nojekyll`.

---

## Dual-Track Visual Design Tokens

| CSS Custom Property | Hex Value | Semantic Role |
| :--- | :--- | :--- |
| `--bg` | `#0b1120` | Primary dark-slate canvas background (paired with `#172554` top radial glow) |
| `--surface` / `--surface-alt` | `#111827` / `#0f172a` | Elevated repository card and code-comparison panel surfaces |
| `--border` / `--border-hi` | `#1e293b` / `#334155` | Structural card dividers and interactive hover borders |
| `--typic` | `#38bdf8` | Sky-blue `:Typic` track sigil accent and anchor color |
| `--value` | `#34d399` | Emerald-green `#Value` track sigil accent, version badge, and coordinate highlight |
| `--warn` | `#f87171` | Coral-red indicator for untyped lossy wire primitives |

---

## Hero STVN Conformance & `EOL-HYGIENE-01` Verification

1. **Hero Payload Soundness (`delivery_zone.geo.stvn`):** Compiles under `StvnParserConfig.STRICT` (`stvnadore-core:2.1.0`) at `Ctrl+Alt+L` `StvnSourceFormatter` fixed point with `0` compiler errors, `0` compiler warnings (`W001`–`W003`), and `0` IntelliJ IDEA inspection warnings across all `30` local inspections (`#maxSize <= 4096` enforced on `:ZoneId` and `:VertexRing`).
2. **Pure Unix `LF` Discipline (`EOL-HYGIENE-01`):** Every non-empty text file (`index.html`, `CNAME`, `.gitattributes`, `.editorconfig`, `.gitignore`, `README.md`) is UTF-8 without BOM containing `0` `0x0D` (`CR`) bytes, `0` `0x09` (`TAB`) bytes, a single trailing `0x0A` (`LF`) at EOF, and `0` pre-release version suffixes.
3. **Automated Verification:** Run `..\build-ecosystem.cmd` (Windows) or `../build-ecosystem.sh` (Linux / macOS) from the parent workspace root (`Step [5/5]`).

---

# Version History

## v2.1.0

- 2026.12.29
- Updated `index.html` to the STVN `2.1.0` GA ecosystem baseline, aligning all `v2.1.0 GA` badges, Open Graph metadata, and hero `delivery_zone.geo.stvn` `:VertexRing` bounded set cardinality (`#maxSize 1024`) for zero-warning `StvnParserConfig.STRICT` and `30`-inspection conformance
- Added `.card-coords` artifact coordinate badges, direct Maven Central links (`stvnadore-core`, `stvnadore-repository-client`, `stvnadore-repository-server`, `stvnadore-app-showcase-chess`), JetBrains Marketplace (`34095-stvn-language-support`), and `STVN_REPOSITORY_SPEC.md` (`STVN-SPEC-REPO-03`) navigation and specification cards alongside mobile-safe `minmax(min(100%, ...), 1fr)` CSS Grid tracks
- Added `README.md`, `.editorconfig`, `.gitignore` (`temp/` working-tree isolation), and expanded `.gitattributes` enforcing `EOL-HYGIENE-01` pure Unix `LF` and zero-Node.js static verification (`build-ecosystem.cmd` / `build-ecosystem.sh` Step `[5/5]`)

## v2.0.1

- 2026.12.18
- Initialized the `https://stvnadore.org/` STVN `2.0.1` GA zero-build static HTML5 and CSS3 ecosystem hub (`index.html`, `CNAME`, `.nojekyll`, and `.gitattributes`) for direct GitHub Pages apex-domain deployment
- Introduced dual-track `:Typic` (`#38bdf8`) and `#Value` (`#34d399`) visual design tokens, inline `:#` SVG data-URI branding, side-by-side `delivery_zone.json` vs. `delivery_zone.geo.stvn` comparison panels, four core VOP soundness pillars, and ecosystem repository and companion specification directories
