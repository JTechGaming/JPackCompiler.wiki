A class is defined like this:
```
class Player {
    ...
};
```
Where `Player` is the class name.
The braces encapsulate the contents of the class, and it is ended with a semicolon.

Classes in JPack can have private and public members:
```
class Player {
public:
    int health = 100;
    string name = "test";
private:
    float speed = 1.5f;
    bool isAlive = true;
};
```
This means that outside of this class, `Player.health` is valid, but `Player.isAlive` is not. Only inside the functions of this class can you use the private members.

Structs are defined very similarly to classes:
```
struct Point {
    ...
};
```
With the difference being that it does not have private members, and thus all members are public:
```
struct Point {
    int x = 0;
    int y = 0;
};
```

As for enums, the definition is the same:
```
enum Direction {
    ...
};
```
But the values defined in it are enum members:
```
enum Direction {
    NORTH,
    SOUTH,
    EAST,
    WEST
};
```
Optionally, they can have assigned **integer** values:
```
enum Direction {
    NORTH = 0,
    SOUTH = 1,
    EAST = 2,
    WEST = 3
};
```