Welcome to the supraworld wiki!

* Live map: https://joric.github.io/supraworld/
* Maps wiki: https://github.com/joric/maps/wiki/

UE4SS for UE5.6 has been released Aug 22 (see [#972](https://github.com/UE4SS-RE/RE-UE4SS/issues/972#issuecomment-3215646236)), we can write Lua mods now, read the [[Modding]] article for details.

* The default savefile is located at `%LocalAppData%\Supraworld\Saved\SaveGames\Supraworld\1\SaveGame.json`.
* You can upload game savefile to the Interactive Map to track all secrets. Use map menu in the top left corner.
* The savefile has human-readable `TotalProgress_Stats` nodes so it's possible to find the missing 1% progress there.
* Use `-dx11` game option to disable the "nextgen" renderer.

## Video

[![video Joric's Supraworld Interactive Map](https://img.youtube.com/vi/KjD_c3eYLfo/hqdefault.jpg)](https://youtu.be/KjD_c3eYLfo)

## Misc

* The map is in `Supraworld\Plugins\GameFeatures\Supraworld\Supraworld\Content\Maps\Supraworld.umap`
* The tiles are in `Supraworld\Plugins\Supra\PlayerMap\Content\Textures\T_SupraworldMapV2Q*.uasset`
* The code lock puzzle is random (needs thought reading), there is no point in saving the initial keycode.
* The High achievement (fan launching to the ceiling lamp) was broken (fixed in [0.1.7448](https://store.steampowered.com/news/app/1869290/view/824840894153753190))

## Save

* UE4/UE5 reader can't decode the data, related issue: https://github.com/trumank/uesave-rs/issues/80
* It uses DynamicSave system akin to [Explority Global Save System](https://www.fab.com/listings/0c265f12-70a6-441d-8f7c-fb8ff2cb39e4) ($119.99) and [Hyper Global Save System v3](https://www.fab.com/listings/08e40e79-11e8-4a40-9fc1-93bc8f6a9d3e) ($149.99)
* FModel may have some code to parse it: [CUE4Parse/GameTypes/OtherGames/Objects/Vindictus.cs](https://github.com/FabianFG/CUE4Parse/blob/3f3a5a93a87282e04b36edd374fc46686e376de5/CUE4Parse/GameTypes/OtherGames/Objects/Vindictus.cs#L9)
* There is a json serialization in the save folder: `%LocalAppData%\Supraworld\Saved\SaveGames\Supraworld\1\SaveGame.json`

## References

* Steam: https://store.steampowered.com/app/1869290/Supraworld/
* Supraworld secrets board: https://miro.com/app/board/uXjVIr8BgsA=/
* 100% Achievements Guide https://steamcommunity.com/sharedfiles/filedetails/?id=3550043861