### Dimension generation

The `@dimension` annotation generates the JSON files required for a custom dimension. The annotated function is automatically registered as a load function.

```
@dimension("void_world")
@dimensionType("{\"ultrawarm\":false,\"natural\":true,\"has_skylight\":true,\"has_ceiling\":false,\"ambient_light\":0.0,\"bed_works\":false,\"respawn_anchor_works\":false,\"has_raids\":true,\"piglin_safe\":false,\"monster_spawn_block_light_limit\":0,\"monster_spawn_light_level\":7,\"height\":256,\"min_y\":0,\"logical_height\":256,\"coordinate_scale\":1.0,\"infiniburn\":\"#minecraft:infiniburn_overworld\",\"effects\":\"minecraft:overworld\"}")
void onVoidWorldLoad() {
    Chat::say("Void world loaded!");
}
```

`@dimensionType` accepts a raw JSON string defining the dimension type properties. If omitted, a default overworld-like dimension type is used. A `@dimensionGenerator` annotation can also be provided with a raw JSON string to override the default flat void generator.

This generates two files: `data/<namespace>/dimension_type/<name>.json` and `data/<namespace>/dimension/<name>.json`.

It is important to note that due to datapack limitations, this annotation does not support generating dimensions _at runtime_. It will generate them in compile time, and the attached function will be called in `onLoad`.