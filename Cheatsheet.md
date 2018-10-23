# Architecture reference

## Structure of the machine

![Diagram of the machine](https://github.com/turingwars/turingwars/blob/master/resources/guide/machine_diagram.png?raw=true)

## Structure of a memory cell

A memory cell is made of an `opcode`, and two fields: `a` and `b`. All instructions have a value set for both fields. By default, empty cells are filled with the opcode `nop`, and immediate values of `0` for `a` and `b`.

Each field contains a numeric value, the _field value_ and may contain a _reference flag_.  
If it is set, the reference flag is either `a` or `b` and the field is said to be a _reference field_.  
If it is not set, the field is set to be an _immediate field_.

The _reference flag_ is what enables you to write most advanced logic. It works as follows:

- If the field is _immediate_, then it evaluates to its numerical value.  
For instance, `jmp 4` jumps by `4` cells exactly.
- If the field is a _reference field_, then it evaluates to the numerical value of *another field from another instruction*.  
For instance, `jmp a(4)` looks for the 4<sup>th</sup> instruction following the current one, takes its `a` field, and jumps by a number of cells equal to the value in that field.

Note that if a _reference field_ points to another _reference field_, then it is the value of that field which is used, not the value pointed by that field. In other words, references are not chained.


# Assembly reference

```asm

; This is a comment

; Place each instruction on its own line like this:
jmp 4

; Instructions follow each other in the order they appear in your code. Blank lines don't matter.
; This is the second instruction in our program
add 1 3

; If you want to add some blank space between instructions, use 'nop'
nop
nop ; Note that you can place comments on the same line as an instruction like this.


; To reference a field from another instruction, use reference fields.
; Here, the 'jump' uses a value from the previous instruction to determine the amount of cells to jump over
add 1 4
jump a(-1) ; a(-1) means "field a from the previous instruction"

jump b(-1) ; You can also target field b of course


; Quizz, what is the result of this instruction?
add 1 a(1)
jmp 3

; ...
; The answer is four because the `add` adds 1 to the value in the a-field of the instruction that follows it (3 here).

; The nop instruction takes no parameter, but you can still use its fields to store some numbers.
nop ; This is equivalent to "nop 0 0"


add b(-1) 2
add b(-2) a(-1) ; What is the result of this instruction, and where is it stored?


; ...
; The answer is that the result is stored in the b-field of the nop instruction above, and it has a value of one.

; This instruction doubles the value in its b field each time it is called.
add b(0) 1

; This program enumerates the powers of two.
add b(0) 1
jmp -1
```


# List of opcodes

## `mov dest source`

Copies the cell from `source` to `dest`.

## `add A B`

Adds the value of `A` to the value of `B`, and stores the result in `A`.
TODO: What happens if A is not a reference field? Where is the result stored?

## `sub A B`

Subtracts the value of `B` from `A` and stores the result into `A`.

## `subb A B`

Subtracts the value of `A` from `B` and stores the result into `A`.

## `mul A B`

Multiplies `A` and `B`, and stores the result into `A`.

## `div A B`

Divides `A` by `B` and stores the result in `A`.

## `divb A B`

Divides `B` by `A` and stores the result into `A`.

## `mod A B`

Computes `A` modulo `B` (rest of the euclidian division) and stores the result in A.

## `modb A B`

Computes `B` modulo `A` (rest of the euclidian division) and stores the result in A.

## `jmp offset`

Jumps by a number of cells defined by `offset`. If offset is negative, jumps back a number of cells.  
A jump by 1 (`jmp 1`) is effectively a `nop`.  
A jump by 0 keeps the execution pointer at the same location (causing an infinite loop), which may look as if the program was not executing.

## `jz offset condition`

Jumps by a number of cells defined by `offset` if `condition` evaluates to 0.

## `jnz offset condition`

Jumps by a number of cells defined by `offset` if `condition` evaluates to a value different than 0.

## `nop`

"No operation". Has no effect. The execution pointer simply moves to the next instruction.

## `se A B`

Skips the next instruction if the instructions at the positions defined by the evaluation of `A` and `B` are equal.
TODO: Does this compare just the opcode or also the field values? Can we use this to tell a b-ref from an a-ref or immediate?

## `sne A B`

Skips the next instruction if the instructions at the positions defined by the evaluations of `A` and `B` are different.

## `mine id`

Scores points for player `id`. This instruction should generally be used with the constant `%id` to make sure your program mines for you and not the opponent!

example: `mine %id`


