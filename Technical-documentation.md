# Technical documentation

## Overview design ## 

The code from the input box is passed to Interpreter.Interpret(string) where it is handled. Firstly, it is cleared by removing white spaces and separating brackets. In the end, it becomes a list.

The interpreter keeps a register of which instruction is executed by CodePointer. If an instruction does not follow the syntax, the interpreter returns an error code (IRC for short).

DrawSet object handles most of the graphic aspects of the interpreter. Stores the information about: Turtles and their properties (via Turtle class), Layer to be drawn to (via Layer class), and bounds of the screen (via ScreenLimits class). It also covers most of the calculations related to drawing.

In the interpreter class there are two DrawSet objects:
* ActiveGraphic - almost every instruction is executed on it.
* InterpretedGraphic - the last successful interpretation of the graphic.

If interpreter returns an error, ActiveGraphic returns to the last successful state, so to the state of InterpretedGraphic.

If the interpreter returns no error, the ActiveGraphic is copied to InterpretedGraphic. Then the DrawScreen updates to InterpretedGraphic and the final result are shown on the screen.

## Known bugs ##

Due to time constrains, the developers could not implement the WHO command and arithmetic operations.
To make the process of development easier, some significant changes would have to be made to the design of the interpreter:
1. The syntax checker should be moved to a separate library. Despite passing through the same string twice (once for syntax checker and the second for interpreter), it would simplify the code writing process and save memory by limiting graphical objects.
2. The interpreter should also be capable of executing subcodes and not rely on a single pointer.

The graphic of a turtle is not perfectly centered. This is due to its modifications (rotation, scaling) and so far we have not found a simple solution for this problem.
