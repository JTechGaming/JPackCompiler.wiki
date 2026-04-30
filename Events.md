### Event functions

The `@event` annotation registers a function as an advancement reward, firing when a Minecraft game event occurs.

```
@event("minecraft:player_killed_entity")
@revoke
void onKill() {
    Chat::say("You got a kill!");
}
```

`@revoke` automatically appends an advancement revoke command to the function, allowing it to fire repeatedly. Without `@revoke` the advancement fires only once per player.

A condition can be supplied as a second argument to filter which entities trigger the event:

```
@event("minecraft:player_killed_entity", "{\"entity\":{\"type\":\"minecraft:zombie\"}}")
@revoke
void onZombieKill() {
    Player::give("@s", "minecraft:rotten_flesh", 1);
}
```

Event functions execute as the player who triggered the advancement, so `@s` refers to that player inside the function body.
