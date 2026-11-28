# Folioh

Folioh is one product: Folioh Docs, a documentation engine shipped as the `folioh`
binary. It owns the engine, the CLI host, and the public interfaces extensions
use; `folioh-cli` carries that host as a library and builds the binary.
Positioning, voice, and direction live in `PRODUCT.md`.

## Source of Truth

- `AGENTS.md` is the guidance for contributors and coding agents; `CLAUDE.md` must only import it (`@AGENTS.md`).
- The specification is the fixtures each crate keeps under `crates/<crate>/tests/fixtures/`, the example projects in `docs/examples/` and the Rust tests. A crate is correct when its output fits them. A change to a shape they fix is a deliberate decision, stated in the PR.
- No Python in the repository or the product: Python is a documented language, read by a parser crate. The previous Python implementation is not a target to match; there is no reference build and no parity job.
- What Folioh does for its users is documented in `docs/guide/` (see [Where behaviour is documented](#where-behaviour-is-documented)), not in this file.
- Do not commit implementation plans, specs, progress logs, planning notes or backlog files; durable knowledge goes into code, tests and `docs/guide/`.

## Project Structure

The root `Cargo.toml` is a virtual workspace over the eleven crates under
`crates/`; `crates/folioh-cli/tests/workspace_boundaries.rs` pins that ownership.

- `crates/*` - the engine: `folioh-cli` (CLI host, commands, pipeline and terminal UI; `src/bin/folioh.rs` only calls `folioh_cli::run`), `folioh-config` (`docs.yaml`), `folioh-mdx`, `folioh-plugins` (plugin interfaces, host and built-ins), `folioh-site`, `folioh-watch`, `folioh-ir`, `folioh-lang-python`, `folioh-lang-javascript`, `folioh-lang-rust`, and `folioh-docs` (IR to pages, cross-references and coverage)
- `template/` - the bundled Next.js/Nextra site template, built with pnpm: the one frontend template
- `docs/` - the guides (`guide/`), the sample projects the guides build (`examples/`), site components (`components/`) and the README images (`readme/`)
- `crates/<crate>/tests/fixtures/` - the specification, beside the crate whose tests read it; the goldens are listed in `docs/guide/developing.md`. `FOLIOH_UPDATE_GOLDEN=1` rewrites the goldens whose tests carry the switch; read the diff, never regenerate to make a test pass
- `docs.yaml` - Folioh's own site config (landing, roadmap), the integration fixture; `theme/folioh-site/` is its theme
- `install.sh` - the binary installer behind the install one-liner
- `.github/workflows/` - `rust.yml` (fmt, clippy, test), `release.yml` (a `v*` tag builds the release archives and publishes the GitHub Release), `pages.yml` and `branch-previews.yml` (production deploy from `main`, a preview per same-repository PR)
- Repository policy, `.github` automation, legal files, contributor guidance and agent instructions stay at the root, one of each: one `README.md`, one `PRODUCT.md`, one `rust-toolchain.toml`, one `.gitignore`.

## Development

A Rust toolchain via rustup (`rust-toolchain.toml` pins stable with `clippy` and `rustfmt`), plus Node.js 20.19+ and pnpm 10 for `folioh build`, `folioh serve` and template work. The checks CI runs (`.github/workflows/rust.yml`), from the repository root:

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

`cargo build --release` builds `target/release/folioh`; CI does not run it, the release workflow does.

While iterating, run the narrowest useful selection (`cargo test -p folioh-config`, `cargo test -p folioh-cli --test release_surface`), then the checks above once the implementation is complete. `cargo run --release -p folioh-cli -- build --clean` runs the binary without installing it. Template dev server: `cd template && pnpm install && pnpm run dev`.

The bundled template is embedded in the binary (`folioh-site`'s `build.rs`), materialised once under the user cache dir and copied into `.build/`. `FOLIOH_TEMPLATE_DIR` points the build at a template checkout for template development. `FOLIOH_FRONTEND_RUNTIME=noop` is a test-only seam that skips the pnpm/Next runtime so pipeline tests run without Node; it is not a user switch. The ignored `folioh-site` real-export suite runs the Playwright navigation regression when `FOLIOH_PLAYWRIGHT_MODULE` points at an installed Playwright module.

Test layout is described in `docs/guide/developing.md` (Tests): unit tests in a `foo_tests.rs` file beside `foo.rs`, integration tests under each crate's `tests/`, the CLI suites in `crates/folioh-cli/tests/`. Tests reach private items through the existing module hierarchy. A behaviour is pinned by a Rust test or a black-box run of the binary, never Python: a unit test when it is local to one function, an integration test when it crosses crates or touches the filesystem, a run of the built binary against a `docs/examples/` project and its golden when it is what a user sees. A new test must pin a distinct public behaviour or failure boundary; extend an existing table when only the inputs differ, and batch cases that share an expensive subprocess, Git repository or site build.

### Repository workflows

- Private, same-repository CI, Pages and preview jobs run on the NAS runner (`self-hosted`, `nas`); public repositories, external pull requests, release builds and the workflows `folioh init` generates stay on GitHub-hosted runners. Matrix labels keep the required check names stable.
- Preview build and deploy jobs use Rust cache prefixes separate from the main and release keys, fallback restores included. Cache prefixes do not isolate a persistent runner account.
- Production, preview and trusted deploy checkouts use separate directories. PR builds stay read-only and do not persist checkout credentials; the fork, draft and stale-head gates stay enforced.
- Workflow artifacts are temporary handoffs: every upload sets `retention-days: 1`. After a verified deploy or a published release, the trusted consumer removes only its own named artifacts from `context.runId`, never other runs or GitHub Release assets. `actions: write` stays in those cleanup consumers. Never upload build caches, dependencies or workspaces. A change to this lifecycle must pass `crates/folioh-cli/tests/pages_workflows.rs`.

## Where behaviour is documented

The fixtures and tests pin the exact shapes; the guides describe them for users. When you add or change behaviour, update the matching page:

- `docs.yaml` keys and validation, sidebar order, search, feedback, branding, gated features: `docs/guide/configuration.md`
- Commands (`build`, `serve`, `init`, `coverage`, `roadmap`, `--update`), watching, incremental builds, the workspace lock: `docs/guide/cli.md`, `docs/guide/troubleshooting.md`
- Source readers (Python, JavaScript, Rust) and exclusions: `docs/guide/languages.md`; docstrings: `docs/guide/docstrings.md`; API pages: `docs/guide/api-reference.md`
- Pipeline, crate boundaries, Markdown mirrors, LLM indexes: `docs/guide/architecture.md`
- Components: `docs/guide/components/`; presets and the theme gallery: `docs/guide/components/theme-configurator.md`
- Theme packages, custom templates, personalization: `docs/guide/theming/`
- Landing, roadmap, openapi, the plugin interface and the authoring contract: `docs/guide/plugins/`
- Deploy targets, base paths, branch previews, generated CI: `docs/guide/deployment/`
- Repository layout, tests, goldens, the template, CI and releasing: `docs/guide/developing.md`
- Migration from Sphinx and route aliases: `docs/guide/migration.md`

## Invariants

Rules the guides do not show and the code must keep:

- **Gated features.** A disabled feature has no public docs or generated pages and stays out of navigation, guide overviews, search, sitemap and LLM output. A gated page carries a Callout saying exactly "Not available in this release" under its H1. Experimental gates never hide authored pages by filename.
- **Config.** `docs.yaml` is validated in `folioh-config`, one field-specific error per field; internal errors never leak.
- **Languages.** Every recognised language has a reader in the binary, and a parser never requires the language's SDK. The exclude rule (exact path, subtree, glob) is implemented once, in `folioh-ir::excludes`.
- **Build and watch** share one source parser and route derivation; no watcher-only route path. A page skipped as unchanged still registers its route, so the contract's `routes` never shrink on a warm build. Preview example digests use the Folioh version, not the executable hash.
- **Generated output never overwrites user pages.** Route collisions fail before any write; warm-build sweeps remove only files whose recorded content hash still matches.
- **Workspace lock.** Lock and owner files sit beside `.build/`, not inside it; recovery never trusts PID liveness or deletes a live holder's lock. Signal handlers only set atomic flags and are scoped to the serve session or init prompt.
- **Plugin interface.** `Plugin::name` and `Plugin::config_keys` return owned values; the extension-registry types round-trip through JSON keeping `IndexMap` order. MDX contract membership is an explicit flag on a component definition, never inferred from props. Link checking and link rewriting share one file-relative path calculation.
- **Template.** Component-family CSS (`template/app/styles/{shell,callout,disclosure,code,shapes,surfaces,components}.css`) is keyed on `html[data-folioh-preset="<id>"]`; only the callout tone variables, the base Kbd/Marker/Term look, the floating feedback button and the hidden `code-block-language` label apply to every preset. ThemeGallery is the only theme control and curates presets by object identity. Only a bundled icon marked `data-folioh-icon` gets preset artwork. Nextra class names are looked up only in `template/lib/nextra-dom.ts`; the mobile drawer switches at Nextra's `md` (`width < 48rem` in CSS and JS, never a px query). Folioh's own product links live only in `theme/folioh-site/`. Adapted cojeev and Omarchy code keeps its attribution (`THIRD-PARTY-NOTICES.md`).

## Key Decisions

- Built-in integrations (landing, roadmap, openapi) are compiled in and activate through their own `docs.yaml` section; there is no `plugins:` key. Project plugins return as sidecars in any language over NDJSON JSON-RPC on stdio; until then every page about them says "Not available in this release".
- Distribution is `install.sh` from GitHub Releases, one archive per platform; no PyPI, npm or Homebrew for the binary.
- The frontend stays TypeScript: the template needs Node.js and pnpm for `folioh build` and `folioh serve`; the deployed site needs neither.
- `source.<language>` keys share the `paths` + `exclude` shape (`source.python.paths` + `source.python.exclude`, not a mixed list/mapping).
- Static export works with `output: 'export'`, `force-static` on route handlers, and Pagefind `postbuild`.
- `project.url` feeds sitemap/canonical metadata only; never derive local or static asset base paths from it.
- Turbopack requires `resolveAlias` for `next-mdx-import-source-file`.
- nextra-theme-docs 4.6.1 has a Zod v4 bug (`children` in LayoutPropsSchema is nonoptional but destructured before validation); template preparation patches the schema.
- `getPageMap("/docs")` is correct: it returns children only and avoids a redundant "Docs" wrapper in the sidebar.
- Markdown->MDX conversion must strip `<iframe>`/`<script>` tags and RST directives (`{eval-rst}`), escape `{}`, and convert `.md` links.
- Custom templates are full frontend ownership: `template.path` selects a trusted local Next/Nextra-compatible workspace and `template.params` is template-owned JSON. Do not model this as a Folioh color-token override layer.

## UI Design Style

- **Never use the mono face for labels.** JetBrains Mono (`font-mono`) is for version numerals and literal command text. Eyebrows, status words, section labels, list ordinals and back-links take the sans (Sora) at a small size; weight, colour and letter-spacing do the work. Keep the uppercase `tracking-[0.14em]`, drop the mono. More than two or three distinct `font-mono` roles in a component means it is being abused.
- **A page names itself once.** No header rule repeating a name the body heading already carries, and no `ViewHeaderRule` micro-label above a page that titles itself.
- **One background.** A page header sits on the page, not on its own `bg-card` slab behind a border. No decorative backdrops, and never an ornamental diagram above a real one.
- **Get presence from hierarchy, not size.** Plugin pages take the landing's register (`text-3xl sm:text-4xl font-bold`, up to `text-5xl`/`6xl` for one hero), never docs-body 15px and never `clamp()` display type. Make the in-progress thing dominant, compress what is settled, fade what is far off.
- **Reserve the accent** (`text-primary`) for what is happening now.
- **No UI that narrates itself**: no legends, keyboard hints, captions restating the drawing or N-of-M ratios. Implement the keyboard, do not advertise it. If states need a legend, fix the states.

## Working Style

- **Build in small steps, one part at a time.** Settle the header, then the skeleton, then the rows.
- **Prototype inside the built site**, at a real route, never as standalone HTML.
- **The bar is the page it replaces.** Keep the incumbent reachable at a second route while a redesign is open, and retire it once the replacement lands.

## Writing Style

- **Go easy on the spaced em dash (" — ").** At most one per sentence, never as a comma substitute inside a listing; prefer a colon, a comma or a full stop. A single term–gloss label is fine.
- **Undefined work gets few words.** Detail is earned by the work actually done; say the little that is true and stop.
- **Name a field without its colon.** In prose a config field is `output`, not `output:`. A section named as a block keeps its colon (`roadmap:`, `landing:`).
- **User docs carry no work status.** Never "skeleton", "stub" or "in progress"; a gated feature says exactly "Not available in this release" and nothing more.

## Documentation Policy

- **Always document new features** in the corresponding `docs/guide/` page; no feature is done until it is documented. For demos and examples prefer `PreviewCode`: the code + rendered preview pair is the house style.
- **Review follow-ups** become focused tests, user-facing docs or a concise line here, never a backlog file.
- **Sidebar ordering.** Add new pages to their parent directory's `_meta.yaml` order list; each folder owns its children's order, and the engine never registers product page names. No emojis in sidebar titles.

## Roadmap Policy

The `roadmap:` block in `docs.yaml` traces product direction: where Folioh is going and what a reader gets when it arrives. It is not a work log, a release checklist or a bug list.

- **The test.** Keep a line if it names something Folioh does for its users, or a stance the product is moving toward. Cut Folioh's own release hygiene, repairs of a promise already made, collateral about the product, and restatements of the phase title or summary. Maintenance, release work and fixes are tracked in issues.
- **A phase sets the default; a line may correct it.** A phase's `status` is the done state of every line under it. In a release in progress, a finished line is written as `- text: "…"` with `done: true`, which wins over the phase. Mark a line done only when it is built and you have checked. Work shipped in an earlier release belongs to that release: move it or cut it.
- **One release registry.** Every phase describes Folioh Docs and carries `project: "docs"`.
- **A phase that is only a name stays a name**: a title, a layer, one summary sentence and an explicit `features: []` (the renderer reads `phase.features.length`, so omitting the key throws).
- **Register.** Phase summaries are one or two selling sentences; feature lines are short outcome statements, not commands or file paths.

## Git Policy

- **No AI attribution.** No `Co-Authored-By` or other AI co-author trailers in commit messages or PR bodies.
- **One change, one PR.** Branch from `main` and open a PR against it, small enough to read in one sitting.

## Validation Policy

Never report a change (feature or fix) as done without validation:

1. The checks above pass (`cargo fmt --all --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`).
2. `cargo run --release -p folioh-cli -- serve --verbose` from the repository root builds Folioh's own site without errors and the server starts.
3. Key pages answer (`curl -s -o /dev/null -w "%{http_code}" http://localhost:4321/docs/...`) and existing ones still load: components, landing, roadmap.

Develop and test against Folioh's own docs (`docs/guide/` and the root `docs.yaml`): the site is the product showcase. p2pfl (https://github.com/p2pfl/p2pfl) is the secondary, real-world Sphinx project for migration checks.
