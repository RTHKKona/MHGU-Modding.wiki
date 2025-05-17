Various Cheat Codes for the game. Codes **always** target game version `1.4.0` unless noted otherwise. Also, these are written in Atmosphère cheat code format.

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

240 FPS
```
[240 FPS]
04100000 040208B4 00000000
58000000 018A6210
78000000 0000243C
64000000 00000000 43700000
```

## Mark Boss
* **Author**: Unknown

```
[Mark Boss]
04000000 0061CC94 E3A00001
```

## Auto Display Map
* **Author**: Unknown

```
[Automatically Display Map]
04000000 0061BAD0 E1A00000
```