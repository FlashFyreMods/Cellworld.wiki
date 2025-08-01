
***
Before doing anything, you'll need to know how to create a datapack - a handy guide is here: [Minecraft Wiki: Creating a datapack](https://minecraft.wiki/w/Tutorial:Creating_a_data_pack)

The most important thing to note is that the mod is based around "Surfaced Biomes". This is a new data registry where entries solely consist of a biome coupled with a surface rule source. For example:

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