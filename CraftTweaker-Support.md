This mod has built in support for [CraftTweaker](https://www.curseforge.com/minecraft/mc-mods/crafttweaker). CraftTweaker is a very popular scripting framework for Minecraft that allows mod packs and servers to heavily customize the game. With CraftTweaker you will be able to easily customize the soils, crops, and fertilizers in this mod. Please keep in mind that this is not a tutorial on CraftTwekaer and only concepts relevant to BotanyPots will be covered. To learn about CraftTweaker read their [official documentation](https://docs.blamejared.com/1.14/).

It is recommended that you read the [technical information]() overview before creating new content using CraftTweaker. Doing so will help you understand the values and what you are doing with them.

NOTE: If you are using 1.14.4 you should refer to [this](https://gist.github.com/Darkhax/691afd19a2a864bbbec34e991f9c7775) page instead. Formulas and balancing was significantly changed as part of 1.15.2.

## Quick Links
- [Soils](https://github.com/Darkhax-Minecraft/BotanyPots/wiki/CraftTweaker-Support#soils)
- [Crops](https://github.com/Darkhax-Minecraft/BotanyPots/wiki/CraftTweaker-Support#crops)
- [Fertilizers](https://github.com/Darkhax-Minecraft/BotanyPots/wiki/CraftTweaker-Support#fertilizers)

## Soils
With CraftTweaker you can add, remove, and modify soils using scripts. Before you can do this you must first import the Soil class into your script file. This is essential for all soil related ZenScript methods. 

```zenscript
import mods.botanypots.Soil;
```

**Creating New Soils**    
This will create a new soil entry that players can use in the botany pot.
- `id` - The id of the new soil. This is a namespaced id an must be in the valid `namespace:path` format.
- `ingredient` - The ingredient used to determine which items/blocks are used to put the soil in a pot.
- `displayState` - The block state to display for the soil in the pot.
- `growthModifier` - Modifies the time a crop takes to grow. 1f = instant growth. 0 = normal growth. -1f = never grows. 0.15 = 15% faster, -0.15 = 15% slower.
- `categories` - An array of categories associated with the new soil.
```zenscript
// Soil.create(String id, IIngredient ingredient, MCBlockState displayState, float growthModifier, String[] categories);
Soil.create("examplepack:rock", <item:minecraft:stone>, <blockstate:minecraft:stone>, 0f, ["rocky"]);
```

**Removing A Soil**    
Removes a soil from the game's data.
```zenscript
// Soil.remove(String id);
Soil.remove("botanypots:soil/podzol");
```

**Changing Soil Tick Rate**    
Changes the tick rate of a given soil.
```zenscript
// Soil.setTicks(String id, int ticks);
Soil.setTicks("botanypots:soil/grass", 1300);
```

**Changing Soil Ingredient**    
Changes the items used to put the soil into the botany pot.
```zenscript
// Soil.setIngredient(String id, IIngredient ingredient);
Soil.setIngredient("botanypots:soil/soul_sand", <item:minecraft:sand>);
```

**Changing Soil Display**    
Changes the block displayed for the soil.
```zenscript
// Soil.setDisplayState(String id, MCBlockState state);
Soil.setDisplayState("botanypots:soil/dirt", <blockstate:minecraft:snow>);
```

**Changing Soil Categories**    
Changes the categories associated with the soil. These are used to match crops to valid soils.
```zenscript
// Add a category to a soil.
// Soil.addCategory(String id, String[] categoriesToAdd);
Soil.addCategory("botanypots:soil/soul_sand", ["nether"]);

// Remove a category from a soil.
// Soil.removeCategory(String id, String[] categoriesToRemove);
Soil.removeCategory("botanypots:soil/soul_sand", ["soul_sand"]);

// Clear all categories from a soil.
// Soil.clearCategories(String id);
Soil.clearCategories("botanypots:soil/farmland");
```

**Getting All Ids**    
This will give you an array of all the known soil ids at the time.

```zenscript
Soil.getAllIds();
```

**Removing All Soil**    
This will completely remove all the soils currently registered. This is useful for if you want to recreate all the data from scratch through scripts. 

```zenscript
Soil.removeAll();
```

## Crops
With CraftTweaker you can modify, remove, and create new crops. Make sure you implement the Crop class in your script before using any of these methods. 

**Create A Crop**    
This can be used to create a new crop. Keep in mind that drops need to be added separately. 
- `id` - The id of the crop. This must be a valid namespaced id.
- `seed` - The item used to plant the crop.
` `display` - The block to display when rendering the crop.
- `ticks` - The amount of ticks it generally takes for the crop to grow.
- `categories` - An array of soil categories this crop can be grown in.

```zenscript
// Crop.create(String id, IIngredient seed, MCBlockState display, int ticks, float multiplier, String[] categories);
Crop.create("examplepack:gold", <item:minecraft:gold_nugget>, <blockstate:minecraft:gold_block>, 3000, ["stone"]);
```

**Remove A Crop**    
Removes a crop based on it's id.
```zenscript
// Crop.remove(String id);
Crop.remove("botanypots:crop/wheat");
```

**Set Seed Item**    
Sets the item used to plant the crop.
```zenscript
// Crop.setSeed(String id, IIngredient seed);
Crop.setSeed("botanypots:crop/wheat", <item:minecraft:diamond>);
```

**Set Display Block**    
Sets the block rendered for the crop.
```zenscript
// Crop.setDisplay(String id, MCBlockState state);
Crop.setDisplay("botanypots:crop/wheat", <blockstate:minecraft:snow_block>);

**Set Tick Rate**    
Sets the crop tick factor. 
```zenscript
// Crop.setTickRate(String id, int tickRate);
Crop.setTickRate("botanypots:crop/wheat", 5000);
```

**Categories**
You can add, remove, and clear categories for a crop. Categories are used to match the valid soils to the crop.
```zenscript
// Crop.addCategory(String id, String[] categories);
Crop.addCategory("botanypots:crop/wheat", ["stone", "snow"]);

// Crop.removeCategory(String id, String[] categories);
Crop.removeCategory("botanypots:crop/wheat", ["dirt"]);

// Crop.clearCategories(String id);
Crop.clearCategories("botanypots:crop/wheat");
```

**Adding Drops**    
This adds a new potential drop to the crop.
- `id` - The id of the crop to add it to.
- `drop` - The item to drop.
- `chance` - The chance it drops.
- `min` - The min amount of that item to give.
- `max` - The max amount of that item to give.
```zenscript
// Crop.addDrop(String id, IItemStack drop, float chance, int min, int max);
Crop.addDrop("botanypots:crop/wheat", <item:minecraft:diamond>, 0.05, 1, 1);
```

**Removing Drops**    
Removes any drops that have a matching item.
```zenscript
// Crop.removeDrop(String id, IIngredient toRemove);
Crop.removeDrop("botanypots:crop/wheat", <item:minecraft:wheat_seeds>);
```

**Getting All Ids**    
This will give you an array of all the known crop ids at the time.

```zenscript
Crop.getAllIds();
```

**Removing All Crops**    
This will completely remove all the crops currently registered. This is useful for if you want to recreate all the data from scratch through scripts. 

```zenscript
Crop.removeAll();
```

**
## Fertilizers
With CraftTweaker you can modify, remove, and create new fertilizers using CraftTweaker. Make sure you implement the Fertilizer class in your script before trying to access fertilizer methods. 

```zenscript
import mods.botanypots.Fertilizer;
```

**Creating Fertilizers**    
Creates a new fertilizer. These can be used to grow crops faster. 
- `id` - The identifier for the fertilizer.
- `ingredient` - The item used for the fertilizer.
- `minTick` - The minimum amount of ticks added by the fertilizer.
- `maxTick` - The maximum amount of ticks added by the fertilizer.
```zenscript
// Fertilizer.create(String id, IIngredient ingredient, int minTick, int maxTick);
Fertilizer.create("examplepack:stick", <item:minecraft:stick>, 250, 550);
```

**Removing Fertilizers**    
This can be used to remove a fertilizer.
```zenscript
// Fertilizer.remove(String id);
Fertilizer.remove("botanypots:fertilizers/bone_meal");
```

**Changing Fertilizer Ticks**    
This will change the growth tick range added by the fertilizer.
```zenscript
// Fertilizer.setTicks(String id, int minTick, int maxTick);
Fertilizer.setTicks("botanypots:fertilizers/bone_meal", 800, 900);
```

**Changing Fertilizer Ingredients**    
Sets the ingredient item that is the fertilizer.
```zenscript
// Fertilizer.setIngredient(String id, IIngredient ingredient);
Fertilizer.setIngredient("botanypots:fertilizers/bone_meal", <item:minecraft:sugar>);
```

**Getting All Ids**    
This will give you an array of all the known fertilizer ids at the time.

```zenscript
Fertilizer.getAllIds();
```

**Removing All Fertilizers**    
This will completely remove all the fertilizers currently registered. This is useful for if you want to recreate all the data from scratch through scripts. 

```zenscript
Fertilizer.removeAll();
```