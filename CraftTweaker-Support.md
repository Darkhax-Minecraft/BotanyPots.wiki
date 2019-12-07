This mod has built in support for [CraftTweaker](https://www.curseforge.com/minecraft/mc-mods/crafttweaker). CraftTweaker is a very popular scripting framework for Minecraft that allows mod packs and servers to heavily customize the game. With CraftTweaker you will be able to easily customize the soils, crops, and fertilizers in this mod. Please keep in mind that this is not a tutorial on CraftTwekaer and only concepts relevant to BotanyPots will be covered. To learn about CraftTweaker read their [official documentation](https://docs.blamejared.com/1.14/).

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
```