Welcome to the supraworld wiki! Also see my [Supraland](https://github.com/joric/supraland/wiki) and [Maps](https://github.com/joric/maps/wiki) wikis. Also see [[Modding]] and [[Playthrough]] articles.

* Live map: https://joric.github.io/supraworld/
* Source code: https://github.com/joric/supraworld/
* SupraTools wiki: https://github.com/joric/SupraTools/wiki/

UE4SS for UE5.6 has been released (see [#972](https://github.com/UE4SS-RE/RE-UE4SS/issues/972#issuecomment-3215646236)), we can write Lua noclip mods now, read the [[Modding]] article for details.

* Example link to wiki: https://supraverse.fandom.com/wiki/Hay, example backlink: http://joric.github.io/supraworld/#Hay.
* Use `-dx11` game option to disable "nextgen" renderer. Assign integrated GPU to browser and/or lower game priority.

## Video

[![video Joric's Supraworld Interactive Map](https://img.youtube.com/vi/KjD_c3eYLfo/hqdefault.jpg)](https://youtu.be/KjD_c3eYLfo)

### Save Import

* You can upload game savefile (`SaveGame.json`) to track all secrets. Use map menu in the top left corner.
* The default save path is `%LocalAppData%\Supraworld\Saved\SaveGames\Supraworld\`.

The `.sav` uses 3rd party plugin's struct with native serialization, see [#80](https://github.com/trumank/uesave-rs/issues/80). There's also `SaveGame.json` in the same folder.

* _Json is an exact copy of the savegame. We essentially save  it twice atm. Json is just easier for debug purposes. But takes longer to read/write. so we dont use it for gameplay_ ([Malte](https://discord.com/channels/411867412045103104/569634940329787452/1411368362772267199)).

According to `Supraworld/Plugins/Supraworld.json` the custom save plugin is called "Dynamic Save" by [Dream Seed](https://dreamseed.games/plugins/), possibly orginated from this: https://github.com/BenVlodgi/UE-ValueStorePlugin

* The JSON savefile has human-readable `TotalProgress_Stats`, you may try finding missing progress ([script](https://github.com/joric/supraworld/blob/main/scripts/progress.py)).

## Development

* Extract json with FModel, `Supraworld/Plugins/GameFeatures/Supraworld/Supraworld/Content/Maps/Supraworld.umap`.
* Extract png (hdr) with FModel, `Supraworld/Plugins/Supra/PlayerMap/Content/Textures/T_SupraworldMap*.uasset`.
* Use scripts int the `scripts` directory to make tiles and gzip the map (github doesn't allow files larger than 100M).
* You can also use my [CUE4Parse.CLI](https://github.com/joric/CUE4Parse.CLI) to extract assets (see [export_assets.cmd](https://github.com/joric/supraworld/blob/main/scripts/export_assets.cmd)).

## Versions

The map has versioning (bottom of the screen). I update notable public releases only. Announces are from Discord.

* 7386: Friday, August 15, 2025 (2025-08-15 19:58 UTC), Supraworld Act 1 is out! (DavidM)
* 7448: Monday, August 18, 2025 (2025-08-18 02:01 UTC), Update V0.1.7448 RELEASED (DavidM)
* 7462: Monday, August 18, 2025 (2025-08-18 20:56 UTC), Update V0.1.7462 [skipped] (DavidM)
* 7708: Saturday, August 30, 2025 (2025-08-30 03:32 UTC), Early Access Update 2 ! (Anna)
* 7876: Saturday, September 06, 2025 (2025-09-06 03:44 UTC), Update 3 RELEASED - V0.1.7876 (DavidM)
* 7925: Monday, September 08, 2025 (2025-09-08 23:35 UTC), Hotfix RELEASED - V0.1.7925 (Anna)

You can also track updates here: https://store.steampowered.com/news/app/1869290?updates=true

Full history and patchnotes are available here: https://steamdb.info/app/1869290/patchnotes/

## References

* Steam: https://store.steampowered.com/app/1869290/Supraworld/
* Supraland Discord: https://discord.com/invite/6Fjhjxhtvp
* Maps wiki: https://github.com/joric/maps/wiki/
* UE5.6 .sav parsing issue: https://github.com/trumank/uesave-rs/issues/80
* Jonathan Blow plays Supraworld: https://youtu.be/xgANFB85J2Q
* SupraTools wiki: https://github.com/joric/SupraTools/wiki