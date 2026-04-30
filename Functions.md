### Functions

```
int add(int a, int b) {
    return a + b;
}

void greet(string player) {
    Chat::say("Hello!");
}
```

### Implementation

Functions compile to individual `.mcfunction` files. Parameters are passed via scoreboard operations for numeric types and NBT storage for strings. Return values use the `/return` command introduced in Minecraft 1.20.