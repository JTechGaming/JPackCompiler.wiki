The language comes with a few basic operators to perform logic on variables:
```
Arithmetic:    +  -  *  /  %
Comparison:    ==  !=  <  >  <=  >=
Logical:       &&  ||  !
Assignment:    =
Increment:     ++  --
Scope:         ::
```

Arithmetic, comparison and logical operators all require a left AND right operand. Like this:
```
leftVal + rightVal
```

Assignment operators only apply to variable initialization or updating it's value, and therefore looks like this:
```
varName = literal or other variable identifier
```

Increment operators only have a left operand:
```
varName++
```

The scope operator is used to access a namespace member like so:
```
NamespaceName::memberName
```
A member can be a class, struct, enum, function, or variable.