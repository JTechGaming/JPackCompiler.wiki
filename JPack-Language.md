This chapter will explain all features of the language, and how they are implemented in codegen.
The file extension of the language is `.jpack`, which has syntax highlighting if you installed the [extension](https://github.com/JTechGaming/JPackCompiler/wiki/Extension).
The language does not use the concept of header files, and instead uses a single `jpack` file for the full source.
If one source file includes another, the root file, which is the file provided as the first -i argument to the compiler, will get all files it includes appended to it.
This means functions are required to be defined before they are called.

### Syntax

You will find that the JPack languages shares a lot of syntax with C++. Look at the following example:
```
Server::schedule(schedulePlacement(), 20);
```
You can see that the language uses double colons to access a namespace member. So in this case, `Server::schedule` accesses the `schedule` function in the `Server` namespace.
You can also see that arguments to function calls are wrapped in parentheses, and code execution blocks are wrapped in braces:
```
void schedulePlacement() {
    ...
}
```
An example function definition with arguments could look like this:
```
void schedulePlacement(int time) {
    ...
}
```
Where `int` is the variables type and `time` it's identifier name.
Here, `void` is the functions return type.
You can read more about [variables](https://github.com/JTechGaming/JPackCompiler/wiki/Variables) and [functions](https://github.com/JTechGaming/JPackCompiler/wiki/Functions) in their corresponding chapters.

You can also see that statements end with a semicolon:
```
return a + b;
```
And functions use the `return` keyword to return a value. At the moment only integer or void values are supported as a return type.