# cod-dogtags

Names of Call of Duty things as the games show them, next to the code names their files use: operators and their
skins, weapon camos, maps. In the files of Black Ops 7 the map Toshin is `mp_sat_roji`; here you find one from the other.

Every name was read from the games' own files. No community list was copied.

## Games

| Game | Folder | Operators and skins | Camos | Maps | Map names in |
|---|---|--:|--:|--:|---|
| Call of Duty 4: Modern Warfare | [cod4](games/cod4) | - | - | [42](games/cod4/maps.md) | French |
| World at War | [waw](games/waw) | - | - | [40](games/waw/maps.md) | English |
| Modern Warfare 2 (2009) | [mw2](games/mw2) | - | - | [56](games/mw2/maps.md) | English |
| Black Ops | [bo1](games/bo1) | - | - | [50](games/bo1/maps.md) | French |
| Modern Warfare 3 (2011) | [mw3](games/mw3) | - | - | [61](games/mw3/maps.md) | French |
| Black Ops II | [bo2](games/bo2) | - | - | [48](games/bo2/maps.md) | French |
| Ghosts | [ghosts](games/ghosts) | - | - | [53](games/ghosts/maps.md) | French |
| Advanced Warfare | [aw](games/aw) | - | - | [50](games/aw/maps.md) | French |
| Black Ops III | [bo3](games/bo3) | - | - | [69](games/bo3/maps.md) | English |
| Infinite Warfare | [iw](games/iw) | - | - | [65](games/iw/maps.md) | French |
| Modern Warfare Remastered | [mwr](games/mwr) | - | - | [41](games/mwr/maps.md) | French |
| WWII | [ww2](games/ww2) | - | - | [50](games/ww2/maps.md) | French |
| Black Ops 4 | [bo4](games/bo4) | - | - | [37](games/bo4/maps.md) | English |
| Modern Warfare (2019) | [mw2019](games/mw2019) | [916](games/mw2019/operators.md) | - | [75](games/mw2019/maps.md) | French |
| Modern Warfare 2 Campaign Remastered | [mw2cr](games/mw2cr) | - | - | [18](games/mw2cr/maps.md) | French |
| Black Ops Cold War | [coldwar](games/coldwar) | - | - | [40](games/coldwar/maps.md) | English |
| Vanguard | [vanguard](games/vanguard) | [540](games/vanguard/operators.md) | - | [24](games/vanguard/maps.md) | English |
| Modern Warfare II (2022) | [mwii](games/mwii) | - | [347](games/mwii/camos.md) | [57](games/mwii/maps.md) | English |
| Modern Warfare III (2023) | [mwiii](games/mwiii) | [812](games/mwiii/operators.md) | [1208](games/mwiii/camos.md) | [76](games/mwiii/maps.md) | English |
| Black Ops 6 | [bo6](games/bo6) | [486](games/bo6/operators.md) | [1687](games/bo6/camos.md) | [49](games/bo6/maps.md) | English |
| Black Ops 7 | [bo7](games/bo7) | [525](games/bo7/operators.md) | [2275](games/bo7/camos.md) | [69](games/bo7/maps.md) | English |
| Modern Warfare 4 / Warzone | [mw4](games/mw4) | [1880](games/mw4/operators.md) | [152](games/mw4/camos.md) | [31](games/mw4/maps.md) | English |

A count is a number of rows; a dash means I have none for that game (see [Known gaps](#known-gaps)).

## How to read a row

| Name in the game | Code names |
|---|---|
| Wirecutter (Mike Harper) | `pl_black_seal` |
| Sponge Tac | `camo_a_02` |
| Toshin | `mp_sat_roji` |

- **Name in the game**: a skin is written `Skin (Operator)`. A name without parentheses is an operator, or a skin
  whose operator I do not know. `A / B` means the files give the same code two names.
- **Code names**: a part of the asset names, not a whole one. `pl_black_seal` is in the names of the models, images and
  materials of that skin. It matches whole words between underscores. Several codes in a row all belong to the name.
- **Maps**: the code name is the map's zone file, without `.ff`. **Language** is the one of the strings I read.

## For other tools

Each folder has a `names.json` with the same rows as its tables:

```json
{"schema": 1, "game": "bo7", "title": "Black Ops 7",
 "operators": [{"name": "...", "codes": ["..."]}],
 "camos": [{"name": "...", "codes": ["..."]}],
 "maps": [{"name": "...", "codes": ["..."], "language": "en"}]}
```

The three lists are always there, empty when I have nothing. [schema.json](schema.json) is the full description.
UTF-8, sorted by name, codes in lower case.

## Known gaps

- **No weapons yet.**
- **Black Ops Cold War**: its operators' skins have no name yet; I did not find what links them to their names.
- **Black Ops 4, Black Ops III**: the specialists' outfits were not looked for.
- **Modern Warfare II (2022)**: no operators, its current files do not hold their names. Its strings are encrypted
  and I have seen two names read with a wrong letter: those are corrected, another one may be left.
- **Modern Warfare 4**: its own skins have no operator beside them. It also holds skins of Black Ops 7, Black Ops 6 and
  Modern Warfare III: those names come from these games.
- **Modern Warfare (2019), Vanguard**: the skins come from the table Warzone used for both, so a Vanguard skin is in both
  folders. Most of Modern Warfare's later skins and all of Cold War's have no name.
- **Rows without an asset**: a table can name a skin or a camo that the current install no longer has.
- **Languages**: operators, skins and camos are in English. A map's name is in the language of the copy of the game I
  have, and for some games that is French: Call of Duty 4: Modern Warfare, Black Ops, Modern Warfare 3 (2011), Black Ops II, Ghosts, Advanced Warfare, Infinite Warfare, Modern Warfare Remastered, WWII, Modern Warfare (2019), Modern Warfare 2 Campaign Remastered. Multiplayer maps mostly keep their English name there, missions do not.
- **Campaigns**: no mission names for Black Ops 6, Black Ops 7 and Modern Warfare II.
- **Call of Duty, Call of Duty 2 and Call of Duty Online** are not here.

## How it is made

Everything here is written by a script of GrayWolf, an asset extractor that reads
the games' files. Nothing is edited by hand, so a fix goes into the script or into GrayWolf, and the tables are written
again. If a name is wrong, open an issue with the code name and what the game shows.

The names are text of the games, whose rights are Activision's. This is a fan project, not made or approved by Activision.
