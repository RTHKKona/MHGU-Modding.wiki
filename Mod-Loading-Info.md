## How mods are loaded:

Mods are loaded via the Atmosphere-style LayeredFS where file replacements into the /romfs/ directory are loaded instead of the original game's assets. But now with Fexty's Forge plugin loading implementation alongside Rokk's Partial-Arc-Support plugin, modifications are no longer required to be entire arc files and can be strictly the edits. Handburger's (me!) arcBarber tool can then be used to turn any romfs mods to strictly the edits.

On emulators and CFW, Hacks are placed in the appropriate LayeredFS directory for the game’s Title ID. MHGU's 1.4 title ID is FB08F1D20FD1204F.

The usual files include:
* Adjustments and New Content via romfs, where .arc (Capcom Archives) encapsulate the internal game files
* exefs files that adjust the game functionality (multiple exefs mods are generally not recommended due to compatibility difficulties)
* .ips code patching files
* .nro Forge plugins
* .dll Engine Modules


***
Both Emulators (and by proxy hardware CFW) and Recomp utilize Forge and LayeredFS to load assets, however Recomp have the unique capacity to use engine modules that adjust the recomp itself via .dll files.

Mods are enabled on Ryujinx with the `enabled.txt` file, in MHGURecomp its in the /mods/ folder as `load_order.txt` file.

***
In terms of romfs file additions - ordering for Recomp and Eden load where later mods override older mods that adjust the same files. Whereas Ryujinx is First In and blocks any repeats afterwards that attempt to load the same file. i.e buh.arc is loaded and then another mod that tries to load buh.arc is ignored entirely. 
For standalone .nro plugins their load order generally speaking is irrelevant. The only exceptions are if it is itself a dependency for mods afterwards then the plugin should be loaded earlier to prevent mod loading failure.  