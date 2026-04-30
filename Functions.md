```
int add(int a, int b) {
    return a + b;
}

void greet(string player) {
    Chat::say("Hello!");
}
```

### Passing a function reference to an intrinsic

(If you do not know what an [intrinsic](https://github.com/JTechGaming/JPackCompiler/wiki/Intrinsics) is yet, read up on it first)
When a string parameter of an intrinsic receives a function call expression, the compiler extracts the function path at compile time instead of evaluating the call. This is used with `Server::schedule` and `Server::executeAsAt`:

```
void announceWinner() {
    Chat::say("The winner has been decided!");
}

Server::schedule(announceWinner(), 200);
Server::executeAsAt("@a", "@e[tag=portal]", announceWinner());
```

The arguments to the inner call are discarded only the function path is used. The called function must be a zero-argument function or a wrapper that has the desired behaviour baked in. Additionally, this system currently does not support inner calls that have a return value other than `void`.

### Implementation

Functions compile to individual `.mcfunction` files. Parameters are passed via scoreboard operations for numeric types and NBT storage for strings. Return values use the `/return` command introduced in Minecraft 1.20.