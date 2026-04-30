### Intrinsic functions

The `@intrinsic` annotation marks a function as a wrapper around a raw Minecraft command. The function body must contain one or more `@cmd` directives. Parameters are interpolated into the command string using `{paramName}` syntax, which the compiler converts to the Minecraft macro system.

```
@intrinsic
void setBlock(int x, int y, int z, string block) {
    @cmd "setblock {x} {y} {z} {block}";
}
```

The compiler emits a macro `.mcfunction` file with `$(paramName)` substitutions, and passes arguments via NBT storage using `function ... with storage`.

For intrinsics that return a value from a command, use `@returns_command`:

```
@intrinsic
@returns_command
int random(int min, int max) {
    @cmd "random value {min}..{max}";
}
```

For intrinsics whose command is an `execute` chain that needs to store a result, use `@store_result_intrinsic`. This is necessary when the result needs to be inserted into the execute chain rather than wrapped with an outer `execute store result`. Use `{__ns}` as a placeholder for the namespace in the storage path.

```
@intrinsic
@store_result_intrinsic
int existsAt(string executor, string selector) {
    @cmd "execute at {executor} store result storage {__ns}:return value int 1 if entity {selector}";
}
```

If you need to capture the result of an `execute` chain, you must use `@store_result_intrinsic`. Using `@returns_command` for execute-based commands will produce invalid nested `execute` syntax.

For intrinsics that write back to a caller variable via a reference parameter, use `@ref_intrinsic`. Reference parameters are passed as two macro variables: `{paramName_player}` for the scoreboard player name and `{paramName_obj}` for the scoreboard objective name.

```
@intrinsic
@ref_intrinsic
void getX(string target, int& x) {
    @cmd "execute store result score {x_player} {x_obj} run data get entity {target} Pos[0] 1";
}
```

Called as:

```
int px = 0;
Player::getX("@p", px);
```