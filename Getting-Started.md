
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

# Making a custom configuration