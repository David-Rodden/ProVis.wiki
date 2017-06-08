
### ProVis is a program that visualizes memory management during a program's runtime.

Compilation
=
Upon running the project, the program tries to make sense of the fed input.
A set of instructions that define the language check the input for syntax errors. The instructions are currently simple and resemble C.

Interface
=
There are 3 sections to the program's interface:
- Program text
- Stack
- Heap

![](https://i.gyazo.com/8974b5661e0533f2923a660288f40fc0.gif)

The program text will display to the user any compilation errors upon running the program. If all is well, the user is allowed to step through the program line-by-line. Doing so will alter the stack and heap.

The stack is a data structure allocated within RAM. When a function or variable is declared, a field is added to the stack that contains a pointer reference to its value located within the heap.

The heap is unstructured data located within RAM. When memory need be allocated for a variable, heap allocation is performed and a reference to it is pushed onto the stack.


Potential Implementations
=
Garbage collection
-
Garbage collection entails searching the heap for any dead references to free-up space.
Upon further development of the program, when the stack is popped, the memory in the heap to which the reference points will be freed.