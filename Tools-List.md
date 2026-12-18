# **Primary Tools**
* Kuriimu2 (FanTranslatorsInternational)
  > [Kuriimu2 Download](https://github.com/FanTranslatorsInternational/Kuriimu2/releases/)
  >
  > Used for .arc opening, .tex export, .arc recompression. You will need .Net Desktop Runtime 3.1.6 to run this! [Here](https://dotnet.microsoft.com/en-us/download/dotnet/3.1)
  >
  > [SaladSoftware Kuriimu2 Fork](https://github.com/RTHKKona/SaladSoftware) Or [SaladSoftware exe (on GameBanana)](https://gamebanana.com/tools/19745)
  >
  > I made a Python fork specifically with what I wanted from Kuriimu2.
  > Do note that the actual .arc decompression and all of the actual processing was directly from Kuriimu2 and I do not take credit for that. The only things I added were the dark mode, highly-improved batch injection/extraction functionality, a log to view the backend, and UI.
  >
* Pax Arc Explorer (Paxlord)
  > [Pax Arc Explorer Github](https://github.com/Paxlord/pax_arc_explorer)
  > A new dark-mode .arc file explorer. An alternative to Kuriimu2 and SaladSoftware.
  >
* Latest Python 3.*
  > [Python Download](https://www.python.org/downloads/) Needed for some programs.
  > Some programs require 2.7 (dasding mhtools)
* 010 Editor/HxD
  > [HxD Download](https://mh-nexus.de/en/downloads.php?product=HxD20) Needed for editing hexcode directly
  > 010 Editor is recommended for applying templates onto data
* Switch Emulator/Modded Switch
  > Required for using mods in any capacity.
  > We will not be providing these for piracy concerns.

## Audio
* Handburger Modkit - IFRIT
  > [IFRIT Github Page](https://github.com/RTHKKona/HBMK-IFRIT) ; [HBMK-IFRIT](https://gamebanana.com/tools/17846) Used for .opus and .mca creation and modification.
* Audacity ; ffmpeg
  > For working with .wav files and finding sample values, loop start and end points.

## Models
* MHGU SkinLoader Blender Addon (Morerokk/Rokk)
  > [Github Repo](https://github.com/morerokk/mhgu-skinloader-blenderexportplugin)
  > A Blender add-on that turns a humanoid model (FBX, glTF/GLB, VRM, XNALara/XPS, Valve SMD, or a .blend) into a skin for [Skin Loader](https://gamebanana.com/mods/744723), the Monster Hunter Generations Ultimate mod that shows a custom model on your hunter. It works on Nintendo Switch, Eden, Ryujinx and MHGURecomp.

* MT Framework CrossPlat (yssazsj) — *last updated 2026-07-17*
  > [MT_Framework_CrossPlat Github](https://github.com/yssazsj/MT_Framework_CrossPlat)
  > Blender add-on for importing **and exporting** `.mod` models for MH3G, MH4G and MHXX/GU. Auto-detects format; supports vertex weights, UVs, normals and tangents. AI-assisted project, work in progress.
* MT Framework Blender Importer (axestyra) — *last updated 2026-06-27*
  > [mt-framework-blender Github](https://github.com/axestyra/mt-framework-blender)
  > Blender 3.0+ add-on. Imports `.mod` geometry, skeleton, skin weights, UVs and normals, `.lmt` skeletal animation, and binds textures from the `.mrl` material file. Supports `.mod` versions 230 and 231. **Import-only** — no write-back to the game format.
* Revilib .mod to .gltf (PredatorCZ)
  > [Revillib Github](https://github.com/PredatorCZ/RevilLib)
  > MT Framework / RE Engine library and CLI. `mod_to_gltf` converts `.mod` -> `.glb`; `lmt_to_gltf` batches `.lmt` animations onto the model via a `batch.json` and outputs an animated `.glb`.
* RevilMax (PredatorCZ)
  > [RevilMax](https://github.com/PredatorCZ/RevilMax) used for lmt files for MT Framework. 3ds Max (2010-2021) importer for MT Framework / RE formats.
* Autodesk 3DSMAX 2012
  > Current MHGU Plugin for mod import and export. [MT Framework MHGU.zip](https://github.com/user-attachments/files/19524545/MT.Framework.MHGU.zip)
* Autodesk 3DSMAX 2017 SP3
  * MTFramework Tools by Lukas C
  > [MT Framework Tools Download](https://www.dropbox.com/s/4ufvrgkdsioe3a6/MT%20Framework.mzp?dl=0) Used for model, animation import and Simple IK creation. Tool is written under 3ds max 2017 SP3 however it should work for older versions as well.
* MH-Tools-and-Scripts (Silvris) — *last updated 2024-05-25*
  > [MH-Tools-and-Scripts Github](https://github.com/Silvris/MH-Tools-and-Scripts)
  > Miscellaneous scripts and tools spanning the Monster Hunter series (MH1-GU, Frontier, World, Generations Ultimate).

### Appearance Mod Toolkits (Bilibili, AI-assisted)
* MT_tools (岛子乐) — *2026-11-28*
  > [MHGU-人物外观mod制作工具 MT_tools (Bilibili)](https://www.bilibili.com/video/BV1KR1KzfE42/)
  > AI-assisted Blender toolkit for making MHGU character appearance mods. Design: you hand the MTtools folder plus your model / motion files to an AI and it builds the mod from a bundled skill. Requires Blender (3.0.1 recommended). Download: [lanzout.com/b01i62e1cb](https://wwbhx.lanzout.com/b01i62e1cb) (password `Daze`); older build: [lanzout.com/b01i61ukha](https://wwbhx.lanzout.com/b01i61ukha) (password `Daze`).
* MHGU 外观工坊 / Appearance Workshop (坏実) — *beta, 2026-11-19*
  > [MHGU外观工坊测试版 (Bilibili)](https://www.bilibili.com/video/BV13xs86NE8B/)
  > Beta tool aimed at letting anyone make model mods simply; author states it is unfinished ("希望大佬完善") and no GitHub repo exists. Related demo of free weapon/armor transmog awaiting the workshop's completion: [MHGU 自由幻化武器防具](https://www.bilibili.com/video/BV1UoyVz2EG1/). No public download link found — check the video comments / author (UID 50347064) for releases.
* MHGU 人物替换防具MOD skill (幼刀CDD) — *2026-10-17*
  > [防具替换人物mod制作SKILL (Bilibili)](https://www.bilibili.com/video/BV1HeJi6sEnw/)
  > AI skill package for armor-to-character replacement mods in MHGU (works with small files, e.g. MMD models).

## Text
* GMD Library and Parsing (beeequeue)
  > Beeequeue's [gmd tool](https://github.com/beeequeue/gmd) is a TypeScript/Node.js library and CLI for parsing and serializing GMD files for the MT Framework engine, specifically for MHGU.

## Textures
* SoupTextures (Handburger / RTHKKona) — *last updated 2025-10-25*
  > [SoupTextures Github](https://github.com/RTHKKona/SoupTextures)
  > GU-only MT Framework 2.x `.TEX` texture handler. Imports `.TEX` / PNG / DDS and exports to PNG or `.TEX`. Replaces the old Kuriimu / Noesis `.tex` workflow for GU.
* MHGU-Texture-Tool (Luckyguess-0) — *last updated 2022-09-11*
  > [MHGU-Texture-Tool Github](https://github.com/Luckyguess-0/MHGU-Texture-Tool)
  > Batch texture replacer that scans a `NativeNX` dump for textures matching the replacement filenames.
* Adobe Photoshop/Gimp
  > Needed for removing the alpha layer from png, and editing

## Game Data
* Titanbreak Suite (Handburger / RTHKKona) — *last updated 2026-01-05*
  > [Titanbreak-Tools Github](https://github.com/RTHKKona/Titanbreak-Tools)
  > GUI suite of binary editors for monster/data files, reading `NativeNX` archive dumps directly. Includes Enrage, HP, Loot (Hagi), Stagger and Resident (RDB) editors.
* xfs2json (Fexty) — *last updated 2025-05-09*
  > [xfs2json Github](https://github.com/Fexty12573/xfs2json)
  > MT Framework XFS binary <-> JSON converter (and back) for MHGU and other MT Framework games.
* MHGU-Save-Tool (Luckyguess-0) — *last updated 2021-09-13*
  > [MHGU-Save-Tool Github](https://github.com/Luckyguess-0/MHGU-Save-Tool)
  > Save management and charm export tool for MHGU.

## Mod Management / Plugins
* dreamSort Mod Manager (Handburger / RTHKKona) — *v7.4.6, 2026-12-12*
  > [dreamSort Github Releases](https://github.com/RTHKKona/dreamSort/releases) ; [dreamSort on GameBanana](https://gamebanana.com/tools/20124)
  > PySide6 mod manager / loader with manifest parsing, load-order control, bulk enable/disable/delete and Recomp integration.
* mhgu-forge / cargo-mhgu-forge (Fexty) — *2.0.0, 2026-11*
  > [mhgu-forge](https://crates.io/crates/mhgu-forge) Rust API for writing MHGU forge plugins; [cargo-mhgu-forge](https://crates.io/crates/cargo-mhgu-forge) cargo subcommand for initializing and building MHGU forge plugins (NRO). Code/plugin framework, not an asset editor.

# Custom Quests
* MHGUQuestEditor (Fexty)
  > [MHGUQuestEditor Download](https://github.com/Fexty12573/MHGUQuestEditor/releases) A custom quest editor for MHGU (WIP)
