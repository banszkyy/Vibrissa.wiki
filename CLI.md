# Command Line Interface

## Arguments

`vibrissa [options...] source`

- `--help` Prints some information about the program
- `--verbose` Prints some information about the compilation process
- `--format bytecode|brainfuck|il` Specifies which generator to use.
- `--debug` Launches the debugger screen
- `--output <file>` Writes the generated code to the specified file (this option only works for brainfuck)
- `--throw-errors` Crashes the program whenever an exception thrown. This is useful for me for debugging.
- `--print-instructions` Prints the generated instructions before execution
- `--print-memory` Prints the memory after execution
- `--basepath directory` Sets the path where source files will be searched for `using` statements. [read more](https://github.com/banszkyy/Vibrissa/wiki/Basic-Features#imports)
- `--dont-optimize` Disables all optimization
- `--no-debug-info` Disables debug information (if you compiling into brainfuck, generating debug information will take a lot of time)
- `--stack-size size` Specifies the stack size
- `--heap-size size` Specifies the heap size

> [!NOTE]
> **Heap size in Brainfuck:**
> 
> - If you specify zero the heap will not be initialized and wherever you try to access it, it will not compile.
> - The heap size cannot be larger than 126, sorry 🤷‍♀️

- `--no-nullcheck` Disables null check generation when dereferencing a pointer
