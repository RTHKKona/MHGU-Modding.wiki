Various Cheat Codes for the game. Codes **always** target MHGU Nintendo Switch game version `1.4.0` unless noted otherwise. Also, these are written in Atmosphère cheat code format. Credits go to the creators of the mentioned cheats. This source just aims to provide this information publicly.

Update 2026/11/12 - These codes are explicitly designed for CFW/Emulators, so compatibility with recompilations are untested and are likely to cause problems as addresses targeted by the cheat codes are not the same as standard Atmosphere GU on accurate platforms.

Use Ctrl-F to search for what you want.

## Blademaster/Gunner Armor Transmog
* **Description:** Allows transmog between blademaster and gunner armor.
* **Author**: Fexty
```
[Blademaster/Gunner Armor Transmog]
04000000 00140E9C E3866000
04000000 00140F50 13866000
```

## Weapon Transmog
* **Description**: Allows transmogrifying weapons in addition to armor.
* **Author**: Fexty (Based on a 3DS code by Haruto)
* **Notes:**
  - Doing weapon transmog doesn't cost any zenny/materials
  - Requires Transmog to be unlocked.
  - When doing weapon transmog on an insect glaive, swap the kinsect to a dummy one first, as doing the transmog will delete the attached kinsect.
```
[Weapon Transmog]
04000000 000DAEE0 E3A00001
04000000 000DAEFC 33000000
04000000 000DDB5C EB01853F
04000000 00283710 EBFAEE52
04000000 002874EC EBFADEDB
04000000 00140C20 E3520015
04000000 00140C44 E2411016
04000000 00140C48 E3510002
```

