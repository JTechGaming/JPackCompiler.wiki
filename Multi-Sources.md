The datapack namespace is derived from the first input file's name. This means you can't just compile multiple datapacks at once with a single command. Additionally, it is recommended to, if you use functions from a source file in another source file to use the `#include` directive, instead of manually adding the source file to the compiler using `-i`.

### Example
testProj.jpack:
```
#include "utils.jpack"

@load
void onLoad() {
    int value = doubleVal(5);
    Chat::sayInt(value);
}
```

utils.jpack:
```
int doubleVal(int value) {
    return value * 2;
}
```

Compiler args:
```
JPackCompiler -i testProj.jpack -o C:/minecraft/saves/MyWorld/datapacks/testProj
```