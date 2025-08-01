
***
Before doing anything, you'll need to know how to create a datapack - a handy guide is here: [Minecraft Wiki: Creating a datapack](https://minecraft.wiki/w/Tutorial:Creating_a_data_pack)

The most important thing to note is that the mod is based around a new `surfaced_biome` data registry, where entries solely consist of a biome coupled with a surface rule source, like this:

```
{
  "biome": "minecraft:end_highlands",
  "surface_rules": {
    "type": "minecraft:block",
    "result_state": {
      "Name": "minecraft:end_stone"
    }
  }
}
```

# Adding biomes to the default configuration

This is pretty straightforward. For starters, you'll need to create as many surfaced biome jsons as you want in `data\<namespace>\cellworld\surfaced_biome\`.

The default nether and end use "weighted" versions of surfaced biomes as their biomes are picked using a weighting system, where higher-weighted biomes are more likely to be picked. So, you will need to create additional json files in `data\<namespace>\cellworld\weighted_surfaced_biome\` with the following format:

```
{
  "cell": "cellworld:end_highlands",
  "weight": 100
}
```
It is NOT recommended to set a weight above 100 since this is the value of the "main" biome's weight in the case of both the nether and end (this is the Nether Wastes and End Highlands biomes respectively).

Once you've made some weighted variants, you just need to add them to a particular tag. The name of this tag is `nether` and `outer end` depending on what dimension you want to add your biomes to. The tag json itself should go in `data\<namespace>\tags\cellworld\weighted_surfaced_biome\`. 

It should look like this:
```
{
  "values": [
    "cellworld:nether_wastes",
    "cellworld:soul_sand_valley",
    "cellworld:warped_forest",
    "cellworld:crimson_forest",
    "cellworld:basalt_deltas",
    "cellworld:gilded_depths"
  ]
}
```
Note: this should contain only your own biomes as this will not replace the existing values.

# Making a custom configuration
## Making a Selection Tree
This is a bit more complex, but allows for quite a few options for how to have biomes distributed in your world. You'll need to start by making a json file for another new data registry, the `cell_selection_tree`, in `data\cellworld\cellworld\cell_selection_tree\`. It is named as such because, not unlike the pre-1.18 vanilla biome system, biomes can be selected through one or more stages by the tree being progressed.

Within a cell selection tree json, the first field to note is `layer_scales`, which contains a list of integers, each representing a voronoi cell layer with the specified scale, which should be from large to small. This can be considered as the "average size" of the cells.

```
"layer_scales": [
    360,
    180,
    90,
    45,
    22,
    11
  ],
```

The other essential field is `first_layer`. It will start off like this:
```
"first_layer": {
    "scale_index": 0,
    "selector": {
```
The `scale_index` field refers to the index in `layer_scales` that is used for sampling. A value of -1 will use per-block sampling and logic, a value of 0 will use the first item in the list (in this case 360), 1 for the second, etc. What this means in practice is that random logic for determining biomes will be done per-block for a value of -1, and in cells of the specified scale for positive values.

Then there's the `selector` field. Going through what every selector and item in the tree does is out of the scope of this guide, but the general idea will be explained. The tree always starts with a `selector` as this is a means of initially picking between multiple biomes in some way. A selector then may contain other selectors, individual surfaced biomes, or even a key to a "subtree" that chooses biomes based on a different cell scale.

The best example for seeing this would be to check out the `end` selection tree, which combines multiple selectors to change what biomes appear based on distance from the end island and using more than one sample scale. Here it is in full:

```
{
  "first_layer": {
    "scale_index": -1,
    "selector": {
      "type": "cellworld:function_value",
      "density_function": {
        "type": "cellworld:dist_to_xz_coord"
      },
      "else": {
        "cell_selector": {
          "type": "cellworld:function_value",
          "density_function": {
            "type": "minecraft:flat_cache",
            "argument": {
              "type": "minecraft:end_islands"
            }
          },
          "else": {
            "subtree": {
              "key": "land_biomes",
              "layer_index": 0
            }
          },
          "entries": [
            {
              "cell": "cellworld:small_end_islands",
              "parameter_value": -0.3
            }
          ]
        }
      },
      "entries": [
        {
          "cell": "cellworld:the_end",
          "parameter_value": 850.0
        }
      ]
    }
  },
  "layer_scales": [
    360,
    180,
    90,
    45,
    22,
    11
  ],
  "layers": {
    "land_biomes": {
      "element": {
        "cell_selector": {
          "type": "cellworld:function_value",
          "density_function": {
            "type": "cellworld:dist_to_xz_coord"
          },
          "else": {
            "cell_selector": {
              "type": "cellworld:random",
              "holder_set": "#cellworld:outer_end"
            }
          },
          "entries": [
            {
              "cell": "cellworld:end_highlands",
              "parameter_value": 1500.0
            }
          ]
        }
      },
      "scale_index": 0 //test
    }
  }
}
```
## Using the Selection Tree
At the moment, a cell selection tree can be used in two places:
1. Within a `cellworld:cellular` biome source
2. Within a `cellworld:cell_selection_tree` surface rule source

What this means is that the cell selection tree can be used within a `noise_settings` json to add cellular surface rules to a dimension, and can be used within a `world_preset` or `dimension` json (as the chunk `generator` within it takes a `biome_source`) to make cellular biomes generate in the world.
