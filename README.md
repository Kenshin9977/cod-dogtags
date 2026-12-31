# cod-dogtags

Names of Call of Duty things as the games show them, next to the code names their files use: operators and their
skins, weapon camos, maps. In the files of Black Ops 7 the map Toshin is `mp_sat_roji`; here you find one from the other.

Every name is in English and was read from the games' own files. No community list was copied.

## Games

| Game | Folder | Weapons | Operators and skins | Camos | Maps |
|---|---|--:|--:|--:|--:|
| Call of Duty 4: Modern Warfare | [cod4](games/cod4) | - | - | - | [27](games/cod4/maps.md) |
| World at War | [waw](games/waw) | - | - | - | [40](games/waw/maps.md) |
| Modern Warfare 2 (2009) | [mw2](games/mw2) | - | - | - | [56](games/mw2/maps.md) |
| Black Ops | [bo1](games/bo1) | - | - | - | [37](games/bo1/maps.md) |
| Modern Warfare 3 (2011) | [mw3](games/mw3) | - | - | - | [29](games/mw3/maps.md) |
| Black Ops II | [bo2](games/bo2) | - | - | - | [39](games/bo2/maps.md) |
| Ghosts | [ghosts](games/ghosts) | - | - | - | [53](games/ghosts/maps.md) |
| Advanced Warfare | [aw](games/aw) | - | - | - | [48](games/aw/maps.md) |
| Black Ops III | [bo3](games/bo3) | - | - | - | [69](games/bo3/maps.md) |
| Infinite Warfare | [iw](games/iw) | - | - | - | [46](games/iw/maps.md) |
| Modern Warfare Remastered | [mwr](games/mwr) | - | - | - | [25](games/mwr/maps.md) |
| WWII | [ww2](games/ww2) | - | - | - | [32](games/ww2/maps.md) |
| Black Ops 4 | [bo4](games/bo4) | - | - | - | [37](games/bo4/maps.md) |
| Modern Warfare (2019) | [mw2019](games/mw2019) | - | [916](games/mw2019/operators.md) | - | [70](games/mw2019/maps.md) |
| Modern Warfare 2 Campaign Remastered | [mw2cr](games/mw2cr) | - | - | - | [18](games/mw2cr/maps.md) |
| Black Ops Cold War | [coldwar](games/coldwar) | - | - | - | [40](games/coldwar/maps.md) |
| Vanguard | [vanguard](games/vanguard) | - | [540](games/vanguard/operators.md) | - | [24](games/vanguard/maps.md) |
| Modern Warfare II (2022) | [mwii](games/mwii) | - | - | [347](games/mwii/camos.md) | [57](games/mwii/maps.md) |
| Modern Warfare III (2023) | [mwiii](games/mwiii) | - | [812](games/mwiii/operators.md) | [1208](games/mwiii/camos.md) | [76](games/mwiii/maps.md) |
| Black Ops 6 | [bo6](games/bo6) | - | [486](games/bo6/operators.md) | [1687](games/bo6/camos.md) | [49](games/bo6/maps.md) |
| Black Ops 7 | [bo7](games/bo7) | - | [525](games/bo7/operators.md) | [2275](games/bo7/camos.md) | [69](games/bo7/maps.md) |
| Modern Warfare 4 / Warzone | [mw4](games/mw4) | - | [1880](games/mw4/operators.md) | [152](games/mw4/camos.md) | [31](games/mw4/maps.md) |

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
- **Maps**: the code name is the map's zone file, without `.ff`.

## For other tools

Each folder has a `names.json` with the same rows as its tables:

```json
{"schema": 1, "game": "bo7", "title": "Black Ops 7",
 "weapons": [{"name": "...", "codes": ["..."]}],
 "operators": [{"name": "...", "codes": ["..."]}],
 "camos": [{"name": "...", "codes": ["..."]}],
 "maps": [{"name": "...", "codes": ["..."]}]}
```

The four lists are always there, empty when I have nothing. [schema.json](schema.json) is the full description.
UTF-8, sorted by name, codes in lower case.

## Known gaps

- **No weapons yet.**
- **Black Ops Cold War**: its operators' skins have no name yet; I did not find what links them to their names.
- **Black Ops 4, Black Ops III**: the specialists' outfits were not looked for.
- **Modern Warfare II (2022)**: no operators, its current files do not hold their names. Two of its
  camo names came out with a wrong letter: those are corrected, another one may be left.
- **Modern Warfare 4**: its own skins have no operator beside them. It also holds skins of Black Ops 7, Black Ops 6 and
  Modern Warfare III: those names come from these games.
- **Modern Warfare (2019), Vanguard**: the skins come from the table Warzone used for both, so a Vanguard skin is in both
  folders. Most of Modern Warfare's later skins and all of Cold War's have no name.
- **Rows without an asset**: a table can name a skin or a camo that the current install no longer has.
- **Maps without an English name**: my copies of some games are in French. I leave out the maps whose English name I
  did not find in any game's files, most of them missions: Call of Duty 4: Modern Warfare 15, Black Ops 13, Modern Warfare 3 (2011) 43, Black Ops II 14, Advanced Warfare 1, Infinite Warfare 16, Modern Warfare Remastered 16, WWII 21, Modern Warfare (2019) 5.
- **Campaigns**: no mission names for Black Ops 6, Black Ops 7 and Modern Warfare II.
- **Call of Duty, Call of Duty 2 and Call of Duty Online** are not here.

## How it is made

Everything here is written by a script of GrayWolf, an asset extractor that reads the games' files. Nothing is edited by hand, so a fix goes into the script or into GrayWolf, and the tables are written
again. If a name is wrong, open an issue with the code name and what the game shows.

## Licence

The links between names and code names, their selection and their layout are under [CC BY 4.0](LICENSE): use them as you
like, and credit [cod-dogtags](https://github.com/Kenshin9977/cod-dogtags).
The names themselves are text of the games, whose rights are Activision's, and are not covered.

This is a fan project, not made or approved by Activision.
