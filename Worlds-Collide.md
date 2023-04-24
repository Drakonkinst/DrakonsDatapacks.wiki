# Worlds Collide

**Worlds Collide** is my private SMP server, where I combine many of my own [datapacks](https://github.com/Drakonkinst/DrakonsDatapacks) with [Fabric](https://fabricmc.net) plugins to create a unique Vanilla+ experience! The server is whitelisted and by invitation only, so the information in this section is relevant only to its players. This document serves as an introduction to how the server works.

## Design Philosophy

* Worlds Collide is not quite Vanilla, but a custom flavor of Minecraft that attempts to stay true to Minecraft's look and feel. While new features are introduced to the game, most of them attempt to bring Minecraft's design closer to where I think it should be.
* Although the server uses mods (server-side-only mods known as plugins), **you don't have to download any special mods** to join the server—though non-hacking client mods are perfectly fine.
* To maximize player longevity, especially for non-builders, most forms of **automation** are banned, disabled, or otherwise discouraged. While you can get quite far through your own effort, automation tends to make things **too easy** for players: once you set up enough automation for yourself, you (and the rest of the server) hardly need to play the game anymore. As such, I've altered progression so that players will always need to engage with the world in order to get something out of it.
* Worlds Collide is designed to be accessible to **players of all experience levels**, with some features in place to prevent too much of a power imbalance between new and veteran players. The vast majority of features should be intuitive—while reading this wiki will certainly help, you should always be able to learn as you go!

## Major Changes

### The End Dimension

**The End Dimension is strictly off limits for the foreseeable future**. This is primarily to prevent access to the following items:

* **Elytras**: Despite the armor penalty, Elytras tend to make transportation too easy and (especially with gunpowder farms) lead to players simply flying from place to place instead of building roads and infrastructure, which makes the world feel isolated.
* **Shulker Boxes**: Shulker Boxes tend to make storage systems unnecessary, and are a little too convenient when you can store all of your worldly possessions in an Ender Chest of Shulker Boxes. I'd prefer players to use their Ender Chests wisely and keep most of their items outside of it.

These items may instead be given out as event rewards or distributed at my own discretion, which naturally limits how useful they are instead of allowing players to collect as many as they want.

### Villager Trading

**Villager trades lock in when obtaining a profession, and cannot be re-rolled**. This is primarily to prevent easy trade re-rolls, which can lead to obtaining nearly any enchantment in the game—including **Mending**, which erases the need to repair armor ever again.

With this nerf and banning auto-fishers, access to Mending books is **significantly decreased**. While Mending can still be obtained, not every player will be able to obtain Mending on every piece of gear and will have to use their books wisely. Instead, they'll need to repair their gear the old-fashioned way—which has also received a buff (see below) to make it a viable long-term strategy.

### Enchanting and Repairing

A major problem with Vanilla Minecraft's enchanting system is that every time an item is enchanted or repaired on an anvil, its experience cost to repair greatly increases—to the point where it costs too much experience, and players are forced to either make new items or find Mending books. This makes anvil repair a severely penalizing strategy—so in Worlds Collide, this is different.

Now, **experience costs when using anvils do not increase**, no matter how many times you've enchanted or repaired your gear! This makes it much cheaper to craft your perfect gear (provided you have the Enchanted Books), without needing to deal with special strategies to minimize experience cost. Even better, **you can now repair items infinitely on an anvil** using its corresponding resource (Iron Ingots for Iron gear, Diamonds for Diamond gear, etc.) and a small amount of experience! I find this more engaging than simply applying Mending since additional resources are still required to keep your gear in good shape, even after you've made them.

In addition, **experience can be stored in your Ender Chest** and kept safe even if you die! See **[Ender Chest XP Storage](https://github.com/Drakonkinst/DrakonsDatapacks/tree/master/datapacks/dc_xp_storage)** for more on this mechanic.

## Other Features

### General

* Only half of players in the Overworld are required to sleep to skip the night.
* Upon death, dropped items take 30 minutes to despawn instead of 5 minutes.
  * If they despawn or are destroyed, there is a chance for lost items to re-appear for purchase at **Wandering Traders**.
* This server replaces Vanilla advancements with [BlazeandCave's Advancements](https://www.planetminecraft.com/data-pack/blazeandcave-s-advancements-pack-1-12/), which provide new gameplay challenges. See **[this list](https://github.com/Drakonkinst/DrakonsDatapacks/wiki/BlazeandCave-Advancements-List)** for a full list of these advancements.
* Snow layers can pile up into full blocks of Snow over time.
  * Break Snow one layer at a time by right-clicking them with a shovel.

### Creatures

* Phantoms are disabled. Sleep is for the weak
* **Chickens no longer spontaneously lay Eggs.** Instead, breeding Chicken produces a random number of Eggs (instead of live birth, which Chicken should not be able to do). Chance for Eggs to spawn baby Chicken are increased to balance this out.
* **[Shiny Toes](https://github.com/Drakonkinst/DrakonsDatapacks/tree/master/datapacks/dc_shiny_toe)**: A fearsome mini-boss known as the **Shiny Toe** roams among the undead horde.
* **[Improved Squids](https://github.com/Drakonkinst/DrakonsDatapacks/tree/master/datapacks/dc_improved_squids)**: Squids blind you in self-defense when attacked! Glow Squids also make you glow temporarily.
* Several features related to pets and mounts:
  * **[Pet Transfer](https://github.com/Drakonkinst/DrakonsDatapacks/tree/master/datapacks/dc_pet_transfer)**: Pet ownership can be transferred to other players.
  * Shift-right-clicking a saddled Strider or Pigs removes its Saddle without harming it.
  * Holding Bones, Raw Fish, or Seeds in your main hand respectively makes your pet Wolves, Cats, and Parrots glow temporarily, allowing you to locate them more easily.
* When Zombified Piglins become aggressive, they get angry at *everything*—not just their attacker!

### Combat

* Axes are tweaked to be more viable weapons:
  * Axes no longer take double durability damage like other tools when used as a weapon.
  * Axes can be enchanted with Looting, Fire Aspect, and Knockback. (Note that Looting is mutually exclusive with Fortune and Silk Touch.)
* **[Arrow Salvage](https://github.com/Drakonkinst/DrakonsDatapacks/tree/master/datapacks/dc_arrow_salvage)**: Arrows have a chance to **break** upon hitting a block, with a higher chance to break when shot by a mob. However, **all arrows (including those shot by mobs) can be picked up and re-used.**
* **[Throwable Axes](https://github.com/Drakonkinst/DrakonsDatapacks/tree/master/datapacks/dc_throwable_axes)**: Axes can be enchanted with craftable **Throwing** and **Recalling** enchantments that allow them to be **thrown as projectiles** and **recalled to your hand** like a certain God of War!
* **[Throwable Bombs](https://github.com/Drakonkinst/DrakonsDatapacks/tree/master/datapacks/dc_throwable_potato)**: Crafting Firework Stars with Glowstone creates a variety of **throwable explosives** based on the other ingredients!
  * Legal disclaimer: Videogame explosives do not work in real life. Please do not suspend this page lmao

### Items

* **[Tool Embed](https://github.com/Drakonkinst/DrakonsDatapacks/tree/master/datapacks/dc_tool_embed)**: Throwing tools on the ground **embeds them** as static models, which can be used as decoration! Sneak to pick them up.
* If you can toss a single torch into deep ravines or from sufficiently high places, it will place itself upon landing and illuminate the area.
* **[Repairable Tridents](https://github.com/Drakonkinst/DrakonsDatapacks/tree/master/datapacks/dc_repairable_tridents)**: Tridents can be repaired with Prismarine Shards on an Anvil. (Note: This does not function like standard anvil repair).
* Ever wanted to show off your cool item? Use `/flex` to print the item you're holding into chat.
* Place anything on your head with the `/trigger hat` command.

### Blocks

* Ladders can be placed midair without a supporting wall.
* Throwing 2 sticks at an Armor Stand will give it arms!

## Quality of Life

### Items

* Many crafting recipes are tweaked ([Visual Guide](https://imgur.com/a/8PFySNa)):
  * Most colored blocks can be **re-dyed** or washed back to its default color with **ice**.
  * Bark, Lanterns, and Chains are more efficient to make them easier to obtain.
  * Stairs craft 6 stairs instead of 4, to match a Stonecutter's efficiency.
* New crafting recipes are available:
  * Blue Ice can be decompressed into Packed Ice, which in turn can be decompressed normal Ice.
  * Damaged and Chipped Anvils can be repaired by one level by surrounding them with Iron Ingots.
  * Charcoal (though not Coal) can be ground into Black Dye.
  * Rotten Flesh can be smelted very slowly into Rabbit Hide (which can be crafted into Leather). This works with both Furnaces and Campfires!
  * Chain Armor is craftable with a combination of Iron Ingots and Iron Nuggets, for those looking to add more style to their outfit.
  * Bundles are craftable with Rabbit Hide and String. (Note that this is an *experimental feature*, and Mojang may rework this item—possibly making your items inaccessible—in the future!)
* Rotten Flesh can be composted in a Composter.
* Projectile weapons (Bows, Crossbows, Tridents) no longer have random inaccuracy.

### Creatures

* Creepers are more environmental and drop 100% of the blocks they destroy as items, allowing Creeper craters to be patched more easily!
* Vexes die when their summoning Evoker is killed.
* Villagers explode when trying to use beds in the Nether or End.

### Blocks

* Lapis Lazuli can be left in an Enchantment Table, stored individually per player.
* Sneaking through Sweet Berry Bushes avoids damage from the bush's thorns.
  * Wearing leggings and boots also lets the player walk through Sweet Berry Bushes without taking damage, at the cost of durability.
* Boots with Feather Falling can no longer trample crops.
* Creatures that die in a Campfire appropriately drop their cooked meat variants.

## Seasonal Events

### Valentine's (February)

### Easter (April)

### Christmas (December)

