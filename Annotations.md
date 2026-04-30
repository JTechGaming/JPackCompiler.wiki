### Entry points

The `@tick` and `@load` annotations register a function with the Minecraft tick and load function tags.

```
@load
void onLoad() {
    Chat::say("Datapack loaded!");
}

@tick
void onTick() {
    // runs every game tick
}
```