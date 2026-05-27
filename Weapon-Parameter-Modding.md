# Weapon Parameter file structure
8 byte header, with the first 4 bytes being 46 55 50 00 and the rest being 02 00 00 00.  <br>
All files are located in Romfs\nativeNX\arc\player\quest\wXX.arc\player\param

## Greatsword Parameters (w00)

Offset | Length | Parameter
-- | -- | --
+76/80/84 | float32 | Lions Maw I/II/III damage modifier
+140/144/148 | float32 | Brimstone Slash frames to charge level 1/2/3
+152 | float32 | Brimstone Slash max charge time
+156 | float32 | Brimstone Slash striker charge modifier (higher value means lower charge time)

## Sword and Shield Parameters (w01)
Offset | Length | Parameter
-- | -- | --
+20 | byte | Chaos Oil + Minds Eye Oil sharpness restoration
+48/52/56 | float32 | Chaos Oil I/II/II duration in frames
+72/76/80/84 | float32 | Affinity Oil effect
+88/92/96/100 | float32 | Stamina Oil Exhaust effect
+104/108/112/116 | float32 | Stamina Oil KO effect
+120/124/128/132 | float32 | Destroyer Oil effect
Oil effect order is Chaos Oil I/II, Chaos Oil III, Regular/Stack with I/II, and Stack with III
## Hammer Parameters (w02)
* Provoke I/II/III duration in seconds (+72/76/80, float32)
* Provoke defense boost (+88, float32)
* Impact Press duration in frames (+92/96/100, float32)
* I know you can also change how high you bounce with aerial hammer but I don't remember where that's saved

## Lance Parameters (w03)
* Enraged Guard duration in frames (+68/72/76, float32)
* Enraged Guard raw modifier (+84/88/92, float32)
* Healing Shield duration in frames (+96/100/104, float32)
* Healing amount might also be here

## Heavy Bowgun Parameters (w04)
* Gunpowder Infusion amount (+32/36/40, byte)
* Gunpowder Infusion raw modifier (+84, float32)
* Guns Blazing duration in frames (+88/92/96, float32)
* HBG hidden damage modifier? (+104, float32), not tested but matches up with the actual value
* Adept Power Reload duration in frames (+112,  float32)
* Valor Power Reload duration in frames (+116,  float32)
* Valor Siege max speed (+128,  float32)
* Valor Siege ramp up speed (+132,  float32)
* Valor Siege initial speed (+136,  float32)
* Valor Power Reload valor gauge generation modifier (+140,  float32)
* Aerial Power Reload duration in frames (+148,  float32)
* Power Reload raw modifier (+172,  float32)

## Light Bowgun Parameters (w06)
* Rapid Fire Rain number of shots (+28/32/36, byte)
* Charge Shot number of shots (+40/44/48,  byte)
* Long Barrel raw modifier? (+60,  float32), not tested but matches up with the actual value, could also be Power Reload modifier, but since they are the same they might share a value
* Adept Power Reload duration in frames (+64,  float32)
* Valor Power Reload duration in frames (+164 or +168,  float32)
* Valor Power Reload valor gauge generation modifier (+172, float32)
* Aerial Power Reload duration in frames (+192, float32)
* LBG hidden raw modifier is also here but haven’t ID’d that as there is more than one value that matches up, I’ll test that and the other values Im unsure about later

## Long Sword Parameters (w07)
* Unhinged Spirit duration in seconds (+60/64/68, float32)
* Devouring Demon duration in seconds (+84/88/92,  float32)
* Devouring Demon raw modifier (+108/112/116,  float32)
* Valor Aura raw modifier (+156, float32)
* Couldn't find the modifiers for the other auras in this file

## Switch Axe Parameters (w08)
* Demon Riot duration (+68/72/76,  float32), for some reason it's saved as x*10/6, with x being the value in the file
* Demon Riot effect (+80/84/88, float32)
* Tempest Axe move speed modifier (+116,  float32)
* Tempest Axe duration in seconds (+136/140/144,  float32)
* Power Phial raw modifier (+148,  float32)
* Element Phial element modifier (+152,  float32)
* The other effects of Tempest Axe are also here but still have to ID them

## Gunlance Parameters (w09)
* Wyvernsfire cooldown (+112,  float32)
* Wyvernsfire cooldown with artillery expert (+118,  float32)
* Heat Gauge overheat cooldown (+124, float32)
* Dragon Breath duration in frames (+132/136/140,  float32)
* Valor Rapid Shelling modifiers (+172/176/180/184/188,  float32), last value applies to 5th and 6th shelling
* Valor Full Burst modifiers (+192/196/200/204/208/212,  float32)
* Heat Gauge depletion over time is also here but not ID’d

_Following values are saved in pl_w09_000.496F8F22 (make sure it has that extension because there is another file with the same name but different extension), located in the arc\shell\pl\w09.arc\shell\pl\pl_w09_000 folder._

* Long Wyvernsfire modifier (+20,  float32)
* Wide Charged Shelling modifier (+24,  float32)
* Normal and Long Charged Shelling modifier (+28,  float32)
* Normal Full Burst modifier (+32,  float32)
* Long Full Burst modifier (+36,  float32)
* Wide Full burst modifier (+40,  float32)

## Bow Parameters (w10)
* Haste Rain duration in frames (+56/60/64, float32) 
* Blade Wire duration in frames (+68/72/76, float32)
* Valor Power Shots modifiers (+124/128,  float32)
* Charge Valor generation modifier (+132/136/140/144)
* Charge Alchemy generation modifier (+152/156/160/164,  float32)
* Arc Shot raw modifier (+168/172/176, float32)
* You can also change how far you go with aerial bow shots but I don't remember where that's saved
* Couldn't find charge modifiers in this file or the shell parameter file

## Dual Blades Parameters (w11)
* Wolf's Maw duration in frames (+140/144/148,  float32)
* Wolf’s Maw additional strike damage (+164/168/172,  float32)

## Hunting Horn Parameters (w12)
* Harmonize duration in frames (+32/36/40,  float32)
* Invigoration duration in frames (+64/68/72,  float32)

## Insect Glaive Parameters (w13)
* Red Extract duration (+32,  float32)
* Orange Extract duration (+36,  float32)
* White Extract duration (+40,  float32)
* Triple Up duration (+44,  float32)
* Swarm duration in frames (+52/56/60, float32)
* Extract Hunter Triple Up duration (+68/72/76,  float32)
* Bug Majeure duration in frames (+108/112/116,  float32)

## Charge Blade Parameters (w14)
* Yellow Shield raw modifier (+40,  float32)
* Non Striker Red Shield raw modifier (+44,  float32)
* Striker Red Shield raw modifier (+48,  float32)
* Blue Shield raw modifier (+52,  float32)
* Limit Breaker duration in frames (+96/100/104,  float32)
* Healing Phials duration in frames? (+108,  float32), not tested but only value that matches up

## Palico Parameters (w15)
_Following values are saved in ot000_cmn, located in the arc\shellotl\com.arc\shell\otl\ot000 folder_
* Charged Boomerangs damage modifier (+80, float32)
* Piercing Boomerangs ailment modifier (+96, float32)
