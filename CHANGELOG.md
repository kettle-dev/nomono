# Changelog

[![SemVer 2.0.0][📌semver-img]][📌semver] [![Keep-A-Changelog 1.0.0][📗keep-changelog-img]][📗keep-changelog]

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog][📗keep-changelog],
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html),
and [yes][📌major-versions-not-sacred], platform and engine support are part of the [public API][📌semver-breaking].
Please file a bug if you notice a violation of semantic versioning.

[📌semver]: https://semver.org/spec/v2.0.0.html
[📌semver-img]: https://img.shields.io/badge/semver-2.0.0-FFDD67.svg?style=flat
[📌semver-breaking]: https://github.com/semver/semver/issues/716#issuecomment-869336139
[📌major-versions-not-sacred]: https://tom.preston-werner.com/2022/05/23/major-version-numbers-are-not-sacred.html
[📗keep-changelog]: https://keepachangelog.com/en/1.0.0/
[📗keep-changelog-img]: https://img.shields.io/badge/keep--a--changelog-1.0.0-FFDD67.svg?style=flat

## [Unreleased]

### Added

### Changed

### Deprecated

### Removed

### Fixed

### Security

## [1.1.28] - 2026-12-24

- TAG: [v1.1.28][1.1.28t]
- COVERAGE: 97.22% -- 210/216 lines in 7 files
- BRANCH COVERAGE: 87.10% -- 81/93 branches in 7 files
- 27.78% documented

### Changed

- [kc] kettle-jem/template: updated 8 project files since the last release:
  - code and tests (1)
  - dependencies (7)

### Fixed

