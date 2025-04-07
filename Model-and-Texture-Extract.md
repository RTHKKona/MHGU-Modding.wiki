# WIP

### Things we know
* arc extraction is via kuriimu2
* mod to gltf is via revillib
* gltf to mod doesnt exist
* mod to mod is with 3dsmax 2012 import/export tool 
* tex to png is with kuriimu2 or noesis (with silvris' python script) or a megaman11 script I found for quickbms
* png to tex doesn't exist (?)
* tex to tex(modded) is with kuriimu2 direct import with png
* lmt is visible through 2017 predatorcz 3dsmax tool (but no exporter)

### Things to learn
* gltf/glb to mod
* mrl editing (?)
* native png to tex
* gltf/glb to lmt
***


## Getting Models

* 1. Get romfs
* 2. Use Kuriimu2 to extract arc with the MT ARC plugin within kuriimu
* 3. Copy your original arc file containing what you want. 

***

Enemies will be within arc/enemy/, weapons will be within their own sub-folder /arc/weapon/w**/, armour pieces are in /arc/player/com/(gender)/(number of armour), hair is in /(gender)/

***

* 4. .mod files are models, .mrl are material data files, .lmt are animations
* 5. ???

## Getting Textures

* 1. Get romfs
* 2. Use Kuriimu2 to extract arc with the MT ARC plugin within kuriimu2
* 3. Copy your original arc file containing what you want. 
* 4. Open .tex files with Noesis[with Silvris python script] OR Kuriimu2 embedded viewer OR Megaman 11 QuickBMS script
* 5. Export as PNG
* 6. Edit as PNG
* 7. Open Kuriimu2 and navigate to relevant arc, replace the .tex with the .png with an import. A green bar at the bottom should fill to show conversion.
* 8. Save your modified .arc, place into game



