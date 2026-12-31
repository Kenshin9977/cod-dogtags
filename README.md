<p align="center"><img src="tag.svg" width="620" alt="Two dog tags: mp_sat_roji in the files, Toshin in the game"></p>

# cod-dogtags

Find the in-game name behind a Call of Duty code name, or the other way round: weapons, operators, skins, camos and maps.

| | In the game | In the files |
|---|---|---|
| Weapon | AAROW 109 | `fang`, `la_fang` |
| Skin | Wirecutter (Mike Harper) | `pl_black_seal` |
| Map | Toshin | `mp_sat_roji` |

Every name is in English and was read from the games' own files.

## Games

| Game | Weapons | Operators and skins | Camos | Maps |
|---|--:|--:|--:|--:|
| [Modern Warfare 4 / Warzone](games/mw4) | [296](games/mw4/weapons.md) | [1880](games/mw4/operators.md) | [154](games/mw4/camos.md) | [31](games/mw4/maps.md) |
| [Black Ops 7](games/bo7) | [82](games/bo7/weapons.md) | [525](games/bo7/operators.md) | [2275](games/bo7/camos.md) | [69](games/bo7/maps.md) |
| [Black Ops 6](games/bo6) | [89](games/bo6/weapons.md) | [486](games/bo6/operators.md) | [1687](games/bo6/camos.md) | [49](games/bo6/maps.md) |
| [Modern Warfare III (2023)](games/mwiii) | [149](games/mwiii/weapons.md) | [812](games/mwiii/operators.md) | [1208](games/mwiii/camos.md) | [76](games/mwiii/maps.md) |
| [Modern Warfare II (2022)](games/mwii) | [81](games/mwii/weapons.md) | - | [347](games/mwii/camos.md) | [57](games/mwii/maps.md) |
| [Vanguard](games/vanguard) | [71](games/vanguard/weapons.md) | [540](games/vanguard/operators.md) | - | [32](games/vanguard/maps.md) |
| [Black Ops Cold War](games/coldwar) | [73](games/coldwar/weapons.md) | [568](games/coldwar/operators.md) | - | [40](games/coldwar/maps.md) |
| [Modern Warfare 2 Campaign Remastered](games/mw2cr) | [55](games/mw2cr/weapons.md) | - | - | [18](games/mw2cr/maps.md) |
| [Modern Warfare (2019)](games/mw2019) | [185](games/mw2019/weapons.md) | [1633](games/mw2019/operators.md) | - | [88](games/mw2019/maps.md) |
| [Black Ops 4](games/bo4) | [67](games/bo4/weapons.md) | - | - | [37](games/bo4/maps.md) |
| [Call of Duty Online](games/codol) | [74](games/codol/weapons.md) | - | - | - |
| [WWII](games/ww2) | [94](games/ww2/weapons.md) | - | - | [50](games/ww2/maps.md) |
| [Modern Warfare Remastered](games/mwr) | [75](games/mwr/weapons.md) | - | - | [40](games/mwr/maps.md) |
| [Infinite Warfare](games/iw) | [72](games/iw/weapons.md) | - | - | [65](games/iw/maps.md) |
| [Black Ops III](games/bo3) | [134](games/bo3/weapons.md) | - | - | [69](games/bo3/maps.md) |
| [Advanced Warfare](games/aw) | [52](games/aw/weapons.md) | - | - | [48](games/aw/maps.md) |
| [Ghosts](games/ghosts) | [59](games/ghosts/weapons.md) | - | - | [53](games/ghosts/maps.md) |
| [Black Ops II](games/bo2) | [87](games/bo2/weapons.md) | - | - | [48](games/bo2/maps.md) |
| [Modern Warfare 3 (2011)](games/mw3) | [56](games/mw3/weapons.md) | - | - | [61](games/mw3/maps.md) |
| [Black Ops](games/bo1) | [84](games/bo1/weapons.md) | - | - | [49](games/bo1/maps.md) |
| [Modern Warfare 2 (2009)](games/mw2) | [58](games/mw2/weapons.md) | - | - | [56](games/mw2/maps.md) |
| [World at War](games/waw) | [34](games/waw/weapons.md) | - | - | [40](games/waw/maps.md) |
| [Call of Duty 4: Modern Warfare](games/cod4) | [35](games/cod4/weapons.md) | - | - | [42](games/cod4/maps.md) |
| [Call of Duty 2](games/cod2) | [24](games/cod2/weapons.md) | - | - | - |
| [Call of Duty](games/cod1) | [18](games/cod1/weapons.md) | - | - | - |

## How to search

- **One name**: type it in GitHub's search bar on this page, or open a game's table above and press Ctrl+F.
- **From a tool**: each game's folder has a `names.json`.

<details>
<summary><b>How to read a row</b></summary>

- **Name in the game**: a skin is written `Skin (Operator)`. A name without parentheses is an operator, or a skin
  whose operator I do not know. `A / B` means the files give the same code two names.
- **Code names**: a part of the asset names, not a whole one. `pl_black_seal` is in the names of the models, images and
  materials of that skin. It matches whole words between underscores. Several codes in a row all belong to the name.
- **Maps**: the code name is the map's zone file, without `.ff`.
- **Skins in two games**: a game that carries over the skins of others has them too: Modern Warfare 4 those
  of Black Ops 7, Black Ops 6 and Modern Warfare III, Modern Warfare (2019) those of Vanguard and Black Ops Cold War.
- **Old rows**: a skin or a camo listed here may no longer be in the game's current files.

</details>

<details>
<summary><b>What is missing</b></summary>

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

</details>

<details>
<summary><b>names.json</b></summary>

The same rows as the tables. The four lists are always there, empty when I have nothing. UTF-8, sorted by name, codes in
lower case; [schema.json](schema.json) is the full description.

```json
{"schema": 1, "game": "bo7", "title": "Black Ops 7",
 "weapons": [{"name": "...", "codes": ["..."]}],
 "operators": [{"name": "...", "codes": ["..."]}],
 "camos": [{"name": "...", "codes": ["..."]}],
 "maps": [{"name": "...", "codes": ["..."]}]}
```

</details>

## Something wrong?

Open an issue with the code name and what the game shows. The tables are written by a script of
[GrayWolf](https://github.com/Kenshin9977/GrayWolf), an asset extractor, so please do not edit them by hand.

## Licence

[CC BY 4.0](LICENSE): use the tables as you like, and credit [cod-dogtags](https://github.com/Kenshin9977/cod-dogtags). The names themselves are text of the games
and belong to Activision. This is a fan project, not made or approved by Activision.
