_Written by WeeScottishMan and Poto with help from Handburger, DBouken, Apai's amazing Google docs page found [here](https://docs.google.com/document/d/1aGp3sEFkZtsGbRmVzi74aAgVUaS8VWPrai0m4ZGWWnU/edit?tab=t.0)_

# File Structure
8 byte header, with the first 4 bytes being 9A 99 99 3F and the rest the amount of entries on the file (can be changed to add/remove entries but you aren't going to need to that). After the header there are 5 unused bytes and then the entires start.  <br>

if you want to know which weapon[ID]LevelData file corresponds to the weapon you want to edit their ID will be shown in parenthesis next to their name

All weapons of the same tree have the same "Weapon Base ID", so to find them just look for their Base ID which can be found [here](https://docs.google.com/spreadsheets/d/1eUtCh2sIRGe9cOsY2qWf9R4eyEgM13fs2qdqq6BzIp8/edit?gid=1421521050#gid=1421521050)    <br>

## Great Sword (00), Sword and Shield (01), Hammer (02), Lance (03), Long Sword (07), Insect Glaive (13)

Offset | Length | Description
-- | -- | -- 
+0 | int32 | Weapon Level ID
+4 | int8 | Weapon Base ID
+5 | int8 | Level
+6 | int8 | Sharpness Type
+7 | int8 | Sharpness Amount
+8 | int16 | Raw Damage
+10 | int8 | Defence
+11 | int8 | Affinity
+12 | int16 | Element/Status Damage
+14 | int8 | Slots

Sharpness type is a pointer to "kireajiData" and it can have values of 00-A3 (0-163)   <br>
Sharpness Amount is how much sharpness you have, being 150+25*[Amount], with Amount=00-0C (0-12, always in multiples of 2)   <br>


## Gunlance (09), Hunting Horn (12)

Offset | Length | Description
-- | -- | -- 
+0 | int32 | Weapon Level ID
+4 | int8 | Weapon Base ID
+5 | int8 | Level
+6 | int8 | Sharpness Type
+7 | int8 | Sharpness Amount
+8 | int16 | Raw Damage
+10 | int8 | Defence
+11 | int8 | Affinity
+12 | int16 | Element/Status Damage
+14 | int8 | Shelling Level/Note Combo ID
+15 | int8 | Slots

Sharpness type is a pointer to "kireajiData" and it can have values of 00-A3 (0-163)   <br>
Sharpness Amount is how much sharpness you have, being 150+25*[Amount], with Amount=00-0C (0-12, always in multiples of 2)   <br>
Shelling Level goes from 00-04 (level 1-5)   <br>
Note Combo ID is a pointer to fueMusicData, taking values of 00-31 (0-49)    <br>

## Switch Axe (08), Dual Blades (11), Charge Blade (14)

Offset | Length | Description
-- | -- | -- 
+0 | int32 | Weapon Level ID
+4 | int8 | Weapon Base ID
+5 | int8 | Level
+6 | int8 | Sharpness Type
+7 | int8 | Sharpness Amount
+8 | int16 | Raw Damage
+10 | int8 | Defence
+11 | int8 | Affinity
+12 | int16 | Element/Status Damage
+15 | int16 | Special Element/Status Damage
+16 | int8 | Slots

Sharpness type is a pointer to "kireajiData" and it can have values of 00-A3 (0-163)   <br>
Sharpness Amount is how much sharpness you have, being 150+25*[Amount], with Amount=00-0C (0-12, always in multiples of 2)   <br>
Special Element/Status Damage is used for Dual Element DBs and Status Phial Swaxes, and goes unused for CB. In the case of status phial Swaxe both values are usually the same, though in some cases only the "Special Element/Status Damage" value is used.  <br>

## Bow (10) 

Offset | Length | Description
-- | -- | -- 
+0 | int32 | Weapon Level ID 
+4 | int8 | Weapon Base ID 
+5 | int8  | Level 
+6 | int16 | Raw Damage
+8 | int8  | Unused?
+9 | int8  | Affinity 
+10 | int8  |  Element Damage
+11 | int8  |  Defence
+12 | int8  |  Slots 
+13 | int8 |  Arc Shot 
+14 | int8 |  Max Shot Level
+15 | int8 |  Charge Lv1 Arrow
+16 | int8 |  Charge Lv2 Arrow 
+17 | int8 |  Charge Lv3 Arrow 
+18 | int8 |  Charge Lv4 Arrow 
+19 | int8 |  Power Lvl. 1 
+20 | int8 |  Power Lvl. 2 
+21 | int8 |  Element Lvl. 1 
+22 | int8 |  Element Lvl. 2 
+23 | int8 |  C. Range 
+24 | int8 |  Poison 
+25 | int8 |  Para 
+26 | int8 |  Sleep 
+27 | int8 |  Exhaust 
+28 | int8 |  Blast 
+29 | int8 |  Paint 
+30 | int8 |  Unkown 

Max Shot Level goes from 01-04  <br>
For Arch Shot 00=Focus, 01=Wide, 02=Blast   <br>
For Arrows 01-05=Rapid, 06-0A=Spread, 0B-0F=Pierce, 0A-14=Heavy   <br>
For Coatings 00=Locked, 01=Unlocked, 02=Unlocked with Coating Boost   <br>

## Light/Heavy Bowgun (06/04)

Offset | Length | Description
-- | -- | -- 
+0 | int32 | Weapon Level ID
+4 | int8 | Weapon Base ID
+5 | int8 | Upgrade
+6 | int16 | Raw Damage
+8 | int8 | Defence
+9 | int8 | Affinity
+10 | int8 | Slots
+11 | int8 | Deviation
+12 | int8 | Reload
+13 | int8 | Recoil
+14 | int8 | RF/Siege Shot 1 ID
+15 | int8 | RF/Siege Shot 2 ID
+16 | int8 | RF/Siege Shot 3 ID
+17 | int8 | RF/Siege Shot 4 ID
+18 | int8 | RF/Siege Shot 5 ID
+19 | int8 | Internal Shot 1 ID
+20 | int8 | Pouch Ammo
+21 | int8 | Clip Size
+22 | int8 | Internal Shot 2 ID
+23 | int8 | Pouch Ammo
+24 | int8 | Clip Size
+25 | int8 | Internal Shot 3 ID
+26 | int8 | Pouch Ammo
+27 | int8 | Clip Size
+28 | int8 | Internal Shot 4 ID
+29 | int8 | Pouch Ammo
+30 | int8 | Clip Size
+31 | int8 | Internal Shot 5 ID
+32 | int8 | Pouch Ammo
+33 | int8 | Clip Size
+34 | int8 | Normal S Lv1 Capacity
+35 | int8 | S+ Needed
+36 | int8 | Normal S Lv2 Capacity
+37 | int8 | S+ Needed
+38 | int8 | Normal S Lv3 Capacity
+39 | int8 | S+ Needed
+40 | int8 | Pierce S Lv1 Capacity
+41 | int8 | S+ Needed
+42 | int8 | Pierce S Lv2 Capacity
+43 | int8 | S+ Needed
+44 | int8 | Pierce S Lv3 Capacity
+45 | int8 | S+ Needed
+46 | int8 | Pellet S Lv1 Capacity
+47 | int8 | S+ Needed
+48 | int8 | Pellet S Lv2 Capacity
+49 | int8 | S+ Needed
+50 | int8 | Pellet S Lv3 Capacity
+51 | int8 | S+ Needed
+52 | int8 | Crag S Lv1 Capacity
+53 | int8 | S+ Needed
+54 | int8 | Crag S Lv2 Capacity
+55 | int8 | S+ Needed
+56 | int8 | Crag S Lv3 Capacity
+57 | int8 | S+ Needed
+58 | int8 | Cluster S Lv1 Capacity
+59 | int8 | S+ Needed
+60 | int8 | Cluster S Lv2 Capacity
+61 | int8 | S+ Needed
+62 | int8 | Cluster S Lv3 Capacity
+63 | int8 | S+ Needed
+64 | int8 | Fire S Lv1 Capacity
+65 | int8 | S+ Needed
+66 | int8 | Water S Lv1 Capacity
+67 | int8 | S+ Needed
+68 | int8 | Thunder S Lv1 Capacity
+69 | int8 | S+ Needed
+70 | int8 | Ice S Lv1 Capacity
+71 | int8 | S+ Needed
+72 | int8 | Dragon S Lv1 Capacity
+73 | int8 | S+ Needed
+74 | int8 | Poison S Lv1 Capacity
+75 | int8 | S+ Needed
+76 | int8 | Poison S Lv2 Capacity
+77 | int8 | S+ Needed
+78 | int8 | Para S Lv1 Capacity
+79 | int8 | S+ Needed
+80 | int8 | Para S Lv2 Capacity
+81 | int8 | S+ Needed
+82 | int8 | Sleep S Lv1 Capacity
+83 | int8 | S+ Needed
+84 | int8 | Sleep S Lv2 Capacity
+85 | int8 | S+ Needed
+86 | int8 | Exhaust S Lv1 Capacity
+87 | int8 | S+ Needed
+88 | int8 | Exhaust S Lv2 Capacity
+89 | int8 | S+ Needed
+90 | int8 | Recovery S Lv1 Capacity
+91 | int8 | S+ Needed
+92 | int8 | Recovery S Lv2 Capacity
+93 | int8 | S+ Needed
+94 | int8 | Paint S Capacity
+95 | int8 | S+ Needed
+96 | int8 | Tranq S Capacity
+97 | int8 | S+ Needed
+98 | int8 | Alchemy S Capacity?
+99 | int8 | S+ Needed

Rapid Fire amount and damage modifier are saved in "rapidshotData"  <br>
Siege capacity is saved in "SquatshotData"  <br>
For S+ 00=yes, 01=no. Only Normal, Pierce, Pellet, Crag, and Cluster have an S+ skill so for the other ammos this should always be set to 01 if you want them to be able to fire that type of ammo.  <br>

Hex | Deviation | Reload | Recoil
-- | -- | -- | --
0 | None | Slowest |  
1 | Left Mild | Ext. Slow | Minimum
2 | Left Severe | V. Slow | Minimum
3 | Right Mild | Slow | Minimum
4 | Right Severe | Bel. Avg | V. Low
5 | Left & Right Mild | Average | Low
6 | Left & Right Severe | Abv. Avg | Some
7 |   | Fast | Average
8 |   | V. Fast | High
9 |   | Fastest | V. High
0A |   |   | Maximum
0B |   |   | Maximum

Credit to aJiJi123 for Bowgun structure.