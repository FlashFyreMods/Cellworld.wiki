
***
Firstly, you'll need to know how to create a datapack - a handy guide is here: [Minecraft Wiki: Creating a datapack](https://minecraft.wiki/w/Tutorial:Creating_a_data_pack)

The most important thing to note is that the mod is based around "Surfaced Biomes" - this is a new data registry, where entries solely consistof a biome coupled with a surface rule source. A simple example looks like this:

```{
  "biome": "minecraft:end_midlands",
  "surface_rules": {
    "type": "minecraft:block",
    "result_state": {
      "Name": "minecraft:end_stone"
    }
  }
}```

# Adding biomes to the default configuration

This is incredibly easy. 

# Making a custom configuration
***
``