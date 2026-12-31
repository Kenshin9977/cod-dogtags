# cod-dogtags

Names of Call of Duty things as the games show them, next to the code names their files use: operators and their
skins, weapon camos, maps, weapons. In the files of Black Ops 7 the map Toshin is `mp_sat_roji`; here you find one from the other.

Every name is in English and was read from the games' own files. No community list was copied.

## Games

| Game | Folder | Weapons | Operators and skins | Camos | Maps |
|---|---|--:|--:|--:|--:|
| Call of Duty | [cod1](games/cod1) | [18](games/cod1/weapons.md) | - | - | - |
| Call of Duty 2 | [cod2](games/cod2) | [24](games/cod2/weapons.md) | - | - | - |
| Call of Duty 4: Modern Warfare | [cod4](games/cod4) | [35](games/cod4/weapons.md) | - | - | [42](games/cod4/maps.md) |
| World at War | [waw](games/waw) | [34](games/waw/weapons.md) | - | - | [40](games/waw/maps.md) |
| Modern Warfare 2 (2009) | [mw2](games/mw2) | [58](games/mw2/weapons.md) | - | - | [56](games/mw2/maps.md) |
| Black Ops | [bo1](games/bo1) | [84](games/bo1/weapons.md) | - | - | [49](games/bo1/maps.md) |
| Modern Warfare 3 (2011) | [mw3](games/mw3) | [56](games/mw3/weapons.md) | - | - | [61](games/mw3/maps.md) |
| Black Ops II | [bo2](games/bo2) | [87](games/bo2/weapons.md) | - | - | [48](games/bo2/maps.md) |
| Ghosts | [ghosts](games/ghosts) | [59](games/ghosts/weapons.md) | - | - | [53](games/ghosts/maps.md) |
| Advanced Warfare | [aw](games/aw) | [52](games/aw/weapons.md) | - | - | [48](games/aw/maps.md) |
| Black Ops III | [bo3](games/bo3) | [134](games/bo3/weapons.md) | - | - | [69](games/bo3/maps.md) |
| Infinite Warfare | [iw](games/iw) | [72](games/iw/weapons.md) | - | - | [65](games/iw/maps.md) |
| Modern Warfare Remastered | [mwr](games/mwr) | [75](games/mwr/weapons.md) | - | - | [40](games/mwr/maps.md) |
| WWII | [ww2](games/ww2) | [94](games/ww2/weapons.md) | - | - | [50](games/ww2/maps.md) |
| Call of Duty Online | [codol](games/codol) | [74](games/codol/weapons.md) | - | - | - |
| Black Ops 4 | [bo4](games/bo4) | [67](games/bo4/weapons.md) | - | - | [37](games/bo4/maps.md) |
| Modern Warfare (2019) | [mw2019](games/mw2019) | [185](games/mw2019/weapons.md) | [1633](games/mw2019/operators.md) | - | [88](games/mw2019/maps.md) |
| Modern Warfare 2 Campaign Remastered | [mw2cr](games/mw2cr) | [55](games/mw2cr/weapons.md) | - | - | [18](games/mw2cr/maps.md) |
| Black Ops Cold War | [coldwar](games/coldwar) | [73](games/coldwar/weapons.md) | [568](games/coldwar/operators.md) | - | [40](games/coldwar/maps.md) |
| Vanguard | [vanguard](games/vanguard) | [71](games/vanguard/weapons.md) | [540](games/vanguard/operators.md) | - | [32](games/vanguard/maps.md) |
| Modern Warfare II (2022) | [mwii](games/mwii) | [81](games/mwii/weapons.md) | - | [347](games/mwii/camos.md) | [57](games/mwii/maps.md) |
| Modern Warfare III (2023) | [mwiii](games/mwiii) | [149](games/mwiii/weapons.md) | [812](games/mwiii/operators.md) | [1208](games/mwiii/camos.md) | [76](games/mwiii/maps.md) |
| Black Ops 6 | [bo6](games/bo6) | [89](games/bo6/weapons.md) | [486](games/bo6/operators.md) | [1687](games/bo6/camos.md) | [49](games/bo6/maps.md) |
| Black Ops 7 | [bo7](games/bo7) | [82](games/bo7/weapons.md) | [525](games/bo7/operators.md) | [2275](games/bo7/camos.md) | [69](games/bo7/maps.md) |
| Modern Warfare 4 / Warzone | [mw4](games/mw4) | [296](games/mw4/weapons.md) | [1880](games/mw4/operators.md) | [154](games/mw4/camos.md) | [31](games/mw4/maps.md) |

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
- **Skins in two games**: a game that carries over the skins of others has them in its folder too: Modern Warfare 4 those
  of Black Ops 7, Black Ops 6 and Modern Warfare III, Modern Warfare (2019) those of Vanguard.
- **Old rows**: a skin or a camo listed here may no longer be in the game's current files.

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

- **Weapons of Black Ops II** with no name yet: Peacekeeper.
- **Weapons of Modern Warfare 2 Campaign Remastered** with no name yet: TAR-21, AUG HBAR.
- **Weapons of Modern Warfare 4 / Warzone** with no name yet: Han 86, Hyeon Burst, Oden, Wz.55 Striga, X-58 Nyx, FiNN LMG, Type 73, APOC-338, Handheld Railgun, MAR-9, Sang 9mm, RPG-8, PM-40 Anvil.
- **Weapons of Call of Duty Online** that only have a Chinese name are left out.
- **Black Ops III**: its specialists' outfits are not in yet.
- **Black Ops 4**: its specialists' outfits are not in yet.
- **Modern Warfare II (2022)**: no operators; its current files do not hold their names.
- **Modern Warfare (2019)**: some of its own skins have no name yet.
- **Modern Warfare 4**: its own skins are named without their operator.
- **Campaigns**: no mission names for Black Ops Cold War, Modern Warfare II (2022), Black Ops 6, Black Ops 7.
- **Maps**: none yet for Call of Duty, Call of Duty 2, Call of Duty Online.

## How it is made

Everything here is written by a script of GrayWolf, an asset extractor that reads the games' files. Nothing is edited by hand, so a fix goes into the script or into GrayWolf, and the tables are written
again. If a name is wrong, open an issue with the code name and what the game shows.

## Licence

The links between names and code names, their selection and their layout are under [CC BY 4.0](LICENSE): use them as you
like, and credit [cod-dogtags](https://github.com/Kenshin9977/cod-dogtags).
The names themselves are text of the games, whose rights are Activision's, and are not covered.

This is a fan project, not made or approved by Activision.
