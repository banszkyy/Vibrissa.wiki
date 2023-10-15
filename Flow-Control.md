# Flow Control

You can use some basic flow controls to create loops and branches.

## Branches
```
if (condition) {
  // ...
};
```
As you can see, **you need to put a ';' after the statement**.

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
Three statements must be specified after the `for` keyword: variable declaration, any statement with a value, any statement.

### While loop
```
while (condition) {
  // ...
};
```
