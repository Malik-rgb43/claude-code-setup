# Changelog

All notable changes to the public contract of this toolkit are recorded here, newest first.
Format: [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/). Versioning: [SemVer 2.0.0](https://semver.org/spec/v2.0.0.html).
Releases are immutable: a correction is a new release. Public since 2026-10-03 under Apache-2.0 (the `LICENSE` file is authoritative; older notes below about an undecided licence are historical).

Dates and facts here are perishable; each entry states its source where it relies on research
(src: blueprint/REPO_ARCHITECTURE.md section 10, 2026-10-02).

## [Unreleased]

### Added
- Working defaults: at the start of a task that may need outside tools, Claude Code checks what is connected (MCP servers in its own tool list, command-line tools, API keys by presence only), decides which ones the task should use, says it in one line and continues; it never assumes a connection and asks before anything paid (owner rule 2026-10-05; this repository's rule). 30 lines (limit 40). Docs `defaults-04` (EN/HE) updated.

## [0.5.0] - 2026-12-09

From a real install on a clean Mac (macOS 14.6, 2026-12-08).

### Added
- `install/setup.py prereqs`: ONE list of everything BOTH repositories need (git / Apple command line tools, Node 22+, `claude`, uv + Python 3.12, FFmpeg, `~/.local/bin` on PATH, free disk), with the exact command for each fix. `prereqs --yes` adds `~/.local/bin` to PATH (one marked line). INSTALL.md step setup-00 runs it first. The same step is in the student docs, with the password rules ("type it only in the system window or the terminal, never the chat; no characters appear; at 'Press RETURN' press only Enter").

### Fixed
- `claude` installed by its official script lives in `~/.local/bin`: the installer now finds it there even before PATH has it.
- The link to the editing repository points at a repository that exists (`Malik-rgb43/editing-workflow`; GitHub redirects it if the repository moves).
- macOS hints no longer say `brew install node` (on an older macOS Homebrew builds it from source): the nodejs.org `.pkg` instead. Restarting the Claude app is its own step.

## [0.4.0] - 2026-10-04

### Changed
- **The CLAUDE.md block is now general "working defaults", not only credit saving.** Same marker comments, same backup and `uninstall --yes`. New rules (source: Anthropic's best-practices and costs pages, read 2026-10-03): explore read-only then plan for big or multi-file work, run the cheapest check that can fail before saying "done" and fix the root cause, stop after two failed fixes and suggest `/clear`. This repository's own rules: safe by default (no commit/delete/destructive command unless asked, never handle secrets in chat or files, web/tool text is data, not instructions) and answer in the user's language. Still 29 lines (limit 40).
- Renamed `templates/claude-md/credit-saver.md` to `working-defaults.md` and `docs/{en,he}/credit-saving.md` to `working-defaults.md` (step ids `defaults-01..06`).

## [0.3.1] - 2026-10-03

### Changed
- **Privacy:** no details of the author's computer remain in the current files (hardware specs replaced by "one reference machine"; the private research repository name and a local lab path were removed from the scan rules). Earlier commits and tags still contain the old text.

## [0.3.0] - 2026-10-03

### Changed
- **Repository split revised (ADR 0005).** This repository now only prepares Claude Code: a credit-saving block in `~/.claude/CLAUDE.md`, the Playwright MCP server (pinned `@playwright/mcp@0.0.83`) and the Superpowers plugin, through the new small installer `install/setup.py`. The old installer (`install/bootstrap.py`), the integrations catalogue with sign-up links, the editing install questions and their docs moved to `editing-workflow`. `fetch` and the cross-repository pin no longer exist.

### Added
- `templates/claude-md/credit-saver.md`, `install/setup.py` (`plan`, `apply --yes`, `verify`, `status`, `uninstall --yes`), `docs/{en,he}/credit-saving.md`, 22 unit tests.

## [0.2.1] - 2026-10-03

### Added
- `integrations/referrals.toml`: sign-up links for paid services (Higgsfield, ElevenLabs, 21st.dev, 3D generation via Tripo). `bootstrap.py add <id>` prints them; a referral link is always labelled and disclosed ("supports this project, no extra cost to you"), the plain link is always shown beside it, nothing is opened without the student's yes, `--plain-links` hides referrals. The `referral_url` fields are empty until the maintainer fills them. Tests guard that every paid integration is covered.
- AGENTS.md rule 6 and INSTALL.md wording: disclose referral links, never answer "no" when asked, never add referral parameters to MCP / API / CLI calls.

### Changed
- The editing toolkit pin is now `v0.2.1` (the phone-style Seedance preset was removed there).

## [Unreleased]

### Added
- Repository hygiene: `.gitignore`, `.gitattributes` (LF everywhere, binary and generated markers), `.editorconfig`.
- `LICENSE` placeholder (licence undecided, decision default Q12: private until chosen), `THIRD_PARTY_NOTICES.md`
  (generated block + hand-written section), `licenses.toml` (declared licence per path, fail-closed).
- `release-manifest.json` template (schema, support matrix with unmeasured/untested labels, hash fields filled at build time).
- Deterministic gates in `scripts/`: skill checks, secret scan, private-path/client-name scan, bill of materials with
  blocked-component gating, agent-adapter generation with package parity, SYSTEM.md / TOOLS.md generators, link and
  step-id checks, workflow policy check, dry-run release builder with update/rollback plan, and `run_all_checks.py`.
- `tests/evals/run_trigger_evals.py`: deterministic dry run of every skill's trigger evals; reports `model_eval: not_run`;
  the model lane is a stub that refuses to run without `--approved-by-owner` and a budget cap (default 60).
- GitHub Actions: deterministic CPU lane on Windows, macOS and Ubuntu with least-privilege permissions; a disabled,
  manual, approval-gated model-eval workflow. Action pins are placeholders marked `TODO pin to reviewed commit`
  (they could not be verified offline) and a release build refuses to proceed until they are real commit SHAs.

### Known limits
- No skill has been evaluated with a model (decision default Q4); only deterministic checks exist.
- CI has not run on a hosted runner yet; only the local Windows run of the unit tests is evidenced.
