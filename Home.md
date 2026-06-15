Welcome to the supraworld wiki! Also see my [Supraland](https://github.com/joric/supraland/wiki) and [SupraTools](https://github.com/joric/SupraTools/wiki) wikis. Also see [[Modding]] and [[Playthrough]] articles.

* **New!** check out the new CUE4Parse.CLI replacement here https://github.com/joric/CUE4Parse-Python/wiki

The map was updated to 10958b (18 May 2026).

* Live map: https://joric.github.io/supraworld/
* Source code: https://github.com/joric/supraworld/

If you want a secret finder in the game, I've implemented a minimap for all games, see [SupraTools#minimap](https://github.com/joric/SupraTools/wiki#minimap).

UE4SS for UE5.6 has been released (see [#972](https://github.com/UE4SS-RE/RE-UE4SS/issues/972#issuecomment-3215646236)), we can write Lua noclip mods now, read the [[Modding]] article for details.

* Example link to wiki: https://supraverse.fandom.com/wiki/Hay, example backlink: http://joric.github.io/supraworld/#Hay.
* Use `-dx11` game option to disable "nextgen" renderer. Assign integrated GPU to browser and/or lower game priority.

## Video

[![video Joric's Supraworld Interactive Map](https://img.youtube.com/vi/KjD_c3eYLfo/hqdefault.jpg)](https://youtu.be/KjD_c3eYLfo)

## Save Import

* Since 10596 you can upload .sav file to parse, save loader uses regexps for now (was .json until 9016).
* The default save path is `%LocalAppData%\Supraworld\Saved\SaveGames\Supraworld\`.

The `.sav` uses 3rd party plugin's struct with native serialization, see [#80](https://github.com/trumank/uesave-rs/issues/80). There's also `SaveGame.json` in the same folder.

* _Json is an exact copy of the savegame. We essentially save  it twice atm. Json is just easier for debug purposes. But takes longer to read/write. so we dont use it for gameplay_ ([Malte](https://discord.com/channels/411867412045103104/569634940329787452/1411368362772267199)).

According to `Supraworld/Plugins/Supraworld.json` the custom save plugin is called "Dynamic Save" by [Dream Seed](https://dreamseed.games/plugins/), it links to GitHub here: https://github.com/BenVlodgi/UE-ValueStorePlugin (similar paid [Dynamic Save System](https://forums.unrealengine.com/t/explority-global-save-system/2649374) costs $119.99).

* The JSON savefile has human-readable `TotalProgress_Stats`, you may try finding missing progress ([script](https://github.com/joric/supraworld/blob/main/scripts/progress.py)).
* Example dynamic-save json from 7925, if you don't have one: [SaveGame.json](https://gist.github.com/joric/7d561fbc5a5d83532e0b9a6b229e069f)

JSON saves were removed in 9016 (7925 still has it). The new loader just uses regexps, there is no "Dynamic Save" plugin deserializer just yet. Note that uesave can serialize UE5.4 property tags now: https://github.com/localcc/gvas/issues/134.  I'd really recommend [SupraTools](https://github.com/joric/SupraTools/wiki/) minimap feature, it's really handy, better than an online map.

## Development

* Extract json with FModel, `Supraworld/Plugins/GameFeatures/Supraworld/Supraworld/Content/Maps/Supraworld.umap`.
* Extract png (hdr) with FModel, `Supraworld/Plugins/Supra/PlayerMap/Content/Textures/T_SupraworldMap*.uasset`.
* Use scripts int the `scripts` directory to make tiles and gzip the map (github doesn't allow files larger than 100M).
* You can also use my [CUE4Parse.CLI](https://github.com/joric/CUE4Parse.CLI) to extract assets (see [export_assets.cmd](https://github.com/joric/supraworld/blob/main/scripts/export_assets.cmd)).
* You can generate mapping file from UE4SS GUI console: Dampers - Generate .usmap file (see [SupraTools](https://github.com/joric/SupraTools/wiki#development) for details).

## Versions

The map has versioning (bottom of the screen). I update notable public releases only.

* You can also track updates here: https://store.steampowered.com/news/app/1869290?updates=true
* Full history and patchnotes are here (time in UTC): https://steamdb.info/app/1869290/patchnotes/ 

## References

* Supraland wiki: https://github.com/joric/supraland/wiki
* Maps wiki: https://github.com/joric/maps/wiki
* Community maps: https://supragamescommunity.github.io/maps/
* Steam: https://store.steampowered.com/app/1869290/Supraworld/
* Supraland Discord: https://discord.com/invite/6Fjhjxhtvp
* UE5.6 .sav parsing issue: https://github.com/trumank/uesave-rs/issues/80
* Jonathan Blow plays Supraworld: https://youtu.be/xgANFB85J2Q
* SupraTools wiki: https://github.com/joric/SupraTools/wiki