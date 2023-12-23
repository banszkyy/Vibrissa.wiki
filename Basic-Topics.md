# Comments
Anything between `//` and the end of the line is considered a comment and will not be compiled.

You can also use `/*` and `*/` to add a multiline comment.

# Built-in Types
- `int` 32-bit signed integer
- `float` 32-bit floating point number
- `byte` 8-bit unsigned integer
- `char` 16-bit unsigned integer

## Booleans
There is no boolean type defined explicitly. Any zero value is interpreted as false, everything else is true.

# Variables

You can specify a local or global variable as follows:
```
int number = 46;
```

If no initial value is defined, the default value will be assigned:
```
int number;
```

You can use the `var` keyword to specify the type of a variable based on its initial value:
```
var number = 46;
```

## Local variables
Any variable defined in a function will be available in its scope.

## Global variables
Any variable defined at the top level will be available throughout the whole program (including other files).

# Flow Control

You can use some basic flow controls to create loops and branches.

## Branches
```
if (condition) {
  // ...
}
```

```
if (condition) {
  // ...
} elseif (condition) {
  // ...
} else {
  // ...
}
```

## Loops

You can create two types of loops: `for` loops and `while` loops.
You can stop the loop with the `break` keyword. `continue` isn't supported.

### While loop
```
while (condition) {
  // ...
}
```

### For loop
```
for (int iterator; iterator < length; iterator++) {
  // ...
}
```
Three statements must be specified after the `for` keyword: variable declaration (executed once before the loop), any statement with a return value (executed every time before the loop, if it evaulates to false, the loop will stops) and any statement (executed every time after the loop).

# Functions

You can define a function as follows:
```
// This will return the sum of "a" and "b" parameters.
int Add(int a, int b) {
  return a + b;
}
```
If the function will not return anything, use the `void` keyword as a type.

If you don't return any value, the return type's default value will be returned.
```
int Booleanish(int condition) {
  if (condition) {
    return 1;
  }
  // If the "condition" is false, it will return 0
}
```

## Calling functions

You can call a function as follows:
```
int sum = Add(33, 52);
```
If you do not assign the return value to anything or use it in another expression, it is discarded.