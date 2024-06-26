# Stack Layout

![](https://raw.githubusercontent.com/BBpezsgo/Interpreter/master/stack.png)

Here you can see the stack layout where the `BASE` is always the same, `TOP` is where the top level statements work, `CALL` is what pushed onto the stack when calling a function, and `FUNC.` where the function statements work. The blue arrows shows where the base pointer points to in the `TOP` or in the `FUNC.` frame.
