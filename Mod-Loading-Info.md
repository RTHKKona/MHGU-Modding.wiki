## How mods are loaded:
Mods are loaded via the Atmosphere-style LayeredFS where file replacements into the /romfs/ directory are loaded instead of the original game's assets. But now with Fexty's Forge plugin loading implementation alongside Rokk's Partial-Arc-Support plugin, modifications are no longer required to be entire arc files and can be strictly the edits. Handburger's (me!) arcBarber tool can then be used to turn any romfs mods to strictly the edits 

[dreamSort](https://github.com/RTHKKona/dreamSort), my mod manager for Ryujinx, Eden and the Recomp, bundles it with its Fade, Clippers, Trim, Regrow and Comb cuts. Trimmed mods need Partial Arc Support (`morerokk/partial-arc-support`) on Switch and emulators, whereas the Recomp merges partial arcs on its own and never needs it.
On emulators and CFW, Hacks are placed in the appropriate LayeredFS directory for the game's Title ID. MHGU's title ID is 0100770008DD8000, which is the folder LayeredFS keys on. The 1.4.0 build ID is FB08F1D20FD1204F - that one is *not* a title ID, it's what cheat files and Ryujinx `enabled.txt` entries are keyed by.


The usual files include:
* Adjustments and New Content via romfs, where .arc (Capcom Archives) encapsulate the internal game files
* exefs files that adjust the game functionality (multiple exefs mods are generally not recommended due to compatibility difficulties)
* .ips code patching files (plus .pchtxt on the Recomp; both can be toggled individually under `exefs/`, off means moved to `exefs/disabled/`)
* .nro Forge plugins (plugin-only mods can be toggled individually too, off means moved to `disabled/`)
* .dll Engine Modules (.so on Linux/macOS Recomp builds)

***
Both Emulators (and by proxy hardware CFW) and Recomp utilize Forge and LayeredFS to load assets, however Recomp have the unique capacity to use engine modules that adjust the recomp itself via .dll files. Engine modules live in `engine_modules/<name>/<name>.dll` and only load when `engine_modules/enabled.txt` lists the folder, in file order. dreamSort writes that list and never enables a module for you.

Enablement differs per runtime:
* Ryujinx: mods are toggled by the folder name inside `mods/contents/0100770008DD8000` - an `NN_` prefix means on and sets the load position, a `~` prefix means off - plus the `enabled` flag in `games/0100770008DD8000/mods.json`. The `enabled.txt` on Ryujinx is only the cheat list under `cheats/`, one `<BuildID>-<name> Cheat` line per enabled block.
* Eden: `load/0100770008DD8000` uses the same `NN_` numbering, disabled mods are parked as folders in `disabled_mods/` (cheats in `disabled_cheats/`), no list file.
* Morerokk's Recomp: `mods/load_order.txt`, one mod folder per line, first to last. Engine modules use `engine_modules/enabled.txt` as above. A folder added later that is neither listed nor marked off loads after the listed ones.

***
In terms of romfs file additions - ordering for Recomp and Eden load where later mods override older mods that adjust the same files. Eden's order is the `NN_` prefix, Recomp's is the line order in `load_order.txt`. Whereas Ryujinx is First In and blocks any repeats afterwards that attempt to load the same file. i.e buh.arc is loaded and then another mod that tries to load buh.arc is ignored entirely.

On the Recomp, two mods sharing an .arc that touch different entries are merged entry-by-entry and aren't a conflict at all; only entries both mods actually changed count, and the later mod's version wins those.

For standalone .nro plugins their load order generally speaking is irrelevant. The only exceptions are if it is itself a dependency for mods afterwards then the plugin should be loaded earlier to prevent mod loading failure. dreamSort therefore parks plugin-only mods at the tail of `load_order.txt`, and only pulls one ahead of a mod when the manifest asks for it (`load.after` / `load.before`) - so a plugin that has to load early needs that rule or it lands last.
