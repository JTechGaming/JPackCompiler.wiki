### Player position

`Player::getX`, `Player::getY`, and `Player::getZ` return the integer block coordinate of the target entity. `Player::getXFloat`, `Player::getYFloat`, and `Player::getZFloat` return the coordinate scaled by 1000 to match the float fixed-point system, giving sub-block precision.

```
int px = 0;
int py = 0;
int pz = 0;
Player::getX("@p", px);
Player::getY("@p", py);
Player::getZ("@p", pz);
World::setBlock(px, py + 2, pz, "minecraft:diamond_block");
```

### Score manipulation

`Server::addObjective` and `Server::removeObjective` manage scoreboard objectives. `Server::setScore`, `Server::getScore`, `Server::addScore`, and `Server::removeScore` manipulate player scores on existing objectives. This is the primary mechanism for persistent state that survives across ticks.

```
// in onLoad:
Server::addObjective("kills", "playerKillCount");

// in onTick:
int kills = 0;
Server::getScore("@p", "kills", kills);
```