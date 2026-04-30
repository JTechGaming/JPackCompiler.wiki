One of the included example projects is a dungeon generator.
It uses a marker entity to define the portal center, detects nearby players each tick, and teleports them to a custom void dimension with a short delay to allow chunk loading. Then uses a jigsaw to generate the dungeon in that void world.

```
@load
void onLoad() {
    Entity::summon("minecraft:marker", 0, 100, 0);
    Entity::tag("@e[type=minecraft:marker]", "portal_center");
}

void placeDungeonForPlayer() {
    World::placeJigsaw("dungeontest:dungeon", "dungeontest:start", 7, 0, 100, 0);
    Entity::removeTag("@s", "entering_void");
    Entity::clearEffect("@s");
}

void schedulePlacement() {
    Server::executeAsInDimension("@a[tag=entering_void]", "mygame:void_world", placeDungeonForPlayer());
}

void teleportNearbyToVoid() {
    int close = Entity::exists("@s[distance=..2]");
    if (close == 1) {
        Entity::tag("@s", "entering_void");
        Entity::effect("@s", "minecraft:darkness", 2, 255);
        Entity::effect("@s", "minecraft:levitation", 2, 0);
        Entity::teleportToDimension("@s", "mygame:void_world", 0, 100, 0);
        Server::schedule(schedulePlacement(), 20);
    }
}

@tick
void onTick() {
    int near = Entity::existsAt("@e[tag=portal_center,limit=1]", "@a[distance=..2]");
    if (near == 1) {
        Server::executeAsAt("@a", "@e[tag=portal_center,limit=1]", teleportNearbyToVoid());
    }
}
```

The 20 tick delay before placing the jigsaw structure gives the destination dimension time to load after the player arrives. The darkness and levitation effects hide the generation from the player.