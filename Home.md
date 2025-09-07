Welcome to the supraworld wiki! Also see my [Supraland](https://github.com/joric/supraland/wiki) and [Maps](https://github.com/joric/maps/wiki) wikis. Also see the [[Playthrough]] article.

* Live map: https://joric.github.io/supraworld/
* Source code: https://github.com/joric/supraworld/

UE4SS for UE5.6 has been released (see [#972](https://github.com/UE4SS-RE/RE-UE4SS/issues/972#issuecomment-3215646236)), we can write Lua noclip mods now, read the [[Modding]] article for details.

* Example link to wiki: https://supraverse.fandom.com/wiki/Hay, example backlink: http://joric.github.io/supraworld/#Hay.
* Use `-dx11` game option to disable the "nextgen" renderer. Assign integrated GPU to browser for alt-tabbing.
* The missing 2% in 7708 were "High" and an [Act2 area marked as Act1](https://joric.github.io/supraworld/#SecretVolume_C_UAID_7085C2B20F0E807602_1374729061), the latter has been fixed in 7876.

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

* Extract map with FModel, `Supraworld\Plugins\GameFeatures\Supraworld\Supraworld\Content\Maps\Supraworld.umap`.
* Extract tiles with FModel, `Supraworld\Plugins\Supra\PlayerMap\Content\Textures\T_SupraworldMapV2Q*.uasset`.
* Use scripts int the `scripts` directory to make tiles and gzip the map (github doesn't allow files larger than 100M).

## Misc

* The code lock puzzle is random (needs thought reading), there is no point in saving the initial keycode.
* The [High achievement](https://joric.github.io/supraworld/#SecretVolume_C_UAID_7085C2B20F0E107202_1695829101) via fan/blowgun jump was unintended (fixed in [0.1.7448](https://store.steampowered.com/news/app/1869290/view/824840894153753190)) there are hints in [Miro board](https://miro.com/app/board/uXjVJP8T5Ik=/ "Go get the Thing,  Go to the Place, Go to the other Place,  Press the right Button on your Keyboard/Controller").
* You can soak paint with the sponge suit but it only works with jars, not tubes.

## References

* Maps wiki: https://github.com/joric/maps/wiki/
* Steam: https://store.steampowered.com/app/1869290/Supraworld/
* Supraland Discord: https://discord.com/invite/6Fjhjxhtvp
* Supraworld 100% secrets Miro board V1: https://miro.com/app/board/uXjVIr8BgsA=/
* Supraworld 100% secrets Miro board V2: https://miro.com/app/board/uXjVJOQLGHM=/
* Supraworld "High" research: https://miro.com/app/board/uXjVJP8T5Ik=/
* 100% Achievements Guide https://steamcommunity.com/sharedfiles/filedetails/?id=3550043861
* UE5.6 .sav parsing issue: https://github.com/trumank/uesave-rs/issues/80
* Cheat Engine table: https://www.unknowncheats.me/forum/cheat-engine-tables/713909-supraworld.html
* My Supraworld playlist: https://youtu.be/jJQmjFInclM?list=PLgptlPyT6-j5U_TX4z4h4b79R5ZMH3bPq
* Jonathan Blow plays Supraworld: https://www.twitch.tv/videos/2551474942 https://www.twitch.tv/videos/2552396810 