The JPack language has 4 keywords that fall under control flow:
* if
* else
* while
* for

The `if` and `else` statements are the simplest:
```
if (x == 10) {
    ...
} else {
    ...
}
```
`if` takes in a condition that **has to** resolve to a boolean. If that condition is met, it will execute whatever is between the braces. If an else statement is chained right after, that will be executed if the condition is _not_ met. `else if` is also supported.

The `while` statement is also fairly simple:
```
while (x < 100) {
    ...
}
```
It also takes in a condition that **has to** resolve to a boolean, and executes whatever is in the braces until the condition is no longer met.

Then for the `for` statement:
```
for (int i = 0; i < 10; i++) {
    ...
}
```
Its arguments are split by semicolons. The first argument is the `initializer`. Here, a variable is initialized, which will act as the loops current index. This is required to be an integer type, and it has to be assigned a value. This does not _have_ to be 0, though this is the most common value.
The second argument is the `condition`. This is checked each iteration, and if it is no longer met, the loop will exit. This condition also **has** to evaluate to a boolean. The third and last argument is the `incrementor`. This describes how the loop index variable changes over time. Typical values for this are `i++` or `i--`. Something like 'i=i-2' is not yet officially supported in the current version of the compiler.

### Implementation

Each if/else branch and loop body compiles to a separate `.mcfunction` file called conditionally. While loops recurse by calling themselves at the end of each iteration.