- Resolver debug diagnostic (`Nomono gem_paths: ...`) now goes to stderr instead of stdout, so it can no longer leak into files generated from captured stdout (e.g. appraisal gemfiles from `appraisal generate`), which broke CI with "Undefined local variable or method 'Nomono'" (fixes #38)

- kettle-jem-template-20261224-001 - Removed `gemfiles/modular/duel.gemfile` from the root `Gemfile` (keeping Duel in the `perf` appraisal / `gemfiles/perf.gemfile`) so Dependabot can resolve bundles on gems with `required_ruby_version` below Ruby 3.3.

## [1.1.27] - 2026-12-24

- TAG: [v1.1.27][1.1.27t]
- COVERAGE: 97.22% -- 210/216 lines in 7 files
- BRANCH COVERAGE: 87.10% -- 81/93 branches in 7 files
- 27.78% documented

### Added

- kettle-jem-template-20261214-001 - Templating now adds new template defaults to `patterns` and `license_eye.dependency_licenses` in `.structuredmerge/kettle-jem.yml`, keeps project-added items, and drops only items the template itself removed (tracked under `config_defaults` in `.structuredmerge/kettle-jem.lock`). Empty `.github/FUNDING.yml` platform values (`open_collective`, `ko_fi`, `liberapay`, `buy_me_a_coffee`) are filled from configured funding values; existing values are never overwritten.

### Changed

- [kc] kettle-jem/template: updated 17 project files since the last release:
  - code and tests (1)
  - configuration (2)
  - dependencies (11)
  - other (2)
  - workflows (1)

- kettle-jem-template-20261215-001 - Default CI platforms to Linux for projects without a platform selection; macOS and Windows can be enabled in kettle-jem configuration.
- kettle-jem-template-20261216-002 - Duel performance regression guards are now enabled by default for `full`-profile gems (opt out with `workflows.duel: false`), seeding a starter `duel/boot_duel.rb` (`duel_process` using `code:` for Duel 0.4.0+) when no `duel/**/*_duel.rb` benchmarks exist yet; existing projects with custom `duel_process` benchmarks should rename `ruby:` to `code:` for Duel 0.4.0.

### Fixed

- kettle-jem-template-20261216-001 - `README.md` templating removes a stale duplicate `## 🦷 FLOSS Funding` section (with its dangling `OPENCOLLECTIVE-ORGANIZATIONS:END` marker and duplicate `[kettle-readme-backers]` reference) left by kettle-jem 8.0.0, and separates headings glued to a closing HTML tag so they are recognized.
- kettle-jem-template-20261217-001 - Copyright notices (`LICENSE.md` and related files) collapse author name aliases from kettle-jem's packaged defaults even when this project's `.structuredmerge/kettle-jem.yml` predates them, removing duplicate holder lines for the same person.
- kettle-jem-template-20261222-001 - `.gitignore` now ignores `Gemfile.local.lock` unanchored at any depth so local-path Bundler lockfiles in standalone gems and monorepo subgems are not accidentally committed.
- kettle-jem-template-20261223-001 - Ignore Combustion internal application test logs.

## [1.1.26] - 2026-12-15

- TAG: [v1.1.26][1.1.26t]
- COVERAGE: 97.22% -- 210/216 lines in 7 files
- BRANCH COVERAGE: 87.10% -- 81/93 branches in 7 files
- 27.78% documented

### Changed

- [kc] kettle-jem/template: updated 14 project files since the last release:
  - code and tests (1)
  - dependencies (7)
  - documentation (2)
  - other (4)

- kettle-jem-template-20261212-003 - Update the generated Discord notifier workflow to pin sarisia/actions-status-discord v1.17.0.

### Fixed

- kettle-jem-template-20261212-004 - Refresh the appraisal-root lockfile after templating changes direct sibling wiring so release tooling can find the locked nomono bootstrap gem.

- kettle-jem-template-20261212-005 - Generated `Appraisal.root.gemfile` now declares `gem "nomono"` outside the env-gated direct-sibling block (guarded by `!respond_to?(:generator_only)` and skipped below Ruby 3.2, nomono's own floor), so Bundler keeps nomono registry-locked in `Appraisal.root.gemfile.lock` across rewrites in every env while old-Ruby compatibility lanes can still bundle; previously the first plain-env `bundle` run dropped it and release bootstrap isolation failed with `Cannot isolate Gemfile bootstrap "nomono"`.

- kettle-jem-template-20261212-006 - Generated `Appraisal.root.gemfile` loads `gemfiles/modular/templating.gemfile` under plain Bundler (`bundle check`/`install`/`update`) when `K_JEM_TEMPLATING=true` or `STRUCTUREDMERGE_DEV` is set, not only inside `generator_only`, so unreleased StructuredMerge siblings resolve outside Appraisal generation.

- kettle-jem-template-20261213-001 - `.gitignore` no longer ignores the main `Gemfile.lock`: templating removes legacy `Gemfile.lock`, `/Gemfile.lock`, and `**/Gemfile.lock` rules, because the lockfile must be committed.

- kettle-jem-template-20261213-002 - Direct-sibling Gemfile wiring now covers sibling gems checked out in a directory with a different name (for example the `ruby-openid` gem in `ruby-openid2/`), passing nomono a `subdirs:` map, so the family `*_DEV` variable resolves them locally.

## [1.1.25] - 2026-12-12

- TAG: [v1.1.25][1.1.25t]
- COVERAGE: 97.22% -- 210/216 lines in 7 files
- BRANCH COVERAGE: 87.10% -- 81/93 branches in 7 files
- 27.78% documented

### Added

- kettle-jem-template-20261206-002 - New optional `templates.include` / `templates.exclude` config keys layer durable per-project deviations over the template profile's default entries; both are re-applied on every templating run. Typical use: monorepos that lint at the root can exclude member RuboCop configs (`exclude: [.rubocop, .rubocop.yml, .rubocop_rspec.yml]`) without the profile sync restoring them.

### Changed

- [kc] kettle-jem/template: updated 34 project files since the last release:
  - code and tests (1)
  - dependencies (26)
  - documentation (2)
  - other (2)
  - workflows (3)

- kettle-jem-template-20261206-001 - The modular templating Gemfile now admits `tree_sitter_language_pack` 2.x
  (default requirements `"< 3", ">= 1.16.2"`, was `"~> 1.16", ">= 1.16.2"`), so bundles resolve the TSLP 2.0 alef-generated native binding; TSLP 2.0 requires Ruby >= 3.3, so older Rubies keep resolving 1.x.
- kettle-jem-template-20261207-001 - Documented the changelog and release policy in `AGENTS.md`: user-facing changes require an `## [Unreleased]` entry in `CHANGELOG.md` in the same PR (added via `bundle exec kettle-changelog --add-unreleased-entry`, the only approved method), purely internal changes need no entry, and no release should be proposed or cut when `## [Unreleased]` is empty.
- kettle-jem-template-20261210-003 - Gated `.github/workflows/platforms.yml` pull requests (macOS and Windows) on branch names (`platforms/*`, `macos/*`, `windows/*`, `feature/release*`) or `Release ` PR titles — matching JRuby and TruffleRuby workflows — and documented the branch conventions in `CONTRIBUTING.md`.

### Fixed

- kettle-jem-template-20261207-002 - Direct-sibling dependency blocks in generated `Gemfile`s indent the nomono bootstrap consistently with the enclosing `if` block; previously only its first line inherited indentation and the rest rendered flush-left, producing `Layout/IndentationConsistency` and `Layout/CommentIndentation` findings.

- kettle-jem-template-20261207-003 - Generated `gemfiles/modular/templating.gemfile` aligns the TSLP requirement branch with the project layout style (indented bodies, aligned `else`/`end`, no space inside hash braces).

- kettle-jem-template-20261207-004 - Generated `gemfiles/modular/style_local.gemfile` no longer ends its `local_gem_requirements` hash with a trailing comma (`Style/TrailingCommaInHashLiteral`).

- kettle-jem-template-20261207-005 - Generated `.simplecov` uses `SimpleCov::Configuration.method_defined?(:cover)`, satisfying RuboCop's `Style/ModuleMemberExistenceCheck`.

- kettle-jem-template-20261209-001 - Materialized every Ruby-series bucket and transitive modular gemfile referenced by static modular loaders (`gemfiles/modular/x_std_libs.gemfile`, `gemfiles/modular/rspec.gemfile`, `gemfiles/modular/runtime_heads.gemfile`, etc.), preventing Dependabot `dependency_file_not_found` errors on static `eval_gemfile` scans.

- kettle-jem-template-20261210-001 - Updated `.github/workflows/perf.yml` to pass HEAD's exact version-file Ruby (`steps.baseline.outputs.head_ruby`) to `setup-ruby-flash`, preventing Duel `c.ruby = :version_file` mismatches from floating minor caches or `mise.toml` task lines.

- kettle-jem-template-20261210-002 - Generated env-switched direct-sibling `eval_nomono_gems` wiring into `Appraisal.root.gemfile` (guarded by `!respond_to?(:generator_only)` so Appraisal2 skips it), allowing Bundler updates on `Appraisal.root.gemfile` to resolve unreleased sibling gems when `<FAMILY>_DEV` is set.

- kettle-jem-template-20261212-001 - License links in generated `LICENSE.md` and `README.md` percent-encode spaces in license file names (e.g. `Apache%20Software%20License%202.0.md`); raw spaces made the link target an invalid URI and crashed `rake yard` via `yard-relative_markdown_links`.

- kettle-jem-template-20261212-002 - The generated gemspec packages the RBS signature at `sig/<entrypoint_require>.rbs`, the path kettle-jem writes it to; gems whose name differs from their entrypoint (e.g. `ruby-openid` -> `openid`) no longer silently drop the signature from the package.

## [1.1.24] - 2026-12-06

- TAG: [v1.1.24][1.1.24t]
- COVERAGE: 97.22% -- 210/216 lines in 7 files
- BRANCH COVERAGE: 87.10% -- 81/93 branches in 7 files
- 27.78% documented

### Changed

- [kc] kettle-jem/template: updated 27 project files since the last release:
  - code and tests (1)
  - dependencies (10)
  - other (2)
  - workflows (14)

- kettle-jem-template-20261204-002 - Gated the `AGENTS.md` `autoload` loading
  guidance on Ruby `>= 3.2` (and single-threaded CLIs), recommending eager `require_relative` (`require` on `< 1.9.2`) for multi-threaded `< 3.2` or TruffleRuby libraries.

## [1.1.23] - 2026-12-04

- TAG: [v1.1.23][1.1.23t]
- COVERAGE: 97.22% -- 210/216 lines in 7 files
- BRANCH COVERAGE: 87.10% -- 81/93 branches in 7 files
- 27.78% documented

### Changed

- [kc] kettle-jem/template: updated 12 project files since the last release:
  - code and tests (1)
  - dependencies (9)
  - other (2)

- kettle-jem-template-20261204-001 - Documented the `autoload` library-loading
  convention and the `kettle-jem`-managed `version.rb` `require_relative` exception in `AGENTS.md`.

## [1.1.22] - 2026-12-04

- TAG: [v1.1.22][1.1.22t]
- COVERAGE: 97.22% -- 210/216 lines in 7 files
- BRANCH COVERAGE: 87.10% -- 81/93 branches in 7 files
- 27.78% documented

### Added

- kettle-jem-template-20261025-001 - Duel performance regression guards: the
  Perf workflow compares each pull request, each push to main, and, on a
  schedule, the last release, and `rake duel` compares local changes, with
  the benchmarks in `duel/`.

### Changed

- [kc] kettle-jem/template: updated 19 project files since the last release:
  - code and tests (1)
  - dependencies (10)
  - documentation (1)
  - other (3)
  - workflows (4)

- kettle-jem-template-20261203-007 - Split non-Linux CI lanes (macOS and
  Windows) out of `.github/workflows/current.yml` into `.github/workflows/platforms.yml`
  (with `fail-fast: false`) so macOS runner starvation does not turn the Current MRI badge red.

## [1.1.21] - 2026-12-03

- TAG: [v1.1.21][1.1.21t]
- COVERAGE: 97.22% -- 210/216 lines in 7 files
- BRANCH COVERAGE: 87.10% -- 81/93 branches in 7 files
- 27.78% documented

### Changed

- [kc] kettle-jem/template: updated 16 project files since the last release:
  - code and tests (1)
  - dependencies (8)
  - documentation (3)
  - other (4)

- kettle-jem-template-20261203-002 - Updated `CODE_OF_CONDUCT.md` and README
  badges from Contributor Covenant 2.1 to Contributor Covenant 3.0.
- kettle-jem-template-20261203-004 - Development Gemfiles now pass
  `relative_paths: true` to `nomono` (`>= 1.1.20`) so sibling `Gemfile.lock`
  PATH remotes stay relative and checkout-independent.
- kettle-jem-template-20261203-006 - Trimmed generated `AGENTS.md` to ~4k
  characters by removing duplicate sections, a hardcoded local path, and
  IDE-specific tool names.

### Removed

- kettle-jem-template-20261203-005 - Removed retired Tidelift funding links
  and badges; `SECURITY.md` now directs vulnerability reports to GitHub Private
  Vulnerability Reporting.

## [1.1.20] - 2026-12-02

- TAG: [v1.1.20][1.1.20t]
- COVERAGE: 97.22% -- 210/216 lines in 7 files
- BRANCH COVERAGE: 87.10% -- 81/93 branches in 7 files
- 27.78% documented

### Added

- Opt-in relative local gem paths (relative_paths: true, <PREFIX>_RELATIVE_PATHS, or NOMONO_RELATIVE_PATHS) so Gemfile.lock PATH remotes are stable across checkout locations and machines

### Changed

- [kc] kettle-jem/prepare: updated 12 project files since the last release:
  - configuration (1)
  - dependencies (9)
  - other (2)

- [kc] kettle-jem/template: updated 10 project files since the last release:
  - code and tests (1)
  - dependencies (2)
  - documentation (1)
  - other (2)
  - workflows (4)

## [1.1.19] - 2026-11-27

- TAG: [v1.1.19][1.1.19t]
- COVERAGE: 97.57% -- 201/206 lines in 7 files
- BRANCH COVERAGE: 85.54% -- 71/83 branches in 7 files
- 27.78% documented

### Changed

- [kc] kettle-jem/prepare: updated 17 project files since the last release:
  - dependencies (17)

- [kc] kettle-jem/template: updated 17 project files since the last release:
  - code and tests (2)
  - dependencies (8)
  - other (4)
  - workflows (3)

## [1.1.18] - 2026-11-03

- TAG: [v1.1.18][1.1.18t]
- COVERAGE: 97.57% -- 201/206 lines in 7 files
- BRANCH COVERAGE: 85.54% -- 71/83 branches in 7 files
- 27.78% documented

### Added

- [#34] Support resolving gems from configured relative subdirectories within workspace or vendor roots.

### Security

- Require Addressable 2.9.1 or later and Nokogiri 1.19.5 or later to avoid known vulnerabilities in older dependency releases.

## [1.1.17] - 2026-10-28

- TAG: [v1.1.17][1.1.17t]
- COVERAGE: 97.44% -- 190/195 lines in 7 files
- BRANCH COVERAGE: 84.42% -- 65/77 branches in 7 files
- 27.78% documented

### Changed

- [kc] kettle-jem/prepare: updated 10 project files:
  - configuration (1)
  - dependencies (9)

- [kc] kettle-jem/template: updated 7 project files:
  - code and tests (1)
  - dependencies (2)
  - documentation (1)
  - other (2)
  - workflows (1)

## [1.1.16] - 2026-10-25

- TAG: [v1.1.16][1.1.16t]
- COVERAGE: 97.44% -- 190/195 lines in 7 files
- BRANCH COVERAGE: 84.42% -- 65/77 branches in 7 files
- 27.78% documented

### Changed

- [kc] kettle-jem/prepare: updated 17 project files:
  - dependencies (17)

- [kc] kettle-jem/template: updated 3 project files:
  - code and tests (1)
  - documentation (1)
  - other (1)

## [1.1.15] - 2026-10-24

- TAG: [v1.1.15][1.1.15t]
- COVERAGE: 97.44% -- 190/195 lines in 7 files
- BRANCH COVERAGE: 84.42% -- 65/77 branches in 7 files
- 27.78% documented

### Changed

- [kc] kettle-jem/prepare: updated 10 project files:
  - configuration (1)
  - dependencies (9)

- [kc] kettle-jem/template: updated 17 project files:
  - code and tests (2)
  - dependencies (6)
  - documentation (1)
  - other (1)
  - workflows (7)

## [1.1.14] - 2026-10-19

- TAG: [v1.1.14][1.1.14t]
- COVERAGE: 97.44% -- 190/195 lines in 7 files
- BRANCH COVERAGE: 84.42% -- 65/77 branches in 7 files
- 27.78% documented

### Fixed

- [kc] plugin-scan-bundler41: Detect Bundler 4.1 plugin scans by DSL ancestry and tolerate any plugins-only DSL that drops gem declarations silently, instead of relying solely on gem being undef'd; evaluation no longer crashes when the scan defines gem as a no-op.

## [1.1.13] - 2026-10-19

### Fixed

- [kc] bundler-plugin-scan: Skip eval_nomono_gems when Bundler evaluates the Gemfile through its plugin scan, whose DSL undefines gem and gemspec declarations; reading back the last dependency from that empty list crashed bundle update with NoMethodError.

### Security

## [1.1.12] - 2026-10-19

- TAG: [v1.1.12][1.1.12t]
- COVERAGE: 97.37% -- 185/190 lines in 7 files
- BRANCH COVERAGE: 83.10% -- 59/71 branches in 7 files
- 27.78% documented

## [1.1.11] - 2026-10-19

- TAG: [v1.1.11][1.1.11t]
- COVERAGE: 97.37% -- 185/190 lines in 7 files
- BRANCH COVERAGE: 83.10% -- 59/71 branches in 7 files
- 27.78% documented

### Fixed

- [kc] nomono-fact-requirements: Forward explicit dependency requirements through eval_nomono_gems instead of discarding them before declaring local path dependencies.

- Make eval_nomono_gems intentionally override existing direct dependencies with registered local path sources while intersecting caller and gemspec constraints, preserving dependency conditions and metadata, and supporting either declaration order and repeated calls.

- [kc] shared-local-template-overrides: Regenerate coverage and templating local Gemfiles with the shared Nomono override API instead of obsolete custom merge and inline dependency replacement.

## [1.1.8] - 2026-10-15

- TAG: [v1.1.8][1.1.8t]
- COVERAGE: 97.56% -- 120/123 lines in 7 files
- BRANCH COVERAGE: 86.67% -- 39/45 branches in 7 files
- 25.00% documented

### Changed

- [kc] kettle-jem/prepare: updated 8 project files:
  - configuration (1)
  - dependencies (7)

- [kc] kettle-jem/template: updated 20 project files:
  - code and tests (1)
  - documentation (1)
  - other (1)
  - workflows (17)

## [1.1.7] - 2026-10-10

- TAG: [v1.1.7][1.1.7t]
- COVERAGE: 97.56% -- 120/123 lines in 7 files
- BRANCH COVERAGE: 86.67% -- 39/45 branches in 7 files
- 25.00% documented

### Changed

- [kc] kettle-jem/prepare: updated 10 project files:
  - dependencies (10)

- [kc] kettle-jem/template: updated 6 project files:
  - code and tests (1)
  - dependencies (1)
  - documentation (1)
  - other (2)
  - workflows (1)

## [1.1.6] - 2026-09-28

- TAG: [v1.1.6][1.1.6t]
- COVERAGE: 97.56% -- 120/123 lines in 7 files
- BRANCH COVERAGE: 86.67% -- 39/45 branches in 7 files
- 25.00% documented

### Added

- kettle-jem-template-20260913-001 - Templating now also surfaces a review
  entry in `dependency_conflicts.resolve` when a direct development
  dependency doesn't support one or more of this project's declared
  `engines:` and has no template-managed modular home (e.g. `sqlite3` on
  `jruby`). Review each entry and pick a resolution per the project's own
  engine support needs.

### Changed

- [kc] kettle-jem/prepare: updated 15 project files:
  - dependencies (15)

- [kc] kettle-jem/template: updated 23 project files:
  - code and tests (2)
  - dependencies (2)
  - other (1)
  - workflows (18)

## [1.1.5] - 2026-08-28

- TAG: [v1.1.5][1.1.5t]
- COVERAGE: 97.56% -- 120/123 lines in 7 files
- BRANCH COVERAGE: 86.67% -- 39/45 branches in 7 files
- 25.00% documented

### Changed

- [kc] kettle-jem/prepare: updated 12 project files:
  - configuration (1)
  - dependencies (11)

- [kc] kettle-jem/template: updated 8 project files:
  - code and tests (1)
  - configuration (1)
  - dependencies (1)
  - documentation (2)
  - other (3)

## [1.1.4] - 2026-08-02

- TAG: [v1.1.4][1.1.4t]
- COVERAGE: 97.56% -- 120/123 lines in 7 files
- BRANCH COVERAGE: 86.67% -- 39/45 branches in 7 files
- 25.00% documented

### Fixed

- kettle-jem-template-20260802-001 - Devcontainer JSON files now merge as JSONC,
  preserving comments and trailing commas during template updates.

## [1.1.3] - 2026-08-01

- TAG: [v1.1.3][1.1.3t]
- COVERAGE: 97.56% -- 120/123 lines in 7 files
- BRANCH COVERAGE: 86.67% -- 39/45 branches in 7 files
- 25.00% documented

### Changed

- kettle-jem-template-20260801-001 - Generated README gem dashboard links now
  use ClickGems instead of BestGems.

### Fixed

- kettle-jem-template-20260801-002 - Generated RSpec helpers now normalize
  managed configuration block bindings structurally, preventing mixed block
  parameter names from producing invalid configuration after a merge.
- kettle-jem-template-20260801-003 - Generated project metadata and
  documentation now normalize configured underscore hostnames to valid
  hyphenated hostnames.
- kettle-jem-template-20260801-004 - Generated organization README logos now
  use GitHub's stable organization avatar endpoint instead of assuming a
  matching Galtzo-hosted asset exists.

## [1.1.2] - 2026-07-31

- TAG: [v1.1.2][1.1.2t]
- COVERAGE: 97.56% -- 120/123 lines in 7 files
- BRANCH COVERAGE: 86.67% -- 39/45 branches in 7 files
- 25.00% documented

### Added

### Fixed

- kettle-jem-template-20260728-003 - Generated dep-heads workflows now run
  TruffleRuby jobs with current RubyGems and Bundler, avoiding setup failures
  before the test suite starts.
- kettle-jem-template-20260728-004 - Generated dep-heads workflows now use the
  setup-ruby Bundler install path for direct appraisal Gemfiles, avoiding rv
  lockfile parser failures on Git and path dependencies.
- kettle-jem-template-20260728-005 - VersionGem bootstrap now creates the
  missing canonical version spec when a project only has shim namespace version
  specs.
- kettle-jem-template-20260729-002 - VersionGem bootstrap now preserves
  and templates dedicated `version_gem.rb` entrypoints even when the gemspec
  dependency is intentionally omitted, and generated anonymous-loader specs
  cover both `version.rb` and `version_gem.rb`.
- kettle-jem-template-20260730-001 - Gemspec package file enumeration now runs
  relative to the gemspec directory, so release package contents stay correct
  even when the gemspec is loaded from another working directory.

## [1.1.1] - 2026-07-28

- TAG: [v1.1.1][1.1.1t]
- COVERAGE: 94.31% -- 116/123 lines in 7 files
- BRANCH COVERAGE: 86.67% -- 39/45 branches in 7 files
- 25.00% documented

### Added

- kettle-jem-template-20260726-001 - Projects now include YARD lint
  configuration and documentation dependencies so documentation issues fail
  before generated docs are refreshed.

- kettle-jem-template-20260727-001 - Spec harness documentation now lists the
  RSpec helpers provided by `kettle-test`.

### Changed

- kettle-jem-template-20260725-001 - Release pull request branches beginning
  with `feature/release` now run JRuby and TruffleRuby workflows.
- kettle-jem-template-20260725-002 - Version specs now use `anonymous_loader` to
  cover `version.rb` without redefining constants, or are removed when version
  specs are not managed for the project.

- kettle-jem-template-20260728-001 - Generated Ruby workflows now use clearer
  setup-ruby-flash planning and can prepare appraisal-only jobs without
  installing the main Gemfile bundle.

### Fixed

- kettle-jem-template-20260726-002 - Generated version files now document their
  version namespace and constants, reducing warning-only YARD lint output.

- kettle-jem-template-20260726-003 - Coverage upload steps now treat Coveralls,
  QLTY, and Codecov as optional, so provider outages do not fail CI when local
  coverage thresholds still pass.
- kettle-jem-template-20260728-002 - Generated RuboCop configs now ignore the
  same `gemfiles/vendor/bundle` tree as `.gitignore`, so vendored dependency
  installs are not reported as project lint debt.

## [1.1.0] - 2026-07-22

- TAG: [v1.1.0][1.1.0t]
- COVERAGE: 97.56% -- 120/123 lines in 7 files
- BRANCH COVERAGE: 86.67% -- 39/45 branches in 7 files
- 12.50% documented

### Added

- Added opt-in path alias normalization so local sibling paths can be rewritten
  to a configured canonical spelling before Bundler writes them to lockfiles.

### Changed

- kettle-jem-template-20260716-002 - Generated gemspec manifests now ship fewer
  repository-only files by default to reduce downstream distro packaging churn.

- kettle-jem-template-20260720-002 - Generated development Gemfiles now use the
  released `tree_sitter_language_pack` gem 1.13.3 or newer by default.
- kettle-jem-template-20260720-003 - Generated StructuredMerge Git diff driver
  config now uses the installed `smorg-rb` Ruby driver name.
- kettle-jem-template-20260720-005 - Generated README Support & Community rows
  now include a RubyForum help badge.

### Fixed

- Documented why `nomono` uses an explicit Gemfile loader instead of the
  Bundler plugin DSL or RubyGems plugin autoload hooks, and simplified
  `nomono`'s own local Gemfiles to load the local Bundler integration directly.

- Addressed review feedback by keeping split license detail links pointed at
  the source repository, keeping `tree_sitter_language_pack` in the templating
  dependency path only, and regenerating YARD documentation.

- Local modular Gemfiles now load `nomono/bundler` with the normal Bundler
  require path so RuboCop Gradual style checks pass under appraisal bundles.

## [1.0.8] - 2026-07-13

- TAG: [v1.0.8][1.0.8t]
- COVERAGE: 100.00% -- 89/89 lines in 7 files
- BRANCH COVERAGE: 100.00% -- 28/28 branches in 7 files
- 12.50% documented

## [1.0.7] - 2026-07-01

- TAG: [v1.0.7][1.0.7t]
- COVERAGE: 100.00% -- 88/88 lines in 6 files
- BRANCH COVERAGE: 100.00% -- 28/28 branches in 6 files
- 12.50% documented

### Fixed

- Package configured license files in gem release file lists.

## [1.0.6] - 2026-06-22

- TAG: [v1.0.6][1.0.6t]
- COVERAGE: 99.01% -- 100/101 lines in 6 files
- BRANCH COVERAGE: 96.67% -- 29/30 branches in 6 files
- 8.70% documented

### Fixed

- Removed `version_gem` from nomono's default load path, allowing Gemfiles
  generated by `kettle-jem` to load `nomono/bundler` directly while Bundler is
  still evaluating local sibling-gem overrides.
- Split the runtime and Bundler entry points so `require "nomono"` loads the
  resolver API without mutating `Bundler::Dsl`, while `require "nomono/bundler"`
  remains the explicit Gemfile integration hook.

## [1.0.5] - 2026-06-21

- TAG: [v1.0.5][1.0.5t]
- COVERAGE: 97.73% -- 86/88 lines in 5 files
- BRANCH COVERAGE: 100.00% -- 28/28 branches in 5 files
- 12.50% documented

### Added

- Added support for JRuby 10.1 and TruffleRuby 34.0.

### Changed

- Retemplated project metadata and CI/development automation with `kettle-jem` v7.0.0.

### Fixed

- Corrected OpenCollective funding metadata to use the `kettle-dev` collective.
- Updated the default local workspace root from `$HOME/src/kettle-dev` to
  `$HOME/src/my`.

## [1.0.4] - 2026-06-14

- TAG: [v1.0.4][1.0.4t]
- COVERAGE: 100.00% -- 86/86 lines in 4 files
- BRANCH COVERAGE: 100.00% -- 28/28 branches in 4 files
- 12.50% documented

### Changed

- Retemplated with the current kettle-jem template set, refreshing generated
  README metadata, the templating dependency floor, and the development lockfile.

### Fixed

- Removed a duplicate RBS `Nomono::VERSION` declaration and strengthened the
  style workflow RBS check to load the signature environment.

## [1.0.3] - 2026-06-10

- TAG: [v1.0.3][1.0.3t]
- COVERAGE: 100.00% -- 86/86 lines in 4 files
- BRANCH COVERAGE: 100.00% -- 28/28 branches in 4 files
- 12.50% documented

### Changed

- Development tooling now resolves `kettle-dev` 2.2.3, `kettle-test` 2.0.5,
  `kettle-soup-cover` 2.0.2, and `yard-fence` 0.9.3 or newer.

### Fixed

- Updated generated project metadata links to use the migrated `kettle-dev`
  GitHub organization.

- Corrected misspelled contact metadata to use `galtzo.com`.

## [1.0.2] - 2026-05-31

- TAG: [v1.0.2][1.0.2t]
- COVERAGE: 100.00% -- 86/86 lines in 4 files
- BRANCH COVERAGE: 100.00% -- 28/28 branches in 4 files
- 12.50% documented

### Added

- Added StructuredMerge git diff driver configuration and the incident response
  plan from the current kettle-jem template.

### Changed

- Retemplated with the current kettle-jem template set, including the
  `.structuredmerge/kettle-jem.yml` config migration, README logo and
  templating attribution refresh, current modular Gemfile dependencies, and the
  `kettle-dev` 2.0.6 development dependency floor.

### Fixed

- Fixed generated documentation URLs that incorrectly pointed at a monorepo
  `gems/nomono` path.
- Made the debug-output resolver spec tolerant of Ruby implementation
  differences in `Hash#inspect` spacing.

## [1.0.1] - 2026-05-27

- TAG: [v1.0.1][1.0.1t]
- COVERAGE: 100.00% -- 86/86 lines in 4 files
- BRANCH COVERAGE: 100.00% -- 28/28 branches in 4 files
- 12.50% documented

### Added

- Improved documentation of ENV variables and overrides in README.md

### Changed

- Retemplated with the current kettle-jem template set.

### Fixed

- (dev) Updated the development dependency floor to `kettle-dev` 2.0.1 so the
  templated `yard` rake task installs the expected yard-timekeeper cleanup.
- (dev) Routed `bin/yard` through `bin/rake yard` so direct documentation runs use the
  same rake-installed documentation plugin hooks.
- (dev) Restored templated Rake task loading so `bin/rake` runs the expected
  development task set instead of only the default stub.
- (dev) Restored full line and branch coverage for the public resolver and installer
  behavior.

## [1.0.0] - 2026-03-26

- TAG: [v1.0.0][1.0.0t]
- 12.50% documented

[Unreleased]: https://github.com/kettle-dev/nomono/compare/v1.1.28...HEAD
[1.1.28]: https://github.com/kettle-dev/nomono/compare/v1.1.27...v1.1.28
[1.1.28t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.28
[1.1.27]: https://github.com/kettle-dev/nomono/compare/v1.1.26...v1.1.27
[1.1.27t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.27
[1.1.26]: https://github.com/kettle-dev/nomono/compare/v1.1.25...v1.1.26
[1.1.26t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.26
[1.1.25]: https://github.com/kettle-dev/nomono/compare/v1.1.24...v1.1.25
[1.1.25t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.25
[1.1.24]: https://github.com/kettle-dev/nomono/compare/v1.1.23...v1.1.24
[1.1.24t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.24
[1.1.23]: https://github.com/kettle-dev/nomono/compare/v1.1.22...v1.1.23
[1.1.23t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.23
[1.1.22]: https://github.com/kettle-dev/nomono/compare/v1.1.21...v1.1.22
[1.1.22t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.22
[1.1.21]: https://github.com/kettle-dev/nomono/compare/v1.1.20...v1.1.21
[1.1.21t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.21
[1.1.20]: https://github.com/kettle-dev/nomono/compare/v1.1.19...v1.1.20
[1.1.20t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.20
[1.1.19]: https://github.com/kettle-dev/nomono/compare/v1.1.18...v1.1.19
[1.1.19t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.19
[1.1.18]: https://github.com/kettle-dev/nomono/compare/v1.1.17...v1.1.18
[1.1.18t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.18
[1.1.17]: https://github.com/kettle-dev/nomono/compare/v1.1.16...v1.1.17
[1.1.17t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.17
[1.1.16]: https://github.com/kettle-dev/nomono/compare/v1.1.15...v1.1.16
[1.1.16t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.16
[1.1.15]: https://github.com/kettle-dev/nomono/compare/v1.1.14...v1.1.15
[1.1.15t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.15
[1.1.14]: https://github.com/kettle-dev/nomono/compare/v1.1.13...v1.1.14
[1.1.14t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.14
[1.1.12]: https://github.com/kettle-dev/nomono/compare/v1.1.11...v1.1.12
[1.1.12t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.12
[1.1.11]: https://github.com/kettle-dev/nomono/compare/v1.1.8...v1.1.11
[1.1.11t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.11
[1.1.8]: https://github.com/kettle-dev/nomono/compare/v1.1.7...v1.1.8
[1.1.8t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.8
[1.1.7]: https://github.com/kettle-dev/nomono/compare/v1.1.6...v1.1.7
[1.1.7t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.7
[1.1.6]: https://github.com/kettle-dev/nomono/compare/v1.1.5...v1.1.6
[1.1.6t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.6
[1.1.5]: https://github.com/kettle-dev/nomono/compare/v1.1.4...v1.1.5
[1.1.5t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.5
[1.1.4]: https://github.com/kettle-dev/nomono/compare/v1.1.3...v1.1.4
[1.1.4t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.4
[1.1.3]: https://github.com/kettle-dev/nomono/compare/v1.1.2...v1.1.3
[1.1.3t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.3
[1.1.2]: https://github.com/kettle-dev/nomono/compare/v1.1.1...v1.1.2
[1.1.2t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.2
[1.1.1]: https://github.com/kettle-dev/nomono/compare/v1.1.0...v1.1.1
[1.1.1t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.1
[1.1.0]: https://github.com/kettle-dev/nomono/compare/v1.0.9...v1.1.0
[1.1.0t]: https://github.com/kettle-dev/nomono/releases/tag/v1.1.0
[1.0.9]: https://github.com/kettle-dev/nomono/compare/v1.0.8...v1.0.9
[1.0.9t]: https://github.com/kettle-dev/nomono/releases/tag/v1.0.9
[1.0.8]: https://github.com/kettle-dev/nomono/compare/v1.0.7...v1.0.8
[1.0.8t]: https://github.com/kettle-dev/nomono/releases/tag/v1.0.8
[1.0.7]: https://github.com/kettle-dev/nomono/compare/v1.0.6...v1.0.7
[1.0.7t]: https://github.com/kettle-dev/nomono/releases/tag/v1.0.7
[1.0.6]: https://github.com/kettle-dev/nomono/compare/v1.0.5...v1.0.6
[1.0.6t]: https://github.com/kettle-dev/nomono/releases/tag/v1.0.6
[1.0.5]: https://github.com/kettle-dev/nomono/compare/v1.0.4...v1.0.5
[1.0.5t]: https://github.com/kettle-dev/nomono/releases/tag/v1.0.5
[1.0.4]: https://github.com/kettle-dev/nomono/compare/v1.0.3...v1.0.4
[1.0.4t]: https://github.com/kettle-dev/nomono/releases/tag/v1.0.4
[1.0.3]: https://github.com/kettle-dev/nomono/compare/v1.0.2...v1.0.3
[1.0.3t]: https://github.com/kettle-dev/nomono/releases/tag/v1.0.3
[1.0.2]: https://github.com/kettle-dev/nomono/compare/v1.0.1...v1.0.2
[1.0.2t]: https://github.com/kettle-dev/nomono/releases/tag/v1.0.2
[1.0.1]: https://github.com/kettle-dev/nomono/compare/v1.0.0...v1.0.1
[1.0.1t]: https://github.com/kettle-dev/nomono/releases/tag/v1.0.1
[1.0.0]: https://github.com/kettle-dev/nomono/compare/3080fe8ceff657265445e8b4936aa2a90faa37f9...v1.0.0
[1.0.0t]: https://github.com/kettle-dev/nomono/tags/v1.0.0
