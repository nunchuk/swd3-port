<p align="center">
  <img src="media/steam-header.jpg" alt="軒轅劍參 雲和山的彼端" width="460">
</p>

# 軒轅劍參 雲和山的彼端, improved for Mac

What a native Mac build of the Switch remaster of *軒轅劍參 雲和山的彼端* (Xuan Yuan Sword: Mists Beyond the
Mountains, version 4.0.6) changes in the game itself, and how each change was checked.

The build is made with [nx-silicon](#how-it-is-built), from the owner's own copy of the game. The game runs as native
Apple silicon code, and the changes below fix problems of the game's own, chosen one by one by the owner.

**There is no download.** A build carries the game's own data, so it is never shared. This repository holds this page
and its pictures, and the fan site: no game files, no packages and no code.

Website: [swd3.201284.xyz](https://swd3.201284.xyz)

## At a glance

| Change | Why |
| --- | --- |
| [Text 1.35 times larger](#larger-text), boxes widened to match | The remaster's text is small |
| [Portrait lines wrap inside their background](#portrait-lines) | Larger text must still fit the fixed background |
| [30 fps](#30-fps) | At 60 fps the characters run visibly too fast |
| [The crackle at the end of a battle filled](#the-crackle-at-the-end-of-a-battle) | One of the game's own sound effects drops out |
| [The PC original's music](#the-pc-originals-music) | The remaster re-encoded it at half the sample rate, 17 tracks in mono |
| [The game's own typos fixed](#the-games-own-typos) | A word shown cut short led to a full proofreading |
| [1,556 text corrections](#full-text-proofreading) | Every line read again against its three translations |
| [No network features](#no-network-features) | Nothing goes online |

## The same remaster as on Steam

The Switch release is the same remaster as the Steam version of 2023. Steam's own
[modding manual](https://github.com/aabby/SWD3/wiki/%E8%BB%92%E8%BD%85%E5%8A%8D%E5%8F%83Steam%E5%B7%A5%E4%BD%9C%E5%9D%8A%E6%89%8B%E5%86%8A)
says the remaster is the 1999 game's source code, reworked to run on several platforms in widescreen, and names its
files: the scripts and texts in `script_index.ssmod`, the fonts in `Resource\fontType_index.ext`. These are the files
the build changes in the Switch release, whose keyboard keys are the Steam version's too.

So three problems that Steam's reviews raise are the Switch release's too, and this build fixes them:

| Steam reviews say | Reviews | This build |
| --- | --- | --- |
| The characters move too fast or jerkily | 13 | [30 fps](#30-fps) |
| The text is too small | 13 | [Text 1.35 times larger](#larger-text) |
| The text has typos, missing characters or missing punctuation | 17 | [The game's own typos](#the-games-own-typos) and [1,556 corrections](#full-text-proofreading) |

Counted by reading all 1,377 reviews on the game's Steam community pages in December 2026 (215 not recommended,
1,162 recommended); 29 of the 35 reviews that raise these were written in July and August 2023, just after the
release. Steam's last update of the game was on
4 September 2023, and none of its announcements mentions the frame rate, the text size or typos. No review mentions
the crackle at the end of a battle: the owner heard it on the Mac, and the recordings
[below](#the-crackle-at-the-end-of-a-battle) find it in one of the game's own sound effects.

## Larger text

All text is drawn 1.35 times larger, in the game's own font (Noto). The game uses four font sizes, and dialogue and
battle share two of them, so one factor applies to all. Every dialogue box is widened by the same factor, so a line
breaks where it did before.

**Dialogue**

<img src="media/text-dialogue.jpg" alt="A dialogue in the tavern: original above, nx-silicon below" width="100%">

**Menus**

<img src="media/text-menu.jpg" alt="The item menu: original above, nx-silicon below" width="70%">

**Battle**

<img src="media/text-battle.jpg" alt="The victory box and the level-up panel of the first battle: original left, nx-silicon right" width="100%">

The pictures are frames of the same scripted play in both builds (Traditional Chinese).

## Portrait lines

In a dialogue with a portrait, the scripts draw a translucent background of fixed width and print the text inside
it. Widening the background would cover a portrait on the right, so the text keeps its width and wraps earlier:

<img src="media/text-portrait.jpg" alt="A portrait line: original above, nx-silicon below" width="100%">

At 1.35 a line holds about 23 full-width characters instead of 32. Every portrait page in the game still fits the
background's four lines: 245, 1,075, 792 and 93 pages take one to four lines.

This picture is a test scene: the game's own portrait statements are copied into the opening scene so the two builds
can be compared at the same moment. The nx-silicon side also shows a proofreading fix, a missing full stop.

## 30 fps

At 60 fps the characters run visibly too fast, as Steam reviews of the remaster say, and the game has no setting
for it. The build presents every second display frame: 300 presents in 600 display ticks, in a window and in full
screen. At 30 fps the owner finds the running speed right.

## The crackle at the end of a battle

At the end of a battle the sound crackles; the owner hears similar pops in other players' videos of the Steam
version. An earlier build halved the game's volume, which took every full-scale sample out of the mix, and the crackle
stayed: it is in one of the game's own sound effects. There the sound drops to about zero for a single sample, once
every 50 samples, for about 10 ms at a time: a click at 960 Hz, at every battle's end. It is there with the sound
effects alone and at any volume, and not with the music alone.

<img src="media/audio-declick.png" alt="15 ms of sound at the end of the first battle: 11 one-sample dropouts without the fill, none in nx-silicon" width="100%">

The build fills each one-sample dropout with the mean of its two neighbours, in the sound the game hands the system,
which delays the sound by two samples (0.04 ms). Every other sample stays as it is.

| Check | Result |
| --- | --- |
| A 13 s recording of the end of the first battle | 72 dropouts filled, 22 of them in its loudest second |
| The dropouts listed in the recordings | 445 of 445 filled |
| A recording of the music alone | No sample changed |

Some of the game's sound effects also clip inside their own files: 勝利音樂 and 升級音樂 (the victory and level-up
music), 賽特勝利 and the two 強攻擊. The PC original of 2000 has the same samples, bit for bit, so the build leaves them
as they are.

## The PC original's music

The remaster re-encoded the original's music at 22,050 Hz, which drops everything above 11 kHz, made 17 tracks mono,
and set levels up to 14 dB away from the original's; in the 70 tracks that are the same recording as the original's,
its files go over full scale in 25, 33,318 samples in all. The build plays the PC original's own files for those 70
instead (the DVD update 1.03 of 2000, from the owner's copy), byte for byte: 44.1 kHz, in stereo, at the original's
levels. They go over full scale too, in 36 tracks (10,228 samples), as the original always did.

| The remaster's 89 tracks | Tracks | In the build |
| --- | --- | --- |
| The same recording as the PC original | 70 | The PC original's file |
| Another version: Map_Eu06 (another piece), Map_Ca04 (another recording), Map_Ar05 (another mix), Map_Ar09 (about 22 s added) | 4 | The remaster's, until the owner has compared them |
| Silence in both (Empty, Story_50) | 2 | The remaster's |
| New in the remaster (China_01 to China_11, Story_10, Story_28) | 13 | The remaster's |

The [website's download page](https://swd3.201284.xyz/download.html#music) plays the first 10 seconds of Map_Ca04 and
Map_Ar09 in both versions.

## The game's own typos

The owner saw a line in which 丈夫 (husband) was cut to 丈. It is not a drawing fault: the game's own text lacks
the second character, in Traditional and in Simplified Chinese (the Japanese and English lines are complete).

<img src="media/fix-ess3119.jpg" alt="Line ESS3119: 丈？ in the original, 丈夫？ in nx-silicon" width="70%">

That led to the [full-text proofreading](#full-text-proofreading). One of its corrections, line ESS480, which lacked
有:

<img src="media/fix-ess480.jpg" alt="Line ESS480: the missing 有 restored" width="70%">

Both are test scenes. These lines come late in the story, so the game's own line is printed in the opening scene,
with the printer and box size its own scene uses.

## Full-text proofreading

The remaster's texts carry hundreds of slips of their own. After the line above, every line of the game was read
again, and 1,556 corrections in 888 lines were applied.

### Method

- **One aligned corpus.** The game ships its texts in four languages: Traditional Chinese, Simplified Chinese,
  Japanese and English. Each line was put beside its three translations by line id, 13,053 rows in all: dialogue
  and narration, character names, item and skill text, battle messages, and menu and system strings.
- **24 readers.** The corpus was cut into 24 chunks, each read by its own AI agent. A suspected slip counts only when
  the other languages show what the line means. Each finding has a kind, a confidence (high, medium or low) and the
  exact text to replace.
- **One merge, by fixed rules.**
  - Chinese findings of high and medium confidence were accepted.
  - A low one was accepted only with a canonical source (a historical name, a term of Chinese astrology), as a
    run-on line missing its break, as the Simplified twin of an accepted Traditional line, or as a leftover
    Traditional character in Simplified text.
  - Japanese and English findings were accepted only at high confidence.
  - Style was left as the game has it: 的/得, 那/哪 and gendered pronouns, which the game itself mixes.
  - A name spelt two ways was decided once for the whole game, for example 黑壇教 everywhere.
- **Quoted classics, checked against their editions.** The game quotes Tang poems, the Book of Songs, the Chu Ci,
  Mencius, the Heart Sutra and the star catalogue 步天歌. Each such line was compared with at least two editions on
  Wikisource. A reading that some edition attests was kept as the game has it.
- **Into the game.** A build-time step repacks the game's script package and string tables. It refuses to run
  unless each correction's text occurs exactly once in its line, and it checks that every other byte is unchanged.

### In numbers

| | |
| --- | --- |
| Findings by the 24 readers | 1,604 |
| Accepted / deferred / rejected | 1,243 / 355 / 6 |
| Corrections (proofreading + quoted classics) | 1,538 + 18 = 1,556 |
| Lines changed | 888 |

| Language | Corrections |
| --- | --- |
| Traditional Chinese | 604 |
| Simplified Chinese | 944 |
| Japanese | 8 |
| English | 0 |

| Text | Corrections |
| --- | --- |
| Dialogue and narration | 1,209 |
| Items, skills and spells | 314 |
| Character names | 26 |
| Battle messages | 4 |
| Menus and system strings | 3 |

| Kind | Corrections |
| --- | --- |
| Wrong character | 522 |
| Punctuation | 335 |
| Simplified: doubled marks split by a space | 220 |
| Missing character | 122 |
| Name spelt more than one way | 110 |
| Extra character | 60 |
| Control codes (colour, line and page breaks, placeholders) | 57 |
| Game-wide name decisions | 56 |
| Wrong word | 35 |
| Simplified: leftover Traditional characters | 19 |
| Quoted classics (from the edition check) | 18 |
| Simplified: lost opening colour codes | 2 |

Names decided once for the whole game (Traditional Chinese lines changed):

| Was | Now | Lines |
| --- | --- | --- |
| 黑檀教 | 黑壇教 | 37 |
| 簽名版 | 簽名板 | 21 |
| 鬥戰聖佛 | 鬥戰勝佛 | 6 |
| 波希頓, 波塞頓 | 波西頓 | 5 |
| 遽聞 | 據聞 | 4 |
| 吐吶 | 吐納 | 3 |
| 練妖壺 | 煉妖壺 | 1 |

The edition check gave 64 verdicts: 37 fixed, 2 fixed with an attested variant kept, 16 already right, 6 attested
variants kept as the game has them, 1 changed by the game on purpose, and 2 with no source found. It also withdrew six
corrections the readers had proposed, because the game's reading is in the editions: 籠罩四野 stays (容齋隨筆,
苕溪漁隱叢話), and so does 觜雋 (淮南子, whose commentary notes 雟 一作雋).

### Examples

Short fragments, before → after, with the line id. Traditional Chinese unless marked. `%N` and `%C` are the game's
codes for a line break and a colour.

**Missing and extra characters**

| Line | Before → after | Note |
| --- | --- | --- |
| ESS3119 | 丈？ → 丈夫？ | The line the owner saw cut short |
| ESS480 | 那邊還一個 → 那邊還有一個 | 有 dropped |
| PSS10064 | 波羅僧揭諦。 → 波羅揭諦。波羅僧揭諦。 | The Heart Sutra's mantra lost a phrase |
| ESS144 | 燃燒著著 → 燃燒著 | A doubled 著 |

**Wrong characters and words**

| Line | Before → after | Note |
| --- | --- | --- |
| ESS2661 | 老納 → 老衲 | A monk's word for himself |
| ESS6282 | 慰寂聊 → 慰寂寥 | Loneliness |
| ItemHelp524 | 雷廷萬均 → 雷霆萬鈞 | The idiom, with two wrong characters |
| ESS2286 | 那隻部隊 → 那支部隊 | The measure word for troops |
| ESS4551 | 疾危宮 → 疾厄宮 | A palace of Zi Wei Dou Shu astrology |

**Names**

| Line | Before → after | Note |
| --- | --- | --- |
| ESS5366 | 達悉珣 → 達奚珣 | The Tang official's name |
| ItemHelp255 | 雅典那 → 雅典娜 | Athena |
| ItemHelp214 | 擊殺挪吒 → 擊殺哪吒 | Nezha |
| ESS2180 | 歐亞馬家 → 歐馬亞家 | The family's name as the rest of the game writes it |

**Quoted classics**

| Line | Before → after | Source |
| --- | --- | --- |
| ESS5225 | 不叫胡馬渡陰山 → 不教胡馬度陰山 | Wang Changling, 出塞 |
| ESS6350 | 不見管鮑 → 君不見管鮑 | Du Fu, 貧交行 |
| ESS5388 | 萬家寶 → 萬家室 | Du Fu, 憶昔 (the same line also gets 倉廩 and 男耕女桑) |
| ESS5775 | 主人何謂言少錢 → 主人何為言少錢 | Li Bai, 將進酒 |
| ESS6118 | 縹有梅 → 摽有梅 | Book of Songs, 召南 |
| ESS5767 | 白日招只 → 白日昭只 | Chu Ci, 大招 |
| ESS6041 | 天降大任 → 天將降大任 | Mencius, 告子下 |
| ESS5226 | 世上枯榮 → 世上榮枯 | Xie Fangde, 和曹東谷韻; the Japanese has 栄枯 |
| PSS10071 | 四為後官 → 四為後宮 | 步天歌, the star catalogue |

**Punctuation and control codes**

| Line | Before → after | Note |
| --- | --- | --- |
| ESS3091 | 花卉種子那兒 → 花卉種子，那兒 | A run-on sentence |
| ESS2400 | %C7地%C5當太陽 → %C7地%C5。%N當太陽 | The full stop and the line break were lost |

**Simplified Chinese**

| Line | Before → after | Note |
| --- | --- | --- |
| ESS445 | 就是！ ！ → 就是！！ | Doubled marks split by a space (237 lines) |
| ESS6005 | 洛 → %C2洛 | A lost opening colour code (52 lines in all) |
| ItemName743 | 干天神珠 → 乾天神珠 | 乾 (heaven) turned into 干 by the conversion |

**Japanese**

| Line | Before → after | Note |
| --- | --- | --- |
| ESS4786 | 一本目 ×3 → 一本目, 二本目, 三本目 | Three choices all read "the first" |
| 1188 (menus) | 味方の$速度 → 味方の$0速度 | A broken placeholder |

### Left as they are

355 findings were deferred, not rejected, for a later pass:

| Why deferred | Findings |
| --- | --- |
| Chinese, low confidence, no canonical source | 180 |
| Japanese or English, below high confidence | 81 |
| 的/得 | 38 |
| 那/哪 | 20 |
| Pronouns (你/妳, 他/她) | 20 |
| Quoted classics, settled by the edition check | 16 |

Also left alone: six proper names in the Simplified text that an automatic Traditional-to-Simplified conversion would
get wrong; three string ids that only the Simplified text has, developer notes the game does not show; and the
Japanese and English copies of the 步天歌 passage, which are the Chinese text itself with the same slips.

The full corrections table is not published: it consists of the game's own text.

## No network features

Nothing in the build goes online: online and local wireless play, cloud saves, update checks and automatic uploads
are switched off inside the app, and the offline pages it can show load nothing from the network. No smoke test of the
build opened a socket.

## On a Mac

<img src="media/icon.png" alt="The app icon" width="96" align="right">

The app starts the game at once, in Traditional Chinese, with no settings window. The keyboard plays with the Steam
remaster's keys: WASD or the arrows move, Space or Return confirms, Escape opens the menu and cancels, and R switches
between running and walking. Two Joy-Cons play as one controller, together with the keyboard.

## How it was checked

| What | Result |
| --- | --- |
| Text cells of the patched game against the corpus plus the corrections | 52,133 of 52,133 equal |
| Characters the game's texts use, against the font | The same coverage as the original's (4,742 full-width characters in Traditional Chinese) |
| Portrait pages at 1.35 | Every one fits the background's four lines |
| Frame rate | 300 presents in 600 display ticks (30 fps) |
| Dropouts at the end of the first battle | 445 of 445 filled; a recording of the music alone unchanged |
| The PC original's music | 70 of 70 files equal the PC's byte for byte; the game's MP3 decoder (dr_mp3) reads all 70 |

Measured in December 2026 on the Switch release 4.0.6.

## How it is built

nx-silicon wraps [nxnative](https://github.com/seedds/nxnative) (MIT): the game's AArch64 code is rewritten ahead of
time and runs natively, a host provides the Switch's system services, and the graphics run on Metal. nx-silicon builds
it from the owner's own copy of the game, and applies each change above at build time: a switch packed into the app
(30 fps, the fill of the dropouts), a game file regenerated from the owner's copy (fonts, dialogue boxes, texts), or a
music file taken from the owner's copy of the PC original. Each change is on by the owner's choice, for this game only.

## Credits

- 軒轅劍參 雲和山的彼端 (Xuan Yuan Sword: Mists Beyond the Mountains) by 大宇資訊 (Softstar). The game, its text and
  its pictures are theirs; the screenshots here are downscaled for comparison.
- [nxnative](https://github.com/seedds/nxnative), MIT.
- Noto, the game's own font. Quoted classics checked on [Wikisource](https://zh.wikisource.org/).
