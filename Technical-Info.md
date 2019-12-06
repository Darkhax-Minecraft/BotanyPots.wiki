This page contains a bunch of technical information about the mod such as math formulas and raw data. Please keep in mind that all of this data only describes the default behavior of the mod. If you are using additional mods or using the mod as part of a modpack this data may no longer be accurate. 

## Growth Time Calculations
The growth time of a crop is the amount of game ticks it takes for a newly planted seed to reach the stage of being a mature and valid for harvest. The formula to calculate this value has three factors. **Soil Tick Rate** is the base growth rate for the soil block used. **Crop Growth Ticks** is the general growth rate for the crop. **Crop Growth Modifier** is an additional modifier defined by the crop which can be used to adjust the over all speed. 

**Growth Time = [Soil Tick Rate] X [Crop Growth Modifier] X [Crop Growth Ticks]**

**Example:** If you plant a wheat seed on farmland soil, the soil tick rate is 200, the crop growth modifier is 1.2, and the crop growth ticks is 3. If we plug these values into the above formula we get the following amount of ticks. Keep in mind that 20 game ticks equal one real world second. If you want to get the amount of real world time divide the result of the formula by 20. 

*Growth Time = 200 \* 1.2 \* 3* = 720 Game Ticks (36 seconds)

## Reloads And Existing Pots?
When using the reload command all of the crop, soil, and fertilizer information will be recalculated. This includes any datapacks, mod support, and CraftTweaker scripts that may be in use. For performance reasons the crop and soil in a pot are cached instead of looking up the information multiple times per frame and tick. Unfortunately this has the side effect of creating a hard reference to the old information. This means that if you change the crop or soil data for a crop or soil already in a pot, that specific pot will act as if the data had not been changed. This is a temporary issue and is fixed by reloading the chunk/world, or by harvesting the crop. **As a general reminder, the vanilla /reload command is not intended for production use. It is a debug tool and using it can cause syncing issues. This goes for all mods and not just Botany Pots.**


## Vanilla Soils
| Id                     | Item        | Categories          | Tick Rate |
|------------------------|-------------|---------------------|-----------|
| botanypots:farmland    | Farmland    | dirt, farmland      | 200       |
| botanypots:mycelium    | Mycelium    | dirt, mushroom      | 300       |
| botanypots:podzol      | Podzol      | grass, dirt, podzol | 190       |
| botanypots:coarse_dirt | Coarse Dirt | dirt, coarse_dirt   | 250       |
| botanypots:end_stone   | End Stone   | end_stone           | 400       |
| botanypots:soul_sand   | Soul Sand   | soul_sand           | 400       |
| botanypots:dirt        | Dirt        | dirt                | 250       |
| botanypots:grass       | Grass Block | grass, dirt         | 240       |

## Vanilla Crops
| Id                            | Seed               | Soil Categories | Growth Ticks | Growth Modifier |
|-------------------------------|--------------------|-----------------|--------------|-----------------|
| botanypots:orange_tulip       | Orange Tulip       | dirt            | 1            | 2.5             |
| botanypots:lily_of_the_valley | Lily of the Valley | dirt            | 1            | 3.5             |
| botanypots:beetroot           | Beetroot Seeds     | farmland        | 3            | 1.2             |
| botanypots:sunflower          | Sunflower          | dirt            | 1            | 3.5             |
| botanypots:brown_mushroom     | Brown Mushroom     | mushroom        | 4            | 1.0             |
| botanypots:pumpkin            | Pumpkin Seeds      | farmland        | 3            | 2.0             |
| botanypots:red_mushroom       | Red Mushroom       | mushroom        | 4            | 1.0             |
| botanypots:red_tulip          | Red Tulip          | dirt            | 1            | 2.5             |
| botanypots:cornflower         | Cornflower         | dirt            | 1            | 3.5             |
| botanypots:peony              | Peony              | dirt            | 1            | 3.5             |
| botanypots:oxeye_daisy        | Oxeye Daisy        | dirt            | 1            | 3.5             |
| botanypots:pink_tulip         | Pink Tulip         | dirt            | 1            | 2.5             |
| botanypots:carrots            | Carrot             | farmland        | 3            | 1.2             |
| botanypots:potatoes           | Potato             | farmland        | 3            | 1.2             |
| botanypots:poppy              | Poppy              | dirt            | 1            | 2.5             |
| botanypots:dandelion          | Dandelion          | dirt            | 1            | 2.5             |
| botanypots:lilac              | Lilac              | dirt            | 1            | 3.5             |
| botanypots:sweet_berries      | Sweet Berries      | dirt            | 3            | 0.8             |
| botanypots:white_tulip        | White Tulip        | dirt            | 1            | 2.5             |
| botanypots:allium             | Allium             | dirt            | 1            | 2.5             |
| botanypots:blue_orchid        | Blue Orchid        | dirt            | 1            | 2.5             |
| botanypots:chorus_flower      | Chorus Flower      | end_stone       | 4            | 1.0             |
| botanypots:fern               | Fern               | grass           | 1            | 0.8             |
| botanypots:wheat              | Wheat Seeds        | farmland        | 3            | 1.2             |
| botanypots:azure_bluet        | Azure Bluet        | dirt            | 1            | 2.5             |
| botanypots:nether_wart        | Nether Wart        | dirt            | 1            | 2.5             |
| botanypots:melon              | Melon Seeds        | farmland        | 3            | 2.0             |
| botanypots:rose_bush          | Rose Bush          | dirt            | 1            | 3.5             |

## Vanilla Fertilizers
| Id                  | Item      | Min Ticks | Max Ticks |
|---------------------|-----------|-----------|-----------|
| botanypots:bonemeal | Bone Meal | 50        | 80        |
