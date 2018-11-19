The majority of the content at https://minecraft.gamepedia.com/Tutorials/Creating_a_data_pack is applicable.

However, in 1.12, only functions, advancements, and loot tables are supported.

Moreover, you don't need a world to define data packs with the data packs helper mod. You just need to put data pack contents under `datapacks` directory in the same folder as the `mods` folder, or the game directory.

The data pack you create will apply to ***every world*** you create in the game. The data packs in the general `datapacks` folder will have lower priority than those in `<world save>/data` directories, or the builtin data of the world (in 1.12).

Another advantage offered by the data packs helper mod is that you can compress your data pack into a `zip` file. The content in the zip file should follow the [Folder structure](https://minecraft.gamepedia.com/Data_pack#Folder_structure) defined in the Minecraft wiki. 

| "Vanilla style" folder structure |||||
|---|---|---|---|---|
| (data pack folder/zip) | | | | |
| \|- | pack.mcmeta* | | | |
| \|- | data | | | |
| | \|- | (namespace/mod id)| | |
| | | \|- | advancements  | |
| | | | \|- | (advancement name).json\*\* |
| | | \|- | functions | |
| | | | \|- | (function name).json\*\* |
| | | \|- | loot_tables | |
| | | | \|- | (loot table name).json\*\* |

\* The `pack.mcmeta` file is optional if the data pack is a zip file.

\*\* Each advancement, function, or loot table file can be placed directly in their respective folder but ***sub-folders are also allowed***.

Meanwhile, there are a few acceptable alternatives for easier use of prepared data zips for the vanilla world data directory. All of them are created for preexisting zip files intended for decompression into the world data folder, e.g. [Blaze and Cave's](https://www.planetminecraft.com/texture_pack/blazeandcave-s-advancements-pack-1-12/)  advancement pack [for Minecraft 1.12](http://www.mediafire.com/file/3ipu8sc18xaesi5/BlazeandCave%2527s_Advancements_Pack_1.3.1.zip/file), which uses the second structure below.

| 1. |   |   |   |   |
|---|---|---|---|---|
| (data pack folder/zip) | | | | |
| \|- | pack.mcmeta* | | | |
| \|- | data | | | |
| | \|- | advancements | | |
| | | \|- | (namespace/mod id) | |
| | | | \|- | (advancement name).json\*\* |
| | \|- | functions | | |
| | | \|- | (namespace/mod id) | |
| | | | \|- | (function name).json\*\* |
| | \|- | loot_tables | | |
| | | \|- | (namespace/mod id) | |
| | | | \|- | (loot table name).json\*\* |

| 2. |   |   |   |   |
|---|---|---|---|---|
| (data pack folder/zip) | | | | 
| \|- | pack.mcmeta* | | |
| \|- | advancements | | |
| | \|- | (namespace/mod id) | |
| | | \|- | (advancement name).json\*\* |
| \|- | functions | | |
| | \|- | (namespace/mod id) | |
| | | \|- | (function name).json\*\* |
| \|- | loot_tables | | |
| | \|- | (namespace/mod id) | |
| | | \|- | (loot table name).json\*\* |

\* The `pack.mcmeta` file is optional if the data pack is a zip file.

\*\* Each advancement, function, or loot table file can be placed directly in their respective folder but ***sub-folders are also allowed***.
