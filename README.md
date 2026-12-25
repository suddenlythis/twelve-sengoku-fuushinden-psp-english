# Twelve - Sengoku Houshinden (PSP) English translation v1.0

An unofficial fan translation patch for **Twelve - Warring States: Legend of the Sealed Gods** (Twelve - Sengoku Houshinden / Twelve ～戦国封神伝～).
It contains only the changes to the game's files, not the game. You need your own copy of
**Twelve - Sengoku Houshinden (Japan)** (ULJM-05031), the Redump version calls it Twelve - Sengoku **Fuushinden** (Japan) but this reading of the kanji is not correct in this context.

Twelve is a tactical role-playing game from Konami, released in Japan in 2005 for the PlayStation Portable. It is set in Yamato, a fantasy mirror of Japan's Warring States period with airships in the sky and spirits in every forest and sword. Twelve heroes, each guarded by one of the great spirits of the zodiac, fight to keep a demon god sealed. The scenario is by Minoru Kawakami and the characters are drawn by Chisato Naruse. This release has the full game in English.

A wandering swordsman meets Tien, the last princess of the fallen house of Aoi, in the mountains near the capital. Masanaga of Owari, who draws on the power of a demon god that once nearly destroyed the world, meant to sacrifice her to it. Helping her escape, and then helping her rebuild her house, the swordsman learns that twelve Sacred Arms can stand against the demon god, each with a spirit of the zodiac inside it. The sword the swordsman has carried since birth, Hawk Mirror, is one of them.

**[Download the patch (v1.0)](https://github.com/suddenlythis/twelve-sengoku-houshinden-psp-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" alt="The title screen, with the logo redrawn in English">
</p>

## Progress

Version 1.0: the whole game in English, from the story for both heroes and all twelve endings to the menus, the pictures with text and the movies.

| Area | Status | Details |
|---|---|---|
| English text system | Done | A proportional English font added to the game's own font file, and the code that measures it |
| Story | Done | The whole story for both heroes, the battle dialogue, the tutorials, all twelve endings and the post-clear episodes |
| Menus and system text | Done | Menus, help lines, save and load messages, chapter summaries and battle messages |
| Names and descriptions | Done | Every character, weapon, spirit orb, art, Cheer and item name, with their descriptions |
| Pictures with text | Done | The title logo and title menu, menu buttons and captions, status and battle labels, chapter names and title cards, story maps, Sacred Arm captions and battle banners |
| Movies | Done | The logo, the character names and voice credits in the opening, and the staff roll |
| Name entry | Done | The on-screen keyboard offers Latin letters and names of up to eight characters |
| Tested on | PPSSPP | |

## About the game

| | |
|---|---|
| Released | 25 August 2005, Japan only |
| Genre | Strategy |
| Players | 1 |
| Publisher | Konami |
| Developer | Konami |
| Scenario and world | Minoru Kawakami |
| Character design | Chisato Naruse |
| Development support | Tenky |
| Platform | PSP |
| Product code | ULJM-05031 |

It was never released outside Japan.

A wandering swordsman meets Tien, the last princess of the fallen house of Aoi, in the mountains near the capital. Masanaga of Owari, who draws on the power of a demon god that once nearly destroyed the world, meant to sacrifice her to it. Helping her escape, and then helping her rebuild her house, the swordsman learns that twelve Sacred Arms can stand against the demon god, each with a spirit of the zodiac inside it. The sword the swordsman has carried since birth, Hawk Mirror, is one of them.

## Screenshots

| | |
|---|---|
| ![The opening movie introduces the twelve heroes with their voice actors](screenshots/02_opening_movie.png) | ![Choosing the hero's gender and name](screenshots/03_character_edit.png) |
| ![The opening narration](screenshots/04_opening_narration.png) | ![The Narrator opens the Prologue](screenshots/05_narrator.png) |
| ![The chapter title card](screenshots/06_title_card.png) | ![Hibiki on the road, wondering where to go next](screenshots/07_first_dialogue.png) |
| ![A great ape blocks the road](screenshots/08_great_ape.png) | ![The camp menu](screenshots/09_camp_menu.png) |
| ![The spirit orb list with its stat columns](screenshots/10_orb_list.png) | ![The Status screen](screenshots/11_status.png) |
| ![The Arts tab, with the effect of each art](screenshots/12_arts.png) | ![The Equip screen](screenshots/13_equipment.png) |
| ![Choosing who joins the battle](screenshots/14_prepare.png) | ![The System menu](screenshots/15_system_menu.png) |
| ![Battle Info before a fight](screenshots/16_battle_info.png) | ![The battle map, with the hero's move range](screenshots/17_battle_map.png) |
| ![The unit menu in battle](screenshots/18_unit_menu.png) | ![The battle menu](screenshots/19_battle_menu.png) |

## How to patch

Short version: patch your `Twelve - Sengoku Fuushinden (Japan).iso` with the `.xdelta` file and open the result
in a PSP emulator such as PPSSPP, or a PSP with custom firmware that runs unencrypted EBOOTs.

Full instructions, with the checksums to verify your files and the result, are in [INSTALL.md](INSTALL.md).

A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Saves on the memory stick work.

## About this translation

- The game reads its own title as Sengoku Houshinden, since the characters for sealing a god are read houshin. The usual dump name spells it Fuushinden.
- Japanese name order is kept, and long vowels are written short, as in Seisho, Kuro and Togu.
- Every companion keeps the speech habits of the original, from the deadpan jokes to the big speeches.
- The spelling is American.

## What is in English

- The whole story for both heroes, the battle dialogue and the tutorials.
- All twelve endings and the post-clear episodes.
- Menus, help lines, save and load messages, chapter summaries and battle messages.
- Every character, weapon, spirit orb, art, Cheer and item name, with their descriptions.
- The title logo and title menu, menu buttons and captions, status and battle labels.
- Chapter names and title cards, story maps, Sacred Arm captions and battle banners.
- The logo, the character names and voice credits in the opening movie, and the staff roll.
- A proportional English font added for the dialogue and the menus.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the story, the events or the rules was changed.

- A proportional English font, and the code that draws it in the dialogue and the menus.
- The description formatter and two pop-up routines were changed to keep single-byte English text.
- Name entry opens the Latin keyboard and accepts eight characters instead of six.
- The pictures with text listed above were redrawn in English in the style of the original.
- The opening and ending movies were re-encoded with the English logo, names and staff roll in the picture. The sound is unchanged.
- The program is stored unencrypted. Emulators and custom firmware run it as before.
- The title screen has the English credit above the copyright line.

## Not translated

- Decorative calligraphy, such as the zodiac characters on the opening's character cards.
- The game's name in the save list is kept as Twelve ～Sengoku Houshinden～.

If you find a problem, please open an issue and say where in the game it happened.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-24 | First release. The whole game in English, with the pictures redrawn and English text in the movies. |

---

This is an unofficial, non-commercial fan work. Twelve and everything in it belong to their
owners. The patch contains no game data that can be used without an original copy of the game.
