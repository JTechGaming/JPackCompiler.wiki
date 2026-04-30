Variables follow C-style syntax with a semicolon terminator.
The following variable types are supported:
```
int    -> whole number
float  -> number with decimal point ('f' suffix is required)
double -> number with decimal point
bool   -> true or false
string -> array of characters, string literal wraps the contents in double quotes: ""
```
Examples of definitions would be:
```
int x = 10;
float speed = 1.5f;
double precision = 1.5;
bool active = true;
string name = "hello";
```

### Arrays

Integer arrays are backed by NBT list storage. The size must be a compile-time constant.

```
int scores[4] = {0, 0, 0, 0};
int first = scores[0];
scores[1] = 5;
```

### References

Parameters can be passed by reference using `&`, similar to C++. A reference parameter uses the caller's scoreboard entry directly instead of copying.

```
void increment(int& value) {
    value = value + 1;
}
```

### Implementation

scoreboards

    int       32-bit signed integer, stored as a scoreboard objective
    float     Fixed-point number scaled by 1000 (1.5 is stored as 1500)
    double    Fixed-point number scaled by 1000000
    bool      Integer scoreboard value, 0 or 1
    string    NBT storage string


Array reads generate a per-array helper function with a chain of scoreboard comparisons since Minecraft does not support dynamic NBT list indexing via the macro system.