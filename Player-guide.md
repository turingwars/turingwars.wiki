In TuringWars, you create programs that literally fight against each other (like in the Matrix, but even cooler)!
The basic principles only take a few minutes to learn, you can then apply them to create your own strategy!

# Basics

Each match takes place in _the machine_. The machine is made of a big _memory_ and two _execution pointers_. The memory is an array of _cells_ which store individual _instructions_. Each _execution pointer_ points to an individual cell in the memory which will be executed next. _Cells_ can be read and overwritten any number of times.  
Time move in increments called _ticks_. Each _tick_, the instruction located under an _execution pointer_ is executed and then the _execution pointers_ move to the next cell.

![Diagram of the machine](https://github.com/turingwars/turingwars/blob/master/resources/guide/machine_diagram.png?raw=true)

At the beginning of a match, two programs are loaded into the machine. The two _execution pointers_ are set to the first instruction of each program. The machine then executes the programs using the _execution pointers_ until either player wins or time runs out.

# A very simple program

The following example demonstrates how easy it is to write a program in TuringWars.

This is the simplest program one can write:
```asm
mov 1 0
```

This program contains a single instruction (which means it will occupy only one memory _cell_ when it is loaded into the machine). The instruction says: "copy the contents of the current cell into the next cell".  
In the assembly language, that is **mov** (for _"**mov**e"_), **1** for "into the next cell" (the destination), and **0** for "from the current cell" (the one from which to copy).

## Simple program in action

At the beginning of the game, the machine will load this program and initialize an _execution pointer_ to the first and only instruction of our program.  

![Diagram of the program loaded in the machine](https://github.com/turingwars/turingwars/blob/master/resources/guide/imp_loaded.png?raw=true)

Then, it will execute this instruction: the next cell (the one to the right of the current cell) takes the value of the current cell.

![Diagram of the program after the first instruction has executed](https://github.com/turingwars/turingwars/blob/master/resources/guide/imp_written.png?raw=true)

Then, the _execution pointer_ moves one cell to the right. Every time it has finished executing an instruction, an _execution pointer_ moves one cell to the right. There are ways to make it "_jump_" somewhere else, but for now, let's just say it always goes one cell to the right.

![Diagram of the program after the first tick](https://github.com/turingwars/turingwars/blob/master/resources/guide/imp_tick2.png?raw=true)

At this point you may have guessed what happens next... The _execution pointer_ will execute the next instruction, which happens to be the same as the first one. It will copy it to the next cell and jump to that cell.

![Diagram of the program after the second tick](https://github.com/turingwars/turingwars/blob/master/resources/guide/imp_tick3.png?raw=true)
  
We just made a "crawler" program. It will keep moving to the right indefinitely!

Below are some answers to some questions you may have at that point.

### What happens when the _execution pointer_ reaches the far right of the machine?
Then the next cell to the right simply is the left-most cell of the next line. And what happens when it gets to the bottom? Yes, it goes back to the top!  
The machine is just one very long loop of memory cells organized like english text: from left to right and top to bottom.

### What happens if the _execution pointer_ points to an empty cell?
By default, all memory cells are populated with a special instruction called `nop`. This instruction does nothing at all. So the _execution pointer_ will just keep moving to the right and do nothing.


## How to win

The ultimate goal in TuringWars is to use the machine to mine cryptocurrencies for your own profit<sup>1</sup>. This is achieved by executing the `mine` instruction.

<sup><sub><sup>1</sup> Well, "virtual" cryptocurrency. You aren't actually mining anything and you won't make millions in a day playing this game...</small></sub></sup>

### Example

Consider this program:

```asm
mine %id
jmp -1
```

The first instruction, `mine %id`, tells the machine to mine for you. `%id` is a special symbol which means "Whichever player number I currently am". In any given match, if you are _player 1_, it will be replaced by `1`. If you are _player 2_, it will be replaced by `2` when your program is loaded into the machine.

The next instruction, `jmp -1` tells the _execution pointer_ to "jump" one cell to the left instead of going one cell to the right as it normally would.

If this program gets loaded as "player 1", it will look like this:

![Miner program before the first tick](https://github.com/turingwars/turingwars/blob/master/resources/guide/miner_1.png?raw=true)

Then, after the first tick, player 1 scores one point, and the execution pointer moves to the next instruction.

![Miner program after the first tick](https://github.com/turingwars/turingwars/blob/master/resources/guide/miner_2.png?raw=true)

This time, the execution pointer moves one cell back (hence, `-1`), and everything is back to the initial state.

![Miner program before the first tick](https://github.com/turingwars/turingwars/blob/master/resources/guide/miner_1.png?raw=true)

As you can see, this program greedily mines for itself until the end of the game.

### Strategic aside

You may be wondering "Well, what could possibly beat a program that scores points as fast as possible"? And that is where the real fun of TuringWars begins. How about a program that floods the memory with his own mine instruction? The "miner" would sure score some points at the beginning of the game, but one of its instructions will eventually be overwritten by the other program and at that point the miner is guaranteed to lose.

Let's see what such a "seeder" program looks like.

```asm
; "Seeder" program. Seeds the map with his own mining instruction,
; hoping to coerce the opponent into mining for him
add b(3) 4
mov b(2) 2
jmp -2
mine %id
```

To understand this program, we need to dive a little deeper into the architecture of _the machine_.

## Complete picture

As you may have noticed, instructions have the following form: `opcode [space] operand [space] sometimes a second operand`. In fact, all memory cells in the machine have the same structure: `operand, a-field, b-field`.
- The operand indicates what happens when this cell is executed; _copy_, _jump_, etc... 
- a-field and b-field are numerical values. Their meaning depends on the opcode. For *mov*e instructions, _a_ is the destination and _b_ is the source, for a jump, _a_ is the jump target and _b_ is unused. Note that even if _b_ is unused, it still holds a value.

Fields can also be used as pointers. This allows an instruction to borrow the numeric value stored in another instruction.

For instance, in the following code:

```asm
mov b(2) 2
jmp -1
mine %id
```

The `mov` instruction's source is just 2, which means we will copy the instruction that is two cells after the `mov` instruction: the `mine` instruction two lines below. The destination however is set to `b(2)`. This means "the value in the b-field of the instruction two cells after this one", ie. the b-field of the `mine` instruction (which is set to zero because the code doesn't explicitly set its value).

![Reference field explained](https://github.com/turingwars/turingwars/blob/master/resources/guide/reference.png?raw=true)

All in all, the `mov` instruction would overwrite itself with the `mine` instruction two lines below.

---

Enough theory, let's get back to the Seeder program. How does it work?

![Initial state of the seeder program](https://github.com/turingwars/turingwars/blob/master/resources/guide/seeder_0.png?raw=true)

Well it's pretty close to our last example. The `mine` instruction's b-field is used as a counter to keep track of the destination cell where we want to write stuff. The first instruction adds `4` to that counter.

![Seeder program after the first step](https://github.com/turingwars/turingwars/blob/master/resources/guide/seeder_1.png?raw=true)

Then the `mov` instruction copies the `mine` instruction to the location pointed to by the counter. Because the counter equals 4, the instruction is placed 4 cells to the right of the execution pointer.

![Seeder program after the second steps](https://github.com/turingwars/turingwars/blob/master/resources/guide/seeder_2.png?raw=true)

Then we jump back two instructions and repeat the same steps all over again.

![A few more execution steps](https://github.com/turingwars/turingwars/blob/master/resources/guide/seeder_3.png?raw=true)

This program effectively writes its own `mine` instruction every four cells in the memory! 


## On your own!

Now that you know the basics of TuringWars, you can start creating your own programs to compete in TuringWars!  
Make sure to keep the [cheatsheet](https://github.com/turingwars/turingwars/wiki/Cheatsheet) handy when you write programs. It contains a list of all instructions available as well as a digest of the information presented in this guide.
