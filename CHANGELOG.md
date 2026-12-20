# Changelog

All notable changes to this project are documented here, following the
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) style.

## [Unreleased]

### Added

- `site/`: the fan site 軒轅劍參粉絲站 for swd3.201284.xyz, like rich4-port's and pal1-port's: seven pages in the
  nav (首頁, 下載, 故事, 人物, 玩法, 版本, 關於本作) and the 全文校對 subpage, in Traditional Chinese, plain HTML and one
  stylesheet, with no scripts, analytics or anything from other sites (each page's Content-Security-Policy enforces
  it). Why: the owner wants a fan site for the game itself, which also stresses that the Switch release is the same
  remaster as Steam's, so the problems Steam players complain about are the ones this build fixes.
  - The look is new, not the sister sites' Windows 98 one: rice paper and an old map, ink, indigo and vermilion,
    misty ridges for the title's 雲和山, a seal for 粉絲站 and 楷書 headings, from the key art (the owner asked to see
    an ink-wash style, and kept it). The pages keep pal1's markup and class names, so pal1's look can replace
    `site.css` alone.
  - 下載 is rich4's download dialog (file name, size, SHA-256 of the 2026-12-19 build `286d9845`, and its install
    steps from the DMG's own README), with a button to this repository's latest release, which does not exist, so
    nothing downloads (the owner's choice, as rich4's draft release). The page also holds everything about the
    build: what it is, the Mac keys, the Steam comparison and every before/after picture.
  - 下載's comparisons and the 全文校對 subpage were first this README translated sentence by sentence, with a script
    checking that every number and line id on them is in the README, then condensed (see Changed). The other pages were written from the game's own 1999
    text and disc documents (as transcribed by the 天幻網 fan site), zh.wikipedia, the Steam store and its
    announcements, Nintendo's and Microsoft's store pages, Softstar's pages in the Internet Archive and the press of
    the time, and then fact-checked against them (17 corrections, among them spoilers outside the folded blocks and
    the heroine-naming date).
  - The home page plays the owner's 26.6 s silent recording of the build on a Mac (1280x720, H.264, 5.4 MB), as
    rich4's does; its page alone allows `media-src 'self'`.
  - 版本 sets the 1999 original (the screenshots of Steam's free 1999 DVD version), the 2023 remaster and this build
    side by side: the start screen, a dialogue, the battle commands and the status page.
  - Pictures of the game are in Traditional Chinese throughout, at the owner's request, which retired the Steam
    store's English screenshots. The remaster and the build were captured at the same frames of one scripted route
    (the opening in Venice, the first battle, every menu page): the build from the 2026-12-19 DMG, the remaster from
    a copy with its mods removed, both run headless through nxnative's `DM_CTL` and `DM_NVN_SHOT` under a separate
    home folder, so the owner's saves were never touched. The battles were then shot again from a copy of the
    owner's save in the Venice sewer (the owner's report): in the opening's first battle the game itself puts 賽特
    on the left, while in every other battle the party stands on the right; the owner's save files hashed the same
    before and after.
  - Official art, downscaled and shown without source captions (the owner's choice): the eShop key art (the home
    page banner, at 800 px, and the link preview), the vertical cover, portraits cropped from both, the 1999 disc's
    character portraits, the developers' 1999 diary pictures (Damascus, 長安, character and monster designs, the
    cover sketch, the capture of a monster in the 煉妖壺), the 1999 item and monster cards, and remaster screenshots
    from the Nintendo Hong Kong, Steam and Microsoft stores with Chinese or no text. The favicon is the app icon.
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
- `.github/workflows/pages.yml`: publishes `site/` with `media/` beside it to GitHub Pages on each push to `main` or
  by hand, as rich4-port's does, and refuses to deploy unless the repository's Pages custom domain is
  swd3.201284.xyz, so nothing lands on the account's default address. `_site/` and `._*` are gitignored.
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
- `site/`: the text is about a quarter shorter (32,300 to 23,900 visible characters), at the owner's request after
  two reviews found it wordy, the build's part most: about 10,400 characters, four to five times the sister sites',
  much of it the README's engineering detail translated. Each fact now has one place (the same-remaster argument and
  the Steam review counts on 下載 and 版本, the 1,556 corrections on 校對), the engineering detail is left to this
  README, and the game pages lost repeated source names and notes that restated their pictures. The reviews also found
  what a shorter text must not lose, now on the pages: 下載 says the full-text proofreading was done by AI, and gives
  the 604 corrections in Traditional Chinese next to the 1,556, since 944 are in Simplified; no heading says the
  problems are fixed, since 355 findings are deferred. Two errors were fixed: 玩法 named the battle commands as a fan
  site does (法術, 絕技), not as the game shows them (奇術, 絕招), and 人物 pointed to a level-up picture that is no
  longer the first battle's.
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
