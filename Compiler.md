## Usage
Usage of the compiler is fairly simple.
First, you will have to download it, which you can either do by downloading the source code and building it yourself, or by downloading the latest [release](https://github.com/JTechGaming/JPackCompiler/releases).
Once you have the `.exe` ready, open up a terminal, and run the program like this:
```
JPackCompiler -i <file> [-i <file> ...] -o <output> [-d]
```

Here you would replace `<file>` with the path to your `.jpack` source file. If `<output>` is left blank, it will create a `/output` directory in the same folder as the JPackCompiler exe file.
There are some additional flags you could provide:

**Options**

    -i, --input     Input .jpack source file. Can be specified multiple times.
    -o, --output    Output directory for the generated datapack. Defaults to "output".
    -d, --debug     Print debug output including tokens, AST, and codegen details.
    -f, --force     Force overwrite of output directory even if it does not appear to be a JPack output.
    -v, --version   Print the compiler version.
    -h, --help      Print usage information.

An example of a run:

```
JPackCompiler -i mygame.jpack -i stdlib.jpack -o C:/minecraft/saves/MyWorld/datapacks/mygame
```

## Limitations

- At the moment, the compiler does not do any kind of optimization of your code. In a regular language, if you were to declare a variable and immediately print it and not use it again, the compiler would just inline the literal instead. This compiler does not do this yet which means declaring more variables then you have to could make for a significant performance hit.
- Multiplication and division between two variables works, but there is no native floating point arithmetic. Float and double values use fixed-point integer arithmetic with potential precision loss on repeated multiplication.
- Recursive functions work but share parameter scoreboard entries, so a function calling itself will overwrite its own parameters before the recursive call completes.
- Classes and structs are parsed and represented in the AST but are not yet implemented in codegen. Enums are similarly parsed but not yet compiled.
- Target selectors containing conditions such as `@a[tag=something]` may cause issues in some contexts due to how curly braces are handled in the macro system. Use `@store_result_intrinsic` for execute-chain selectors.
- `Server::schedule` only works correctly with zero-argument functions or wrapper functions. Arguments passed to the inner function call are discarded at compile time.
- Array writes via index assignment are supported but the `__array_set` macro helper requires the array name to be passed explicitly, which is not yet fully automated.
- The portal dimension transition uses a fixed 20-tick delay for chunk loading which may be insufficient on very slow machines or servers.