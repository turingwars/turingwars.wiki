In TuringWars, you create programs that literally fight against each other (like in the Matrix, but even cooler)!
The basic principles only take a few minutes to learn, you can then apply them to create the strategy of your choice!

# Basics

Each match takes place in _the machine_. The machine is just a big memory and two _execution pointers_. Each square represents a memory _cell_. Each _cell_ contains an instruction; it can be read and overwritten any number of times.  
Time move in increments called _ticks_. Each _tick_, the instruction located under an _execution pointer_ is executed.

![Diagram of the machine](https://github.com/turingwars/turingwars/blob/master/resources/guide/machine_diagram.png?raw=true)

At the beginning of a match, two programs are loaded into the machine. The two instruction pointers are set to the first instruction of each program. The machine then executes the instructions under both instruction pointers until either player wins or time runs out.

# A very simple program

The following example demonstrates how easy it is to write a program in TuringWars.

This is the simplest program one can write:
```asm
mov 1 0
```

What the hell is this? This program contains a single instruction (which means it will occupy only one memory _cell_ when it is loaded into the machine). The instruction says: "copy the contents of the current cell into the next cell".  
In the assembly language, that is **mov** (for _"**mov**e"_), **1** for "the next instruction" (the destination), and **0** for "the current instruction" (the one from which to copy).

## Simple program in action

At the beginning of the game, the machine will load our program and initialize an _instruction pointer_ to the first and only instruction of our program.  

![Diagram of the program loaded in the machine](https://github.com/turingwars/turingwars/blob/master/resources/guide/imp_loaded.png?raw=true)

Then, it will execute this instruction. So the next cell (the one to the right of the current cell) will take the value of the current cell.

![Diagram of the program after the first instruction has executed](https://github.com/turingwars/turingwars/blob/master/resources/guide/imp_written.png?raw=true)

Then, the _execution pointer_ moves one cell to the right. Every time it has finished executing an instruction, an _execution unit_ moves one cell to the right. There are ways to make it "_jump_" somewhere else, but for now, let's just say it always goes one cell to the right.


![Diagram of the program after the first tick](https://github.com/turingwars/turingwars/blob/master/resources/guide/imp_tick2.png?raw=true)

At this point you may have guessed what happens next... The _execution pointer_ will execute the next instruction, which happens to be the same as the first one. It will copy it to the next cell and jump to that cell.  
We just made a "crawler" program. It will keep moving to the right indefinitely!

Below are some answers to some questions you may have at that point.

### What happens when the _execution pointer_ reaches the far right of the machine?
Then the next cell to the right simply is the left-most cell of the next line. And what happens when it gets to the bottom? Yes, it goes back to the top!  
The machine is just one very long loop of memory cells organized like english text: from left to right and top to bottom.

### What happens if the _execution pointer_ points to an empty cell?
By default, all memory cells are populated with a special instruction called `nop`. This instruction does nothing at all. So the _execution pointer_ will just keep moving to the right and do nothing.


## How to win

TODO: explain the concept of mining. Hint at simple strategies to win. Show a miner program (introduces the "jump" instruction).

## More examples

TODO: Explain common programs.

## On your own!

TODO: link to the [TODO cheatsheet (instruction reference and "the machine" diagram].
