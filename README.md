<div align="center">

<!-- title -->

<!--lint ignore no-dead-urls-->

# Awesome NBT 
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<!-- subtitle -->

The curated list of awesome things related to Minecraft's NBT and Component data.

<!-- description -->

The Named Binary Tag (NBT) is a tree data structure used by Minecraft in many save files to store arbitrary data.

</div>

<!-- TOC -->
<!--lint disable awesome-toc-->
## Contents
- [Viewing & Editing](#viewing--editing)
  - [Mods](#mods)
  - [Plugins](#plugins)
  - [Websites](#websites)
  - [Software](#software)
- [Item/Command Generators](#itemcommand-generators)
  - [Mods](#mods-1)
  - [Websites](#websites-1)
- [Quality of Life](#quality-of-life)
  - [Mods](#mods-2)
- [NBT Storage/Collections](#nbt-storagecollections)
  - [Mods](#mods-3)
  - [Software](#software-1)
  - [Collections](#collections)
- [Development](#development)
  - [Libraries](#libraries)
  - [Documentation](#documentation)
- [Related Tools](#related-tools)
- [Communities](#communities)
  - [Minecraft Servers](#minecraft-servers)
  - [YouTube Channels](#youtube-channels)
- [Follow](#follow)

Emoji Legend:
- `⭐` Recommended/Actively Maintained
- `🔹 <version>` Latest version it works on
- `⛔` Closed Source
- `💲` Paid
- `🤖` Vibecoded/AI Generated
- `🔸 <caveat>` Other caveat (Stale, Windows only, …)
<!-- CONTENT -->
<!-- Use tags like `🔸 Outdated` to indicate project status-->

## Viewing & Editing
### Mods
- `⭐` [Item Editor - Component & NBT](https://modrinth.com/mod/item-editor) / [Discord](https://discord.gg/FaxbR9eEFW) - Client-side item, component and NBT editor for Fabric. Customize held items, edit NBT data, and modify item components via an extensible GUI.
- `⭐` [NBT Autocomplete](https://modrinth.com/mod/nbt-autocomplete) - Provides tab completion for NBT data in commands and select other mods.
- `⭐` [Component Viewer](https://modrinth.com/mod/component-viewer) - View and copy components of any item stack.
- `⭐` [NBT Editor - NebulaJinxed Port](https://modrinth.com/mod/nbteditor-port) - A fork of NBT Editor providing immediate support for newer versions, until the original is updated.
- `⭐` `🔹 1.21.4` [NBT Editor](https://modrinth.com/mod/nbt-editor) / [Discord](https://discord.gg/PzeYTbEZjn) - Historically one of the most popular in-game NBT Editors, with a fully featured GUI, and many useful utilities.
- [CAD Editor](https://modrinth.com/mod/cad-editor/) - Component And Data Editor, a modern continuation of IBE.
- [Infinity Item Editor: re](https://modrinth.com/mod/infinity-item-editor-re) - An independent remake and modern continuation of Infinity Item Editor.
- `🔹 26.2` [AnkiNBT](https://modrinth.com/mod/ankinbt) / [Discord](https://discord.gg/Vy4Fu9YsnS) - Client side NBT/Component editor with a modern UI, tree-based editing and simple item creation.
- `🔹 1.21.11` [In-Game NBTEdit Reborn](https://modrinth.com/mod/nbtedit-reborn/) / [Discord](https://discord.gg/Q6zuDWDHJV) - Edit any NBT tags in-game via a GUI. Modern continuation of In-Game NBTEdit.
- `🔹 1.21.10` [Dynamic In-Game NBT Editor](https://modrinth.com/mod/dine/) - Update NBT for multiple Entities and Block Entities dynamically.
- `🔹 1.20.4` [IBE Editor](https://modrinth.com/mod/ibe-editor) / [Discord](https://discord.gg/EZP83PnahG) - Simple GUI Mod to edit an item, a block or an entity in your current world.
- `🔹 1.12.2, 1.16.5` [Infinity Item Editor](https://www.curseforge.com/minecraft/mc-mods/infinity-item-editor) - Editor with customized GUIs for nearly all items.
- `⛔` [Cactus Mod](https://modrinth.com/mod/cactus/) / [Discord](https://discord.gg/fA48RXQ6B3) - Provides tree and SNBT based NBT Editors, among other utilities.
- `⛔` `🔹 1.21.8` [Easy NBT Editor](https://modrinth.com/mod/easy-nbt-editor) - An easy-to-use GUI based NBT Editor.

### Plugins
- [ItemEdit](https://modrinth.com/plugin/itemedit) - Powerful, user-friendly tool for editing and managing Minecraft items.
- `🔹 1.18.x` [PowerNBT](https://www.spigotmc.org/resources/powernbt.9098/) / [GitHub](https://github.com/flinbein/PowerNBT) - Command-based in-game NBT editor for Bukkit servers.

### Websites
- [Item Component Viewer](https://far.ddns.me/item) - Simple viewer and editor, showing components in JSON, SNBT and `/give` command format.
- [Dovetail](https://offroaders123.github.io/Dovetail/) / [GitHub](https://github.com/Offroaders123/Dovetail) - A cross-platform NBT editor built on the web. 
- [NBT Minifier](https://autocompressor.net/tools/nbt-minifier) / [Discord](https://discord.gg/8afxgEpxH4) - An _extremely_ experimental tool to "minify" NBT data by removing or shortening unnecessary and verbose data.
- [NBT2Components](https://misode.github.io/nbt2components/) / [GitHub](https://github.com/misode/nbt2components) - A simple website to convert pre-1.20.5 NBT data to the new Component system.
- `🔸 Stale` [webNBT](https://irath96.github.io/webNBT/) / [GitHub](https://github.com/iRath96/webNBT) - An HTML5-based NBT file editor.

### Software
- `⭐` [NBT Workbench](https://github.com/RealRTTV/nbtworkbench) - The spiritual successor to NBT Studio, rewritten in Rust with many more features and support for newer versions.
- [NBT Studio](https://github.com/tryashtar/nbt-studio/) - A tree-based NBT Editor, the spiritual successor to NBTExplorer.
- [jdNBTExplorer](https://codeberg.org/JakobDev/jdNBTExplorer) - A minimal tree-based NBT Editor, inspired by NBTExplorer.
- `🔸 Stale` [NBT Explorer](https://github.com/jaquadro/nbtexplorer) - Graphical NBT editor for all Minecraft NBT data sources.

## Item/Command Generators
### Mods
- [Armor Stands](https://modrinth.com/mod/armor-stands) - Place, pose, and dress armor stands with an easy-to-use UI.
- `🔹 26.2` [FZMM](https://modrinth.com/mod/fzmm) / [Discord](https://discord.gg/mwBRwXmE63) - A wide array of niche utilities, including Head Generator, ImageText, Head Gallery, Banner Editor, and more.

### Websites
- `⭐` [MCStacker](https://mcstacker.net/) / [Discord](https://discord.gg/WCb6GNf) - Command/NBT generator, with support for every Minecraft version above 1.7.
- `⭐` [Command Generator IDE](https://command-generator-ide.dev/) - Command generator for virtually every command in Minecraft 1.21.11+, plus an Image-To-Text generator.
- `⭐` [Command Block Assembler](https://far.ddns.me/cba/) - Assembles the given list of commands into a single command or spawn egg.
- `⭐` [Piggo's Minecraft Converters](https://piggopotamus.github.io/index.html) - Converts Schematics, Images/GIFs, and Music into commands for items.
- [GamerGeeks](https://www.gamergeeks.net/apps/minecraft/) - Command/NBT generators; Very similar to MCStacker, but with a more modern look.
- [MCUtils](https://mcutils.com/) / [Discord](https://discord.gg/HvPARrr55x) - A collection of utilities, many related to NBT.
- [Minecraft 1.20.5+ Image-To-Text](https://autocompressor.net/tools/mc-image-text) - An advanced tool to convert Images to Loreart, while preserving quality and minimizing size.
- [ArmorStand (Haselkern)](https://haselkern.com/Minecraft-ArmorStand/) - Generates a summon command, to summon an armorstand in a desired pose.
- [Minetrim](https://minetrim.com/) - Armor Trim generator, with previews and `/give` commands.
- [Misode](https://misode.github.io/) - A collection of datapack-oriented generators, several of which are useful for item-making.

## Quality of Life
### Mods
- `⭐` [Lumen Tooltips](https://modrinth.com/mod/tooltips) / [Discord](https://discord.gg/FaxbR9eEFW) - Expands item tooltips with various utilities like previews, peeks and scrollability, alongside protection against the Decimator (Translate Crash) exploit.
- [Better Command Block UI](https://modrinth.com/mod/bettercommandblockui/) - Provides a more usable Command Block UI.
- [NBT Copy](https://modrinth.com/mod/nbt-copy) - Adds a copy button for the `/data get` command output.
- `🤖` [NBT For Give](https://modrinth.com/mod/nbt-for-give) - Copy any item as a precise /give command, inspect its components, or restore it from clipboard.
- `🤖` [NBT2Summon](https://modrinth.com/mod/nbt2summon) - Copy mob NBT into ready-to-use Minecraft commands or into .txt or .mcfunction files.
- `🔹 26.1.2` [Command Block IDE](https://modrinth.com/mod/command-block-ide) - Replaces the command block GUI to allow editing multiple command blocks at once.
- `🔹 1.21.4` [CFX](https://modrinth.com/mod/cfx) - Patches certain hazardous exploits.
- `⛔` `💲` `🔸 Windows OS Only` [Mitoky's Utility Mod](https://utilitymod.mitoky.com/) - Anti-Crash mod, with some additional utilities.

## NBT Storage/Collections
### Mods
- `⭐` [Librarian](https://modrinth.com/mod/librarian) - Paginates the hotbar system to allow for effectively infinite item storage.

### Software
- `⭐` [NBT-Database](https://github.com/mega12345mega/NBT-Database) - Store NBT entries in an SQLite database.

### Collections
- `⭐` `🔹 26.3` [NBT Library](https://kadthehunter.github.io/NBT-Library/) / [GitHub](https://github.com/KadTheHunter/NBT-Library) - A collection of hotbar files intended for use with Librarian.
- `🔹 1.21.5` [The Shulker Archives](https://kadthehunter.github.io/ShulkerArchives/) / [GitHub](https://github.com/KadTheHunter/ShulkerArchives) - A map-based collection of Kits, Items and Books.
- `🔹 1.19.4` [The Shulker Archives - Legacy](https://kadthehunter.github.io/ShulkerArchives-Legacy/) / [GitHub](https://github.com/KadTheHunter/ShulkerArchives-Legacy) - A collection of `.nbt` files for use with NBT Editor.

## Development
### Libraries
- `🔸 Java` [ens-gijs/NBT](https://github.com/ens-gijs/NBT) - A Java implementation of the NBT protocol, including a way to implement custom tags.
- `🔸 JavaScript` [NBTify](https://github.com/Offroaders123/NBTify) - A library to read and write NBT files on the web, inspired by Prismarine-NBT.
- `🔸 JavaScript` [Prismarine-NBT](https://github.com/PrismarineJS/prismarine-nbt) - A JavaScript parser and serializer for NBT archives.
- `🔸 Rust` [fastNBT](https://github.com/owengage/fastnbt) - Fast serde serializer and deserializer for Minecraft's NBT and Anvil formats.
- `🔸 Spigot/Paper` [Item-NBT-API](https://github.com/tr7zw/Item-NBT-API) - Add custom NBT tags to Items/Tiles/Entities without NMS.
- `🔸 Skript` [SkBee](https://github.com/ShaneBeee/SkBee) - Skript addon that aims to add more useful elements, like NBT and Block Data.

### Documentation
- [NBT Format](https://minecraft.wiki/w/NBT_format) - Official minecraft.wiki page for the NBT Format.
- [Data Component Format](https://minecraft.wiki/w/Data_component_format) - Official minecraft.wiki page for the Data Component Format.
- [mcmeta](https://github.com/misode/mcmeta) - Processed, version controlled history of Minecraft's generated data and assets.

## Related Tools
- [ImageToBlocks](https://imagetoblocks.com/image-to-minecraft-pixel-art/) - Converts images into block layouts, with options for floor/wall alignment, material lists, and various exports.
- [Minecraft Pixel Art](https://minecraft-pixel-art.com/editor/blueprint) - Converts images into block blueprints with material lists, Java structure NBT and command exports.
- [MapartCraft](https://rebane2001.com/mapartcraft/) - Generates mapart from an image, exportable as a `.nbt` file.
- [Minecraft-Heads](https://minecraft-heads.com/) - Database of custom minecraft player heads and armorstands.
- [MCA Selector](https://github.com/querz/mcaselector) - Tool to select chunks from Minecraft worlds, for deletion, export, or editing of their NBT data.

## Communities
### Minecraft Servers
- `⭐` [NBT Archives](https://discord.gg/ZhJyamzvvE) - The largest public collection of NBT items. IP: `play.nbtarchives.net`.

### YouTube Channels
- [Kiwi Joe](https://www.youtube.com/@Kiwi_Joe/shorts) - Short-form content creator with a focus on Commands/NBT.

<!-- END CONTENT -->

<!--lint disable list-item-bullet-indent-->
## Follow

<!-- list of people worth following on social sites (Twitter, LinkedIn, GitHub, YouTube etc.) -->

- Kaddicus
  - GitHub: [@KadTheHunter](https://github.com/KadTheHunter)
  - NameMC: [@Kadalyst](https://namemc.com/profile/Kadalyst.2)

- txsla
  - GitHub: [@Tesla6426](https://github.com/Tesla6426)
  - NameMC: [@_txsla](https://namemc.com/profile/_txsla.1)
  - X: [@tesla6739](https://x.com/tesla6739)

## Contributing

[Contributions of any kind welcome, just follow the guidelines](CONTRIBUTING.md)!

Discussion and suggestions happen in the awesome-nbt category on the [Kad's Flagship](https://discord.gg/gvY4rYTgMa) Discord server; issues and PRs go here on GitHub.

### Contributors

[Thanks goes to these contributors](https://github.com/KadTheHunter/awesome-nbt/graphs/contributors)!
