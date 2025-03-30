Credits to Schguki, Potobc, Aradi, GReinoso96

## Item Combinations
* Extract itemPreData from loc\arc\resident.arc\table, can be expanded.
* Each entry is 24 bytes long
* Combination/Sorting ID (+0, byte)
* First Item position ID (+2, byte)
* Second Item position ID (+6, byte)
* Resulting Item ID (+10, byte)
* Success Probability (+14, byte), can be any value but only 100/95/90/75/65/55% are used since those are the cutoffs for the combo books
* Item Amount (+15, byte), refers to a table in itemPreTypeData with 00 being the first one
* A few combos have some values after but I'm not sure what those are
* Item position ID refers to the table in itemData, it’s a position ID and not an item ID as changing the value of the ID in itemData does not affect the combinations that use it

## Item Amount
* Extract itemPreTypeData from loc\arc\resident.arc\table. Can be expanded.
* Each entry is 8 bytes long
* Minimum Amount (+0, byte)
* Probability of each amount (+1-6, byte), should always add up to 100% (haven't tested what happens if its not 100%)
* Maximum Amount (+7, byte)
* Due to how you only have 6 probability values you cannot make a combination have a minimum and maximum amount with a difference > 6 (probably, not tested)
* Tables 05, 07, and 08 aren't used

***

<html><body>
<!--StartFragment--><p>Items are defined in:</p>
<p><code>table/itemData.itm</code></p>
<p>Actual <code>table\itemData.itm</code> file is located inside resident.arc inside <code>NativeNX\loc\arc</code> for MHGU, and <code>NativeNX\arc</code> for MHXX Switch ver.</p>
<div class="markdown-heading"><h1 class="heading-element">Header</h1><a id="user-content-header" class="anchor" aria-label="Permalink: Header" href="https://github.com/GReinoso96/XXModding/wiki/Item-Editing#header"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>The header is 8 bytes long, the first 4 bytes are always:</p>
<p><code>66 66 AA 41</code></p>
<p>The next 4 bytes correspond to the total number of entries, including the first dummy entry:</p>
<p><code>AF 0B 00 00 = 2.991 Entries</code></p>
<p>Increase this value when you add new entries.</p>
<div class="markdown-heading"><h1 class="heading-element">Values</h1><a id="user-content-values" class="anchor" aria-label="Permalink: Values" href="https://github.com/GReinoso96/XXModding/wiki/Item-Editing#values"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>The following is a rundown of values for each entry, 44 bytes for each entry, in order:</p>

Length | Description
-- | --
Unsigned Int | ID
Byte | Unknown Flag 1?
Unsigned Char | Rarity Level (0 = RARE-1)
Unsigned Char | Max in Pouch
Unsigned Short | Sort ID
Byte | Unknown
Byte | Unknown Flag 2?
Byte | Unknown Flag 3?
Flag | Consumable*
Byte | Unknown
Flag | Tradeable*
Byte | Unknown Flag 4
Unsigned Char | Icon ID
Unsigned Char | Icon Color
Byte | Unknown
Unsigned Int | Sell Price
Unsigned Int | Buy Price
Unsigned Char | Material Value
Unsigned Short | Material Group 1
Unsigned Short | Material Group 2
Unsigned Short | Material Group 3
Unsigned Short | Material Group 4
Unsigned Short | Material Group 5
Unsigned Short | Material Group 6
Unsigned Short | Material Group 7
Unsigned Short | Material Group 8

<!--EndFragment-->
</body>
</html>
