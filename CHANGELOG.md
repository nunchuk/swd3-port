# Changelog

All notable changes to this project are documented here, following the
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) style.

## [Unreleased]

### Added

- `README.md`, section "The same remaster as on Steam": Steam's own modding manual says the remaster is the 1999
  source reworked for several platforms and names the files the build changes (`script_index.ssmod`,
  `Resource\fontType_index.ext`), and a table of three Steam complaints this build fixes. Why: Steam's reviews are
  where most players meet the remaster's problems. Counted by reading all 1,377 reviews on the game's Steam community
  pages (215 not recommended, 1,162 recommended): 13 say the characters move too fast or jerkily, 13 that the text is
  too small, 17 complain of typos, missing characters or punctuation (35 reviews in all, 29 of them from July and
  August 2023). None mentions the crackle at the end of a
  battle, so neither the README nor the site says Steam players heard it; the owner heard it, and the recordings
  found it in one of the game's own sound effects. The reviews API redirects to the store's home page from this network, so the
  community pages were read instead.
- `README.md`: the Steam header as its banner, the website's address, and a section "On a Mac" (no settings window,
  Traditional Chinese, the Steam remaster's keys, two Joy-Cons as one controller), which the build gained on
  2026-12-17. `media/steam-header.jpg` is listed in `SOURCES.tsv`.
- `README.md`: the showcase of the nx-silicon changes to 軒轅劍參 雲和山的彼端 (Switch 4.0.6): text 1.35 times larger,
  portrait lines inside their background, 30 fps, the end-of-battle crackle, the game's own typos, the full-text
  proofreading (method, numbers, 29 short examples), the network features switched off, and how each was checked.
  It replaces the template's README. Why: the owner wants the improvements shown in public, with no download (a
  build carries the game's own data).
- `media/`: 8 downscaled comparisons and figures (original above or left, nx-silicon below or right), and
  `SOURCES.tsv`, which names each one's source run and sha256, so every picture can be traced.
- Initial template scaffolding: `AGENTS.md` as the single rule source, `CLAUDE.md`
  importing it, and a Kiro agent loading it as a resource.
- `README.md` explaining the layout and how each tool loads `AGENTS.md`, since a
  template repo's landing page is the only place users learn how to adopt it.

### Changed

- `AGENTS.md`: the Project section says what this repository is and what may never go in it. The Python
  conventions section is removed, because the repository holds no code. It now also covers the website: its rules
  (Traditional Chinese, no build step, a 下載 page whose release link downloads nothing, no outside links or loads), its art, the Pages workflow and the
  commit identity.
- `README.md`, the crackle at the end of a battle: rewritten for the build's new fix, and the volume change is gone.
  Why: with every gain halved (the earlier build) the owner still heard the crackle. The mix no longer reached full
  scale, so the crackle was not the sum: re-reading the recordings found one-sample dropouts to about zero inside one
  of the game's own sound effects, once every 50 samples for about 10 ms (a 960 Hz click), with the effects alone and
  at any volume, never with the music alone. The build now fills each dropout with its neighbours' mean (445 of 445
  filled offline; 72 in a 13 s recording of the first battle's end; a music-only recording unchanged). The clipping
  inside the victory, level-up and strong-attack effects stays: the PC original of 2000 has the same samples bit for
  bit. `media/audio-declick.png` (one burst, before and after) replaces `media/audio-battle-end.png`, in
  `SOURCES.tsv` too; the sliders-at-10 advice for old saves is dropped with the change it was for.
- `README.md`, new section "The PC original's music": the build plays the PC original's own files for the 70 of the
  remaster's 89 tracks that are the same recording. Why: the remaster re-encoded them at 22,050 Hz, 17 in mono, at
  levels up to 14 dB off, its files over full scale in 25 of them (33,318 samples). The four tracks that are other
  versions stay the remaster's until the owner has compared them; the website's 下載 page plays the first 10 seconds
  of two of them in both versions (cut from the files without re-encoding, so each keeps its own encoding).
- `README.md`: "the fixed blue box" is now "the fixed background": a portrait's background takes the scene's colour
  (dark red in `media/text-portrait.jpg`).
