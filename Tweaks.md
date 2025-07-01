## Bundle Stashable Utilities
Shears, brushes, spyglasses, flint and steel, and all potion types can all can be stashed in bundles with other items. For maximum item purposes, they are treated as stackables of 16, so each contribute 1/16 (4/64) towards the bundle's limit.

Note that more items can be added by creating a datapack with the `rge` namespace, and adding items to the `utilities` item tag.

## Chiseled Bookshelf Enchanting Level Increase
Chiseled bookshelves with books in them count towards the total level of the enchanting table they surround. This is calculated by adding the percentage (represented by a decimal) of each bookshelf filled to the total enchanting power. So, a bookshelf filled with two books and another filled with four count as one bookshelf total.

**NOTE**: Due to technical limitations, chiseled bookshelves do NOT emit enchanting table runes, *even when increasing enchanting power*. See [this issue](https://github.com/AnAngryRaven/ravens-gameplay-enhancements/issues/3) for more information and discussion.

### Enchanting Table Influencing
Enchanted books within bookshelves around an enchanting table influence what enchantments appear in the table. The level of a book is equivalent to the number of first level books, so Unbreaking III counts as three Unbreaking I books, one Sharpness V book as five Sharpness I books, and so on.

Enchantments are randomly selected according to the same process as vanilla. They are calculated by the following formula, where `n` is the total number of books, and a limit of 10:

`5 * lg(n) + 0.2`

Do note that normal enchanting table rules still apply; That is to say, treasure books (i.e. mending, swift sneak, etc) will *never* appear, and incompatible enchantments (sharpness on a helmet) are still not possible.

As a (not strictly wiki-like) quality of life suggestion, I would suggest a mod like Chiseled Bookshelf Inspector ([GitHub](https://github.com/lukasabbe/bookshelf-inspector), [Modrinth](https://modrinth.com/mod/bookshelf-inspector)) just to make life easier.

## Electrolytic Copper Corrosion
Copper can be quickly oxidised by placing a lightning rod on top of a gold block, and surrounding the gold block with unwaxed, unoxidised copper blocks. When lightning strikes the lightning rod, the copper blocks will oxidise at random. Each copper block has roughly a 40% chance of oxidising.

Note that on hard difficulty, fully oxidised copper blocks will be destroyed if randomly selected.

## Free Anvil Repair / Rename
Items repaired in an anvil no longer cost experience to repair or rename.

## Mace Sweep Attack
### Density Mace Sweep
## Modify Mending Loottables
Mending no longer shows up as a potential book in any structures other than Ancient and End Cities. In Ancient Cities, there is roughly a ten percent chance of a mending book appearing, with a five percent chance in an End City.

Note that mending found on loot in *all* structures is completely unaffected.

## Remove Mending Trade
Mending trades no longer show up on normal and hard modes for librarians. This is achieved by attempting ten times to get another enchantment; if every single time it manages to roll mending, curse of vanishing is put in its place instead.

Mending trades are completely untouched on easy difficulty.

## Saturation Overfill
Any nutrition from a food item that would otherwise be discarded due to a full hunger bar is instead allocated towards saturation.

For example:

If you eat a steak (nutrition value of 8) at 19 hunger (half a hunger icon missing), ordinarily this would mean that you use 1 nutrition to fill up the hunger bar, and the 7 other nutrition is unused. The steak's 12.8 saturation would then fill up your saturation bar. With this feature, the remaining 7 unused nutrition would *also* go towards your saturation, meaning the total saturation you get in this specific scenario would be 19.8.

## Torchflower Luminance
The torchflower now emits a light level of 9, between a redstone torch and a regular torch.