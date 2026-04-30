The datapack namespace is derived from the first input file's name. The standard library should therefore be passed after your own source file, even though all files are concatenated before compilation.
For example:
```
JPackCompiler -i mygame.jpack -i stdlib.jpack -o "C:/minecraft/saves/MyWorld/datapacks/output"
```
would result in the namespace of the datapack being: `mygame`

The output directory is wiped and regenerated on every compilation. The compiler checks that the output directory looks like a JPack output before wiping it, to avoid accidentally deleting unrelated files. Use `-f` to bypass this check.

The output directory will contain a complete datapack:

```
output/
  pack.mcmeta
  data/
    minecraft/
      tags/
        function/
          tick.json
          load.json
    <namespace>/
      function/
        <function name>.mcfunction
```

## Generated output

The compiler adds source location comments to the generated `.mcfunction` files to help with debugging.

```
# Generated from function 'onTick' [line 5]

# [line 7]
scoreboard objectives add test__x_0001 dummy
scoreboard players set test test__x_0001 10
```

Note that the line numbers may not match up with the line numbers of your source file if you have included any other source files, like the standard library. The standard library is, at the time of writing, almost 500 lines long. So if your code is only 40 lines, and output code shows line number 510, then you have to look at how long the included source files are and subtract that to find the line number in your code.

Scoreboard objective names follow the format `<namespace>__<varname>_<counter>` where the namespace is truncated to 6 characters and the counter is a 4-digit hex value. Minecraft removed the 16-character objective name limit in 1.18, so this truncation may be relaxed in a future compiler version.

Temporary scoreboard entries created during expression evaluation are automatically removed after each statement. Local variable entries are removed when the function exits.