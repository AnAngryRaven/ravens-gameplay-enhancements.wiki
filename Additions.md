# Choral Potion

The choral potion is, in essence, a chorus fruit in a bottle. The effect is instantaneous (similar to instant health / damage), and is available in splash, lingering, and tipped arrow forms. In addition, there is a second level to the potion effect, increasing the teleportation radius. Note that as with all splash potions, the effectiveness of the potion effect is reduced the greater the distance between the target and the landing location of the potion.

The radius increase from the amplifier is calculated as such:

`16+(amplifier*8)`

Where `amplifier` is the potions' level - 1. So a Choral II potion has an amplifier of 1, a theoretical Choral III potion would have an amplifier of 2, etc.

From there, the randomisation logic is the same as the [Chorus Fruit](https://minecraft.wiki/w/Chorus_Fruit#Teleportation).

# Lightweight Enchantment

The lightweight enchantment is a mace enchantment which increases the swinging radius of the mace when not smashing the ground.

The additional radius increase is calculated by multiplying the enchantment level by 0.25 in both the negative and positive x and y directions. This means that the maximum level of 4 hits mobs one block in the positive and negative x and y directions.