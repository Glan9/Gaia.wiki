Gaia is a stack-based language. As such, all operators are postfix.

The three data types in Gaia are number, string, and list.

Gaia's syntax is, for the most part, fairly straightforward. At its core, it's just literals and operators. Operators come in three types: 
 - _nilads_, which take 0 arguments
 - _monads_, which take 1 argument
 - _dyads_, which take 2 arguments

Literals are actually niladic operators, which allows them to be used just like any operator in certain contexts (more on this later).

A simplistic program might be the following:

    2 3+

You can probably guess what this does; it computes 2+3. More specifically, it pushes `2` to the stack, then pushes `3`, then `+` pops the top two values, adds them, and pushes the sum.

When a program ends, the top value of the stack is implicitly output, unless something was manually output during the course of the program (through operators that print values immediately). So the above program, `2 3+`, is a complete program that will print `5`.

## Literals

There are two kinds of literals that can be written: numbers and strings (lists can also be written in a program, but they're a bit more complicated than simply literals).

Numbers literals are written as a sequence of numbers, for example `123`, or optionally with a decimal point: `123.4`. Having a decimal point at the start of the literal adds an implicit `0` before (`.123` is `0.123`), and have the decimal point at the end of the literal adds an implicit `5` after (`12.` is `12.5`). Thus, simply `.` is a shortcut for `0.5`. Negative numbers are written with a preceding `-`: `-123`. `-` by itself means `-1`.

Numbers can also be written in subscript digits (`₀₁₂₃₄₅₆₇₈₉`) immediately following another number literal, removing the need for a separator. However, only non-negative integers can be written like this. (Note that subscript digits have a different meaning in any other context)

String literals can be written in a few ways. Typically, string are written between `“` and `”`; however, either quote can be omitted if it would be at the beginning or end of a line. There are two extra tricks you can do with strings:

 - By repeating the opening quote, you can make a list of strings. `“Hello“World”` is equivalent to `[“Hello” “World”]`. A string written like this cannot have its initial opening quote omitted at the start of the line, otherwise the parsing just starts at the next quote.
 - By using a different style of quote at the end, the string will be parse differently, as per the below table.

| Terminator | Effect |
|:---:|---|
`”` or omitted | Normal text; literally just the enclosed characters
`‘` | Base-250 number. Each "digit" is the code page index of that character.
`’` | List of code page indices. Creates a list containing the indices of each character in the code page.
`„` | Given Gaia code inside that decomposes into operators all of the same arity, execute all of those operators in order on the same arguments, acquired before executing any.

Note that `‟` is currently unimplemented, and some types aren't totally usable since the code page is unfinished.

In addition, `'` followed by any character is a string containing only that character.

Lists are written inside square brackets: `[]`. However, lists are not literals, and the square brackets are actually nilads that, respectively, mark the opening position of a list, and enclose everything above the last marked point (or bottom of stack) into one list.

`[1 5]` and `[1 2 3+]` are equivalent.

## Operators

Operators are mostly single-character commands, for example `+`, `⁻`, `×`, `÷`. Some operators are two-characters, preceded by `∂` (date-time nilads), `₵` (constants), or `€` (extended).

Operators take their arguments by popping them from the stack, and return as result by pushing it to the stack. More specifically:

 - Nilads pop nothing, and push their result.
 - Monads pop one value, and push the result.
 - Dyads pop **y**, then pop **x**, then push the result assuming **x** is the first argument and **y** is the second.

Note that a result may be more than one value.

If the stack doesn't have enough values to supply to an operator, then the user is asked for input. (If a dyad can only see one value on the stack, that value is **x** and the input is **y**)

## Blocks

Blocks are used to combine multiple operators into one. They are enclosed in brackets, with an arity determined by the type of bracket:

 - Niladic blocks are enclosed in `{` `}`
 - Monadic blocks are enclosed in `⟨` `⟩`
 - Dyadic blocks are enclosed in `⟪` `⟫`

When run, monadic and dyadic blocks take their (one or two) arguments and place them in a new stack, then execute all operators on them, then append the final stack to the default stack. Niladic blocks don't take any arguments, and run directly on the default stack.

## Metas

Metas are special modifiers that modify the behaviour of one or two operators. They are written directly after an operator (note that blocks and literals are both operators). A meta combined with an operator is itself an operator, so you can apply multiple metas together.

When you create a new operator using a meta, the arity can either be dictated by the meta, or it can be inherited from the combined operator.

For example, the `¿` meta means "pop a value, if it's true, then execute the associated operator." This forces the new operator to be a monad, since the conditional requires 1 argument. However, `ₔ`, which swaps the order of the arguments for the operator, inherits the arity of the operator since it just affects how it's executed.

## Functions

In Gaia, every line is a separate function. The "main" function is the bottom-most line, which is run at the start of the program. Functions have no defined parameters; instead the arguments they receive are determined by how they are called. Functions are almost the same as blocks, the key difference being that the same function can be referenced from different points in the program.

Functions are called using arrow operators, which point at the function to call. The operators are laid out as follows:

|   | Function above | Function below | Same function |
|---|:---:|:---:|:---:|
| As a nilad | ⇑ | ⇓ | ⇐ |
| As a monad | ↑ | ↓ | ← |
| As a dyad  | ⇈ | ⇊ | ⇇ |
