Welcome to the supraworld wiki! Also see my [Supraland](https://github.com/joric/supraland/wiki) and [Maps](https://github.com/joric/maps/wiki) wikis. Also see [[Modding]] and [[Playthrough]] articles.

The map was updated to 10596 (8 April 2026). The markers are preparsed until I learn to read large (> 1 GB) maps from gzip.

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
* Since 10596 you can upload .sav file (save loader uses regexps for now).

The `.sav` uses 3rd party plugin's struct with native serialization, see [#80](https://github.com/trumank/uesave-rs/issues/80). There's also `SaveGame.json` in the same folder.

* _Json is an exact copy of the savegame. We essentially save  it twice atm. Json is just easier for debug purposes. But takes longer to read/write. so we dont use it for gameplay_ ([Malte](https://discord.com/channels/411867412045103104/569634940329787452/1411368362772267199)).

According to `Supraworld/Plugins/Supraworld.json` the custom save plugin is called "Dynamic Save" by [Dream Seed](https://dreamseed.games/plugins/), possibly orginated from this: https://github.com/BenVlodgi/UE-ValueStorePlugin

* The JSON savefile has human-readable `TotalProgress_Stats`, you may try finding missing progress ([script](https://github.com/joric/supraworld/blob/main/scripts/progress.py)).

**Upd.** JSON saves were apparently removed in 9016, so you're limited to older versions (probably 7925 still has it) until I finish the "Dynamic Save" plugin deserializer. I'd really recommend [SupraTools](https://github.com/joric/SupraTools/wiki/) minimap feature, it's really handy, better than an online map. 

**Upd.** Slightly related, GVAS can serialize UE5.4 property tags now: https://github.com/localcc/gvas/issues/134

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
* Community maps: https://supragamescommunity.github.io/maps/
* Steam: https://store.steampowered.com/app/1869290/Supraworld/
* Supraland Discord: https://discord.com/invite/6Fjhjxhtvp
* Maps wiki: https://github.com/joric/maps/wiki/
* UE5.6 .sav parsing issue: https://github.com/trumank/uesave-rs/issues/80
* Jonathan Blow plays Supraworld: https://youtu.be/xgANFB85J2Q
* SupraTools wiki: https://github.com/joric/SupraTools/wiki