## Mark Small Monsters
* Original MHXX cheat code by [YMYN](http://www.speedfly.cn/18612.html) adapted to GU by Fexty

```
[Mark Small Monsters]
04000000 000C0958 E3A00001
```

## Disable Legal Prowler Validation
* Original MHXX cheat code by Haruto, adapted to GU by Fexty

```
[Disable Prowler Validation]
04000000 0025E180 E3150000
```


## FPS Mods
* **Description**: Changes the FPS cap
* **Author**: masagrator
* **Notes**: To change the FPS, just replace the last `42700000` with the [IEEE-754](https://en.wikipedia.org/wiki/IEEE_754) representation of your desired framerate. Some example values:
  * 120: `42F00000`
  * 144: `43100000`
  * 165: `43250000`
  * 240: `43700000`
```
[60 FPS]
58000000 018A6210 
78000000 0000243C 
64000000 00000000 42700000 
```

* **Author**: Unknown Original Writer
* **Notes**: This one appears to be smoother and allows for VSync with Ryujinx. I believe it's because of the 04100000 line potentially setting the framerate in a more complete fashion than the original masagrator code.

```
[60 FPS]
04100000 040208B4 00000000
58000000 018A6210 
78000000 0000243C 
64000000 00000000 42700000 
```

```
[75 FPS]
04100000 040208B4 00000000
58000000 018A6210 
78000000 0000243C 
64000000 00000000 42960000
```
```
[80 FPS]
04100000 040208B4 00000000
58000000 018A6210 
78000000 0000243C 
64000000 00000000 42A00000
```
```
[85 FPS]
04100000 040208B4 00000000
58000000 018A6210 
78000000 0000243C 
64000000 00000000 42AA0000
```
```
[90 FPS]
04100000 040208B4 00000000
58000000 018A6210 
78000000 0000243C 
64000000 00000000 42B40000
```
```
[95 FPS]
04100000 040208B4 00000000
58000000 018A6210 
78000000 0000243C 
64000000 00000000 42BE0000
```
```
[100 FPS]
04100000 040208B4 00000000
58000000 018A6210 
78000000 0000243C 
64000000 00000000 42C80000
```
```
[120 FPS]
04100000 040208B4 00000000
58000000 018A6210 
78000000 0000243C 
64000000 00000000 42F00000
```
```
[130 FPS]
04100000 040208B4 00000000
58000000 018A6210 
78000000 0000243C 
64000000 00000000 43020000
```
```
[144 FPS]
04100000 040208B4 00000000
58000000 018A6210 
78000000 0000243C 
64000000 00000000 43100000
```
```
[160 FPS]
04100000 040208B4 00000000
58000000 018A6210 
78000000 0000243C 
64000000 00000000 43200000
```
```
[165 FPS]
04100000 040208B4 00000000
58000000 018A6210 
78000000 0000243C 
64000000 00000000 43250000
```
```
[180 FPS]
04100000 040208B4 00000000
58000000 018A6210 
78000000 0000243C 
64000000 00000000 43340000
```
```
[240 FPS]
04100000 040208B4 00000000
58000000 018A6210 
78000000 0000243C 
64000000 00000000 43700000
```

## Mark Boss
* **Description:** Always keeps the boss marked on the map, as if paintballed.
* **Author**: Unknown

```
[Mark Boss]
04000000 0061CC94 E3A00001
```

## Auto Display Map
* **Description:** Automatically reveals the entire map at the start of a quest.
* **Author**: Unknown

```
[Automatically Display Map]
04000000 0061BAD0 E1A00000
```

***

## Lawrence's Cheats

All Styles have 3 Hunter Arts
* **Description:** Allows all hunting styles to equip three Hunter Arts.
```
[All Styles 3 Hunter Arts]
04000000 002778C0 E3A00003
```

Show HP
* **Description:** Displays monster HP values when holding the L button.
```
[show HP when hold L]
04000000 013F1FD8 E59A0000 
04000000 013F1FDC E59F1004 
04000000 013F1FE0 E78F0001 
04000000 013F1FE4 EAB29AF8 
04000000 013F1FE8 00D54AF0 
04000000 013F1FEC E59F100C 
04000000 013F1FF0 E79F0001 
04000000 013F1FF4 E3500000 
04000000 013F1FF8 15900370 
04000000 013F1FFC EAC87343 
04000000 013F2000 00D54AE0 
04000000 00098BC8 EA4D6502 
04000000 0060ED0C EA378CB6 
04000000 0030065C E3A01004 
04000000 003005E4 EA000011 
04000000 0030112C E1510000 
04000000 0030118C E320F000 
04000000 0030073C E3A01000 
04000000 0060F65C 13A01004 
```

* Change the last row's 04 (yellow) to change the color of HP number.

* **Description:** Always displays monster HP values.
```
[show HP]
04000000 013F1FD8 E59A0000 
04000000 013F1FDC E59F1004 
04000000 013F1FE0 E78F0001 
04000000 013F1FE4 EAB29AF8 
04000000 013F1FE8 00D54AF0 
04000000 013F1FEC E59F100C 
04000000 013F1FF0 E79F0001 
04000000 013F1FF4 E3500000 
04000000 013F1FF8 15900370 
04000000 013F1FFC EAC87343 
04000000 013F2000 00D54AE0 
04000000 00098BC8 EA4D6502 
04000000 0060ED0C EA378CB6 
04000000 0030065C E3A01004 
04000000 003005E4 EA000011 
04000000 0030112C E3A00004 
04000000 0030118C E320F000 
04000000 0030073C E3A01004 
04000000 0060F65C 13A01004
```

* Change the last row's 04 (yellow) to change the color of HP number.

Transmog
* **Description:** Enables the weapon transmogrification feature.
```
[MHGU Show Weapon Transmog]
04000000 002899CC E1D710B4
04000000 002899D0 E201101F
04000000 002899D4 E3510015
04000000 002899D8 9A000003
04000000 002899DC E320F000
04000000 002899EC E320F000
04000000 002874EC EBFADEDB
```

* **Description:** Removes restrictions for transmogrification at the Research Lab.
```
[MHGU Research Lab Transmog Unrestricted]
04000000 0014AFA0 13000001
04000000 00148E10 13000001
04000000 0014A2C4 13003001
```

## 雷娘 (ThunderGirl)'s Cheats
QQ Group 207565704

Remove Talisman Legal Check
* **Description:** Disables the game's legality check for talismans.
```
[Remove Talisman Legality Check]
040D0000 0026FBBC EA00000A
```

Equipment Box Everywhere
```
[All boxes in the village and Multiplayer Hub become equipment boxes // Press and hold R to open and become Prowler equipment boxes]
040D0000 00298274 E3A01000
040D0000 00298278 E59F0018
040D0000 0029827C E79F0000
040D0000 00298280 E590001C
040D0000 00298284 E30113FC
040D0000 00298288 E7900001
040D0000 0029828C E3100040
040D0000 00298290 0AFFFFEA
040D0000 00298294 1A000030
040D0000 00298298 015ED8D4
```

Customize the first slot of the equipment box

```
[雷娘 Customize the first slot of the equipment box // ZL+ZR+A to open]
540D0000 01856FE8
80000301
780D0000 00000020
640D0000 00000000 000A0006
780D0000 0000000C
680D0000 01640002 11210405
20000000
```
Adjust via editing "2 11210405" in this format"K TTSSYYXX"

* XX = Skill 1 ID
* YY = Skill 2 ID
* SS = Skill 1 Points
* TT = Skill 2 Points
* K = Slot Count (0,1,2,3)

## 花花花花花椰菜's Cheat
[Found here.](https://tieba.baidu.com/p/9103899275)

Skip Quest Completion Timer (Press L R RightDpad)
* **Description:** Lets you skip the quest completion timer by pressing L + R + D-Pad Right.
```
[Skip Quest Results Waiting Time L+R+→]
540D0000 02126498
540D1000 00003830
780D0000 000000BC
800040C0
620D0000 00000000 00000000
20000000
```

Instant Quest Completion
* **Description:** Activation causes instant quest completion once Start+Down is pressed.
```
[任务立即完成 START+↓]
540D0000 0188AD90
780D0000 000000EC
80008400
610D0000 00000000 00000029
20000000
```

Always Lucky
* **Description:** Guarantees the Great Luck skill effect, increasing quest rewards.
```
[Great Luck]
040D0000 003822DC E3A00001
040D0000 004D17F4 E3A00001
```

## GBATEMP [Hazerou's Cheats](https://gbatemp.net/threads/cheat-codes-ams-and-sx-os-add-and-request.520293/page-2085#post-9548336)

## Camera Lock-on V1 - found [here](https://www.youtube.com/live/cJER9XHHHoU)
* **Description:** Locks onto the monster repeatedly.

```
[Lock-on Target V1]
14060000 0184DDC8 00000000 
540F0000 02126F48 
540F1000 00000058 
780F0000 0000145C 
640F0000 00000000 40A00000 
20000000
```

## Game Speed Modifications
(Not recommended)
Game Speed x2 (L3 Hold)
* **Description:** Doubles the game speed while holding down the L3 button.
```
[(Hold L3) Game Speed x2]
58000000 018A6210
78000000 00002438
64000000 00000000 42700000
20000000
80000010
58000000 018A6210
78000000 00002438
64000000 00000000 42F00000
20000000
```

Speed Controls with L3 and L
(Not recommended)
* **Description:** Doubles game speed while holding L3, and activates slow motion while holding L.
```
[(Hold L3) Game Speed x2 (Hold L) SlowMo]
58000000 018A6210
78000000 00002438
64000000 00000000 42700000
20000000
80000010
58000000 018A6210
78000000 00002438
64000000 00000000 42F00000
20000000
80000040
58000000 018A6210
78000000 00002438
64000000 00000000 41F00000
20000000
```

## Hunter Speed Modifications

Standard Hunter Speed x2
* **Description:** Doubles the movement speed of your hunter.
```
[Hunter Speed x2]
54000000 02126F48
54001000 00000058
78000000 000014B0
64000000 00000000 40000000
```

High Hunter Speed x5 
* **Description:** Multiplies the movement speed of your hunter by five.
```
[Hunter Speed x5]
54000000 02126F48
54001000 00000058
78000000 000014B0
64000000 00000000 40A00000
```

Toggleable Hunter Speed x2
(Recommended if you want extra speed)
* **Description:** Doubles your hunter's movement speed while holding the L3 button.
```
[(Hold L3) Hunter Speed x2]
80000010
54000000 02126F48
54001000 00000058
78000000 000014B0
64000000 00000000 40000000
20000000
```

Toggleable Hunter Speed x5
* **Description:** Multiplies your hunter's movement speed by five while holding the L3 button.
```
[(Hold L3) Hunter Speed x5]
80000010
54000000 02126F48
54001000 00000058
78000000 000014B0
64000000 00000000 40A00000
20000000
```

## Weapon Enhancements

Maximum Demon Edge Sharpness
* **Description:** Your weapon sharpness will never decrease.
```
[Demon Edge Sharpness]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 00002B70
62000000 00000000 0000FFFF
20000000
```

Great Sword Full Charge
* **Description:** Instantly charges Great Sword attacks to the maximum level.
```
[Great Sword Charge Max]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 00002B74
64000000 00000000 431A0000
20000000
```

Long Sword Maximum Spirit Gauge (Red)
* **Description:** Instantly fills the Long Sword's Spirit Gauge to the maximum red level.
```
[Long Sword Spirit Gauge Max (Red)]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 00002780
61000000 00000000 00000064
78000000 00000BAC
64000000 00000000 466A6000
78000000 00000004
61000000 00000000 00000003
78000000 00000004
64000000 00000000 447A0000
20000000
```

Dual Blades Maximum Demon Gauge
* **Description:** Instantly fills the Dual Blades' Demon Gauge.
```
[Dual Blades Demon Gauge Max]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 00002780
61000000 00000000 00000064
20000000
```

Hammer Charge Level Controls
* **Description:** Instantly charges the Hammer to level 2 (R+X) or level 3 (R+A).
```
[Hammer Charge (R+X Lvl.2) (R+A Lvl.3)]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 0000332C
64000000 00000000 41F00000
20000000
80000084
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 00002B74
64000000 00000000 42BE0000
20000000
20000000
80000081
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 00002B74
64000000 00000000 43200000
20000000
20000000
```

Gun Lance Maximum Shells
* **Description:** Gives the Gunlance infinite shells.
```
[Gun Lance Shells Max]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 00002B82
64000000 00000000 00070606
20000000
```

Gun Lance No Overheating
* **Description:** Prevents the Gunlance's Wyvern's Fire from overheating.
```
[Gun Lance No Overheat]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 00003328
64000000 00000000 00000000
20000000
```

Switch Axe Full Gauge
* **Description:** Instantly fills the Switch Axe's gauge.
```
[Switch Axe Gauge Max]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 0000332C
61000000 00000000 00000064
20000000
```

Charge Blade Red Shield Charge
* **Description:** Keeps the Charge Blade's sword in its red charged state.
```
[Charge Blade Red Charged]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 00002780
61000000 00000000 00000032
20000000
```

Charge Blade Maximum Phials
* **Description:** Instantly fills and locks the Charge Blade's phials to maximum.
```
[Charge Blade Phials Max]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 00002B82
64000000 00000000 000A0A0A
78000000 000007AE
64000000 00000000 461C4000
78000000 0000001C
61000000 00000000 00000002
20000000
```

Charge Blade Red Shield Enhancement
* **Description:** Instantly charges the Charge Blade's shield to red.
```
[Charge Blade Red Shield]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 0000332C
64000000 00000000 461C4000
78000000 00000018
61000000 00000000 00000002
20000000
```

Kinsect Maximum Energy Bar
* **Description:** Gives the Kinsect infinite stamina.
```
[Kinsect Bar Max]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 00003340
61000000 00000000 00000096
20000000
```

Kinsect Triple Extract Buff
* **Description:** Instantly grants and maintains the triple-up buff.
```
[Kinsect Trio Extract]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 00003328
64000000 00000000 459C4000
78000000 00000004
64000000 00000000 459C4000
78000000 00000004
64000000 00000000 459C4000
20000000
```

Bow Maximum Charge Level
* **Description:** Instantly charges Bow shots to the maximum level.
```
[BOW Max Charge]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 00002B74
64000000 00000000 43960000
20000000
```

## Sharpness Modifications

Refill Weapon Sharpness with Plus+Down
* **Description:** Refills your weapon's sharpness by pressing Plus (+) and D-Pad Down.
```
[PLUS+DOWN Refill Sharpness]
80008400
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 00002774
68000000 000001F4 000001F4
20000000
20000000
```

Maximum Weapon Sharpness
* **Description:** Locks your weapon's sharpness at maximum.
```
[Sharpness Bar Max]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 00002774
68000000 000001C2 000001C2
20000000
```

Half Weapon Sharpness
* **Description:** Locks your weapon's sharpness to half of its maximum.
```
[Sharpness Bar Halved]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 00002774
68000000 000001C2 000000FA
20000000
```

Minimum Weapon Sharpness
* **Description:** Locks your weapon's sharpness to its minimum level.
```
[Sharpness Bar Min]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 00002774
68000000 000001C2 00000000
20000000
```

## Hunter Status Modifications

Continuous Health Regeneration
* **Description:** Your health will continuously regenerate.
```
[HP Always Regen]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 000013DA
62000000 00000000 00000096
20000000
```

Health Cap Maximum 150
* **Description:** Sets your maximum possible health to 150.
```
[HP Cap Max 150]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 000013D8
62000000 00000000 00000096
20000000
```

Health Maximum 150
* **Description:** Sets and keeps your current health at 150.
```
[HP Max 150]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 000013D6
62000000 00000000 00000096
20000000
```

Stamina Cap Maximum 150
* **Description:** Sets your maximum possible stamina to 150.
```
[Max Stamina Cap 150]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 000013E4
64000000 00000000 44610000
20000000
```

Stamina Maximum 150
* **Description:** Sets and keeps your current stamina at 150.
```
[Max Stamina 150]
14060000 0184DDC8 00000000
54000000 02126F48
54001000 00000058
78000000 000013E0
64000000 00000000 44610000
20000000
```

## Quest Modifications

Infinite Quest Time
* **Description:** The quest timer never decreases.
```
[Inf. Quest Time]
54000000 0188AD90
78000000 0000001C
64000000 00000000 44610000
```

Instant Quest Completion with Minus+Plus
* **Description:** Instantly completes the quest by pressing Minus (-) and Plus (+).
```
[MINUS+PLUS Instant Quest Clear]
80000C00
54000000 0188AD90
78000000 000000EC
61000000 00000000 00000029
20000000
```

Zero Deaths in Quest Counter
* **Description:** Prevents the faint counter from increasing.
```
[0 Deaths In Quest]
54000000 0188AD90
78000000 000000C4
64000000 00000000 00000000
78000000 000015A6
62000000 00000000 00000000
```

## Unknown Author
[Found here.](https://www.tekqart.com/thread-396598-1-1.html)
全生产制造列表无需素材 aka Remove Item/Token Crafting Requirement

```
[Remove Item Crafting Requirement]
04000000 0054FEC0 E3000309
04000000 0054FF70 E3000001
04000000 00194458 E3000001
04000000 00524978 E3000001
04000000 00524A30 E3000001
```
Defense Cheats (unknown author) 
* Edited by Handburger
> I changed the first and third row's arithmetic to do division instead of multiplication as specified in the original cheat's 5x.

```
[x0.9 Hunter Defense]
04000000 013F1E8C 000000E6
04000000 013F1E70 E1DF11B4
04000000 013F1E74 E0000190
04000000 013F1E78 E1A00460
04000000 013F1E7C E1C500B0
04000000 013F1E80 E1A00004
04000000 013F1E84 E12FFF1E
04000000 013F1E88 00000000
04000000 000E3680 EB4C39FA
```
```
[x0.8 Hunter Defense]
04000000 013F1E8C 000000CD
04000000 013F1E70 E1DF11B4
04000000 013F1E74 E0000190
04000000 013F1E78 E1A00460
04000000 013F1E7C E1C500B0
04000000 013F1E80 E1A00004
04000000 013F1E84 E12FFF1E
04000000 013F1E88 00000000
04000000 000E3680 EB4C39FA
```
```
[x0.7 Hunter Defense]
04000000 013F1E8C 000000B3
04000000 013F1E70 E1DF11B4
04000000 013F1E74 E0000190
04000000 013F1E78 E1A00460
04000000 013F1E7C E1C500B0
04000000 013F1E80 E1A00004
04000000 013F1E84 E12FFF1E
04000000 013F1E88 00000000
04000000 000E3680 EB4C39FA
```
```
[x0.6 Hunter Defense]
04000000 013F1E8C 0000009A
04000000 013F1E70 E1DF11B4
04000000 013F1E74 E0000190
04000000 013F1E78 E1A00460
04000000 013F1E7C E1C500B0
04000000 013F1E80 E1A00004
04000000 013F1E84 E12FFF1E
04000000 013F1E88 00000000
04000000 000E3680 EB4C39FA
```
```
[x0.5 Hunter Defense]
04000000 013F1E8C 00000080
04000000 013F1E70 E1DF11B4
04000000 013F1E74 E0000190
04000000 013F1E78 E1A00460
04000000 013F1E7C E1C500B0
04000000 013F1E80 E1A00004
04000000 013F1E84 E12FFF1E
04000000 013F1E88 00000000
04000000 000E3680 EB4C39FA
```
```
[x0.4 Hunter Defense]
04000000 013F1E8C 00000066
04000000 013F1E70 E1DF11B4
04000000 013F1E74 E0000190
04000000 013F1E78 E1A00460
04000000 013F1E7C E1C500B0
04000000 013F1E80 E1A00004
04000000 013F1E84 E12FFF1E
04000000 013F1E88 00000000
04000000 000E3680 EB4C39FA
```

Unknown Author Cheats

> Infinite Usable Items
```
[Inf Use Carry Item]    
04000000 003015F8 E3A07000
```