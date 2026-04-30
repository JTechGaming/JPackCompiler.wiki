The standard library is included in one big file called `stdlib.jpack`
It can easily be included in any of your projects by doing:
`#include stdlib.jpack`
Note that at this time, the compiler does not have support for preprocessor directives like `#pragma once`, so if you use the standard library but also use multiple source files that all use them, make sure to only include each source file, including stdlib, once. For stdlib, it is recommended to just include it at the top of the main source file, and include any additional source files after. If those source files also use stdlib, then do not use `#include stdlib.jpack` in those files.

Although all stdlib functions are in the same file, they are divided up into multiple different namespaces.
These are:
* [World](https://github.com/JTechGaming/JPackCompiler/wiki/World)
* [Entity](https://github.com/JTechGaming/JPackCompiler/wiki/Entity)
* [Player](https://github.com/JTechGaming/JPackCompiler/wiki/Player)
* [Chat](https://github.com/JTechGaming/JPackCompiler/wiki/Chat)
* [Sound](https://github.com/JTechGaming/JPackCompiler/wiki/Sound)
* [Server](https://github.com/JTechGaming/JPackCompiler/wiki/Server)
* [Math](https://github.com/JTechGaming/JPackCompiler/wiki/Math)
* [NBT](https://github.com/JTechGaming/JPackCompiler/wiki/NBT)
* [Team](https://github.com/JTechGaming/JPackCompiler/wiki/Team)