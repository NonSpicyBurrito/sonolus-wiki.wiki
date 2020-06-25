Sonolus Intermediate Language
===

Scripting directly using nodes is very inefficient, due to very low level of abstraction provided by nodes.\
It is recommended to script with a higher level language (or create your own) and compile/transpile down to nodes instead.

Sonolus Intermediate Language (SIL) is created for this purpose.\
It is far from a modern language, as it has very limited features. However it is enough to for the purpose of scripting game levels.


Compiler
---

SIL code is stored as plain text can be edited in any text editor.\
To compile it from SIL code to **level.json**, use https://sonolus.com/developer/compiler/

When inputting level (JSON), you do not need to provide **scripts** and **nodes** key.\
Instead they will be generated from SIL code and injected.


Language Features
---

The best way to explore language features is to use the compiler and compare input SIL code with output nodes.


#### Values

Numeric values will be compiled to value nodes.
```
1
0.5
-3
```


#### Functions

Functions take the form of **Func(...)** and will be compiled to function call nodes.\
Arguments are passed in inside **(...)** and separated by space.
```
Add(1 2 3)
Multiply(4 5)
Log(6)
```


#### Alias

Aliases can be assigned to terms via **Alias:...** and they will be pointed to in nodes.
```
LevelData:1
*Time:0
Time:Get(LevelData *Time)

PI:3.14159
Sin(Multiply(Time PI))
```


#### Script Callback

Aliases with the form of **#n.callback@order** will be assigned as the entry node of callback for nth script.
Order is optional and will default to 0.
```
true:1
#0.shouldSpawn:true
```


#### Whitespace

Whitespaces between lines and arguments are ignored.
```
#0.updateParallel:Draw(
    TextureNote
    0 0
    0 1
    1 1
    1 0
    NoteZ
    NoteAlpha
)
```


#### Comment

Lines start with **//** are ignored.
```
// Return true X position of note, taking into account mirror
TrueX:Multiply(
    // Returns -1 if mirrored, otherwise 1
    If(
        OptionMirror
        -1
        1
    )

    // ... and multiply with original X position
    NoteX
)
```


Sample Code
---

Simple Engine: https://github.com/NonSpicyBurrito/sonolus-demo-engine \
With comments. It serves as a good starting point to learn scripting a rhythm game engine.

Bandori Engine: https://github.com/NonSpicyBurrito/sonolus-bandori-engine \
LLSIF Engine: https://github.com/NonSpicyBurrito/sonolus-llsif-engine \
22/7 Engine: https://github.com/NonSpicyBurrito/sonolus-nanaon-engine