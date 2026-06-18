# Runtime Interface

The language was designed to be easily embedded into environments and runtimes, which sometimes requires you to call a runtime specific API function from the language, or call a function implemented in the language itself.

## External Functions

External functions are functions that only have the function signature defined and the body written somewhere in C#. They often used to implement environment specific APIs.

To import an external function, use the `External` attribute with the external function's name as a parameter:

```cs
[External("stdout")]
void print(u8 data);
```

If the return type or parameter types don't match, a compiler error will be made.

### Predefined External Functions

- "stdin"
  > Reads a character from the standard input stream. This blocks the code execution until a character read.
  - Parameters: none
  - Return type: `u8`

- "stdout"
  > Writes a character to the standard output stream.
  - Parameters: `u8` character
  - Return value: `void`

## External constants

External constants are values coming from the runtime that can be used in the language.

To use an external constant, use the `External` attribute on a constant.

```cs
[External("meow")]
const i32 meow;
```

You can also set a default value to the constant, which will be used when the external constant doesn't exists.

## Exposed functions

Exposed functions are functions that are implemented in the language, but can be called by the runtime. These functions will always be compiled (because the compiler doesn't know if you want to call the function later or not).

To make a function exposed, use the `Expose` attribute:

```cs
[Expose("meow")]
i32 meow()
{
  printline("meow!");
}
```

Note that exposed functions can only be called after the interpreter finished running. If in the top level statements there's an infinity loop, you'll never be able to call any exposed functions.
