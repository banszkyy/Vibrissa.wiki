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

> [!NOTE]
> Please don't write complex macros because I don't think they works perfectly. Thank you.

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
point.x = 37; // Set the "x" field to 37
point.y = 81;
```

Structs are live on the stack, so you don't have to explicitly make a new struct.
In the following example, the variable `point` will be initialized with the struct's default value (both `x` and `y` will be `0`)
```
Point point;
```

## Classes
You can define a class as follows:
```
class Man
{
  int Age;
  int Height;
}
```

And construct it like this:
```
Man man = new Man;
man.Age = 25;
man.Height: 170;
```

Classes are live on the HEAP, so if you don't make a new class instance explicitly, the variable will be zero.
```
Man man;
```

If you try to access a field of a class instance that not initialized, a runtime exception will be thrown (expect when you specify the `--no-nullcheck`).

## External Functions

External functions are functions that does not have a body, because the implementation is outside of the program (ie.: in the interpreter as a predefined function, or in a .dll file).

To import an external function, use the `External` attribute with the external function's name as a parameter:
```
[External("stdout")]
void Print(char data);
```
If the return type or parameter types don't match, a compiler exception is thrown.

### Predefined External Functions

> [!NOTE]
> These external functions are only available in default mode.

- "stdin"
  > Reads a key from the console. This blocks the code execution until a key is pressed.
  - Parameters: none
  - Return type: `char`

- "stdout"
  > Writes a character to the standard output stream.
  - Parameters: `char` character
  - Return value: `void`

- "stderr"
  > Writes a character to the standard error stream.
  - Parameters: none
  - Return value: `void`

- "console-set"
  > Sets a character on the console.
  - Parameters: `char` character, `int` x, `int` y
  - Return value: `void`

- "console-clear"
  > Clears the console.
  - Parameters: none
  - Return value: `void`

- "sleep"
  > Pauses the code execution for `t` millisecs.
  - Parameters: `int` t
  - Return value: `void`

- "sin"
  > Returns the sine of `v` angle.
  - Parameters: `float` v
  - Return value: `float`

- "cos"
  > Returns the cosine of `v` angle.
  - Parameters: `float` v
  - Return value: `float`

### Importing .dll files

The compiler searches for .dll files in the source file directory. You can override this location with the `--basepath` command line argument.
All `public static` functions are imported, with names defined in the assembly.
