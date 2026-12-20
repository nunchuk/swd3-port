# AGENTS.md

Single source of truth for AI collaboration rules in this repository. Read by
Codex and generic agents directly, by Claude Code via `CLAUDE.md` (`@AGENTS.md`),
and by Kiro natively (plus `.kiro/agents/*.json` resources). These instructions
override default behavior. Put shared rules here; tool-specific additions go in
the tool's own entry file.

## Project

A showcase of what the nx-silicon build of 軒轅劍參 雲和山的彼端 (Xuan Yuan Sword: Mists Beyond the Mountains,
Switch 4.0.6) changes in the game, and its fan site 軒轅劍參粉絲站: `README.md` and its pictures in `media/`, and the
website in `site/`, nothing else. Never add game files, packages (DMG, IPA), code or the full corrections table: they
are the game's own data. Pictures in `media/` are downscaled comparison screenshots or figures derived from the game,
and the Steam store header, each listed in `media/SOURCES.tsv` with what it shows and where it comes from; game text
appears only as short quoted fragments.

- Text is English; Chinese words are Traditional Chinese. The exception is the website in `site/`: plain HTML and
  CSS with no build step, its pages in Traditional Chinese only, the build's parts translated from the README. Its
  pictures (official art, store screenshots, the developers' 1999 pictures, and Traditional Chinese screenshots
  captured from the build and the unmodified Switch release) are downscaled and shown without source captions (the
  owner's choice).
- The site's 下載 page lists the build as rich4-port's does, with a link to a release that is not published, so
  nothing downloads (the owner's choice); no package is ever added. The site links to no other website but this
  repository and loads nothing from other sites: no scripts, analytics or tracking (each page's
  Content-Security-Policy enforces it).
- `.github/workflows/pages.yml` publishes the website to https://swd3.201284.xyz on each push to `main` or when run
  by hand: `site/`'s files at the root, `media/` beside them, and nothing else.
- Commits use `nunchuk <16042528+nunchuk@users.noreply.github.com>` (set in this clone's `.git/config`).

## Working principles (from Andrej Karpathy's notes on common LLM coding mistakes)

Source: https://github.com/multica-ai/andrej-karpathy-skills

1. **Think Before Coding** — don't assume, don't hide confusion, surface tradeoffs.
2. **Simplicity First** — the minimum code that solves the problem; nothing speculative.
3. **Surgical Changes** — touch only what you must; clean up only your own mess.
4. **Goal-Driven Execution** — define success criteria, loop until verified.

## Language

- **All code comments, documentation, and CLI output are in English.** (Conversation
  with the user may be in another language; this rule is about the codebase only.)

## Doc & style discipline

- Do not create README/guide/summary files or add emojis unless explicitly requested.

## Change log

- **Every change updates `CHANGELOG.md` in the same commit.** Follow the existing
  `## [x.y.z] - YYYY-MM-DD` + `### Added / Changed / Fixed` format.
- Work that is not part of a release goes under `[Unreleased]`. Do not consume a
  version number ahead of an actual release.
- Record **why**, not just what — especially for a fix. A one-line "fixed X" is
  useless six months later; the diagnosis is the valuable part. Include the
  evidence that identified the root cause (measured numbers, exact error text)
  when there is one, since that is what makes a regression recognisable.

## Git conventions

### Conventional Commits

Format: `<type>: <subject>`, with a body explaining "why / what" when useful.

- Common types: `feat`, `fix`, `docs`, `refactor`, `chore`
- Subject in English, imperative mood, concise; the optional body covers motivation
  and scope
- Examples:

  ```
  docs: add README and repository scaffolding
  feat: add CLI entry point for batch export
  fix: pin arm64 slice so native wheels load
  ```

### Atomic commits

Group by logic — one commit does one kind of change (e.g. docs / core config /
scripts separately). Do not mix unrelated changes into one commit.

### Linear history

Use rebase when integrating upstream changes (`git config pull.rebase true`) to
avoid pointless merge commits.

### Commit timing and safety

- **Only commit / push when the user explicitly asks.** Never commit or push on
  your own initiative.
- **Never force-push** over remote history (unless the user explicitly asks and
  understands the consequences).
- Never commit secrets. `.env` is gitignored — verify with `git status` before
  every commit that it is not staged.
- Pre-push self-check: `git status` clean, `git log --oneline` sensibly grouped.
