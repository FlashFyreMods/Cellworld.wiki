
***
Before doing anything, you'll need to know how to create a datapack - a handy guide is here: [Minecraft Wiki: Creating a datapack](https://minecraft.wiki/w/Tutorial:Creating_a_data_pack)

The most important thing to note is that the mod is based around "Surfaced Biomes". This is a new data registry where entries solely consist of a biome coupled with a surface rule source. For example:

```
{
  "biome": "minecraft:end_midlands",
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

# Making a custom configuration