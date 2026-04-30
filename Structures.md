### Structure and jigsaw generation

The `@structure` annotation generates the worldgen structure JSON required for jigsaw placement.

```
@structure("dungeontest:dungeon_start", "dungeontest:dungeon", "dungeontest:room", "7")
void onStructureLoad() { }
```

Arguments are: structure name, start pool, start jigsaw name, and max depth.

The `@templatePool` annotation generates a worldgen template pool JSON, defining the weighted set of structure pieces used by jigsaw generation.

```
@templatePool("dungeontest:dungeon", [
    ("dungeontest:anchor", 1),
    ("dungeontest:4way", 3),
    ("dungeontest:3way", 2)
])
void onPoolLoad() { }
```

The `.nbt` structure files themselves must be built in-game using structure blocks and placed manually in `data/<namespace>/structure/`. The compiler only generates the JSON wrappers that reference them.

It is important to note that, just like with the dimension api, the compiler does not support generating these structure files _in runtime_, due to datapack limitations. It will generate the required files in compile time.