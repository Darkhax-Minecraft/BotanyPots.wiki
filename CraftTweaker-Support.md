This mod has built in support for [CraftTweaker](https://www.curseforge.com/minecraft/mc-mods/crafttweaker). CraftTweaker is a very popular scripting framework for Minecraft that allows mod packs and servers to heavily customize the game. With CraftTweaker you will be able to easily customize the soils, crops, and fertilizers in this mod. Please keep in mind that this is not a tutorial on CraftTwekaer and only concepts relevant to BotanyPots will be covered. To learn about CraftTweaker read their [official documentation](https://docs.blamejared.com/1.14/).

## Quick Links
- [Soils](https://github.com/Darkhax-Minecraft/BotanyPots/wiki/CraftTweaker-Support#soils)
- [Crops](https://github.com/Darkhax-Minecraft/BotanyPots/wiki/CraftTweaker-Support#crops)
- [Fertilizer](https://github.com/Darkhax-Minecraft/BotanyPots/wiki/CraftTweaker-Support#fertilizer)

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
- `tickRate` - The tick rate for the soil.
- `categories` - An array of categories associated with the new soil.
```zenscript
// Soil.create(String id, IIngredient ingredient, MCBlockState displayState, int tickRate, String[] categories);
Soil.create("examplepack:rock", <item:minecraft:stone>, <blockstate:minecraft:stone>, 100, ["rocky"]);
```

**Removing A Soil**    
Removes a soil from the game's data.
```zenscript
// Soil.remove(String id);
Soil.remove("botanypots:podzol");
```

**Changing Soil Tick Rate**    
Changes the tick rate of a given soil.
```zenscript
// Soil.setTicks(String id, int ticks);
Soil.setTicks("botanypots:grass", 1300);
```

**Changing Soil Ingredient**    
Changes the items used to put the soil into the botany pot.
```zenscript
// Soil.setIngredient(String id, IIngredient ingredient);
Soil.setIngredient("botanypots:soul_sand", <item:minecraft:sand>);
```

**Changing Soil Display**    
Changes the block displayed for the soil.
```zenscript
// Soil.setDisplayState(String id, MCBlockState state);
Soil.setDisplayState("botanypots:dirt", <blockstate:minecraft:snow>);
```

**Changing Soil Categories**    
Changes the categories associated with the soil. These are used to match crops to valid soils.
```zenscript
// Add a category to a soil.
// Soil.addCategory(String id, String[] categoriesToAdd);
Soil.addCategory("botanypots:soul_sand", ["nether"]);

// Remove a category from a soil.
// Soil.removeCategory(String id, String[] categoriesToRemove);
Soil.removeCategory("botanypots:soul_sand", ["soul_sand"]);

// Clear all categories from a soil.
// Soil.clearCategories(String id);
Soil.clearCategories("botanypots:farmland");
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
Fertilizer.remove("botanypots:bonemeal");
```

**Changing Fertilizer Ticks**    
This will change the growth tick range added by the fertilizer.
```zenscript
// Fertilizer.setTicks(String id, int minTick, int maxTick);
Fertilizer.setTicks("botanypots:bonemeal", 800, 900);
```

**Changing Fertilizer Ingredients**    
Sets the ingredient item that is the fertilizer.
```zenscript
// Fertilizer.setIngredient(String id, IIngredient ingredient);
Fertilizer.setIngredient("botanypots:bonemeal", <item:minecraft:sugar>);
```

**Getting All Ids**    
This will give you an array of all the known fertilizer ids at the time.

```zenscript
Fertilizer.getAllIds();
```

**Removing All Soil**    
This will completely remove all the fertilizers currently registered. This is useful for if you want to recreate all the data from scratch through scripts. 

```zenscript
Fertilizer.removeAll();
```