# Comments
Anything between `//` and the end of the line is considered a comment and will not be compiled.

You can also use `/*` and `*/` to add a multiline comment.

# Built-in Types
- `int` 32-bit signed integer number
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
Any variable defined  at the top level will be available throughout the program.

# Flow Control

You can use some basic flow controls to create loops and branches.

## Branches
```
if (condition) {
  // ...
};
```
As you can see, **you have to put a ';' after the statement**.

```
if (condition) {
  // ...
} elseif (condition) {
  // ...
} else {
  // ...
};
```

## Loops

You can create two types of loops: `for` loops and `while` loops.
You can stop the loop with the `break` keyword.

### For loop
```
for (int iterator; iterator < length; iterator++) {
  // ...
};
```
Three statements must be specified after the `for` keyword: variable declaration (executed once before the loop), any statement with a value (executed every time before the loop) and any statement (executed every time after the loop).

### While loop
```
while (condition) {
  // ...
};
```

# Functions

You can define a function as follows:
```
int Add(int a, int b) {
  return a + b;
}
```
This will return the sum of `a` and `b` parameters.
If the function will not return anything, use the `void` keyword as a type.

If you don't return any value, the default will be returned.
```
int Booleanish(int condition) {
  if (condition) {
    return 1;
  };
}
```
This function will return `1` if `condition` is not zero, else its returns `0`;

## Calling functions

You can call a function as follows:
```
int sum = Add(33, 52);
```
If you do not assign the return value to anything or use it in another expression, it is discarded.