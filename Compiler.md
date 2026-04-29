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