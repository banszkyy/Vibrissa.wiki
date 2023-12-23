## Extension functions

You can define an extension function as follows:
```
int Add(this int a, int b) {
  return a + b;
}
```
If the first parameter defined with the `this` modifier, the function can be called like this:
```
int sum = 57.Add(2);
```
You can also call an extension function in a normal way:
```
int sum = Add(57, 2);
```

## Macros

You can define a macro as follows:
```
macro Add(a, b) {
  return a + b;
}
```

And inline it like a normal function:
```
int sum = (57, 2);
```

Macros are inlined, which means that anything that can be evaulated at compile time, will be evaulated (expect when the `--dont-optimize` is specified).
So in the example, the `sum` variable will be initialized with `59` and no addition will be perfomed at runtime.

⚠ **NOTE:** Please don't write complex macros because I don't think they works perfectly. Thank you.

## Structs

You can define a struct as follows:
```
struct Point
{
  int x;
  int y;
}
```

And construct it like this:
```
Point point = new Point;
point.x = 37;
point.y = 81;
```

Structs are live on the stack, so you don't have to explicitly make a new struct.
In the following example, the variable `point` will be initialized with the struct's default value (both `x` and `y` will be `0`)
```
Point point;
```