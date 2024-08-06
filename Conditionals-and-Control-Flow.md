As can be expected, Primell has its own approach to conditionals and control flow. In particular, some of the operators here are the only _pseudo-ternary_ operators available, which for Primell means a binary operator where the right-hand list operand is split into head and tail components.

Of note, Primell's for-each loops are much more akin to functional mapping and are discussed [on the main page](https://github.com/DPenner1/Primell/wiki#for-each-blocks) instead. However, they do have special interactions with some of the conditionals described here.

# Conditional Operator (if-else)

The conditional operator `?` is very similar to if-else statements in other programming languages. It takes a left-hand list operand, interprets it as a boolean, and returns the right side head if true, tail if false.

    (2 2)?(7 11 13)
    = 7
    2/2 ? (7 11 13)
    = 11 13

Now might be a good time to remind of Primell's boolean. It does not have one. Well, not a traditional one anyways. Primell considers a list to be true if it is non-empty and contains only prime numbers. Listell will consider a list true if it contains at least one non-zero, non-NaN or non-empty entry. It's important to note here that it is possible to stall the program with an infinite list of prime numbers as Primell gorges itself on the beauty of primes (or Listell stalls trying to find a true entry).

It's also possible to negate the boolean with the negative conditional operator `?~`:

    (2 2)?~(7 11 13)
    11 13

Up to this point, the conditional has behaved just like a standard operator (besides being pseudo-ternary). The difference is that the conditional operator **does not evaluate** the head or tail not chosen. This is only visible when dealing with operators that have side-effects, like assignment (don't forget `$` allows avoiding nested parentheses).

    2 ?$ (, = 3)(, = 5)
    ,
    = 3

A standard operator would evaluate the entire right-hand side, resulting in `, = 5`, however the conditional operator defers evaluation, in this case completely skipping the tail.

## Excessive Detail

Well, not completely. For most circumstances, that approximation is true. However, a conditional doesn't actually defer evaluation of the right-hand operand, otherwise it wouldn't even know what the head and tail are! It actually defers the evaluation of the *contents* of the right-hand side. While general deferred execution is not yet implemented in Primell, it's likely to mimic Lisp here, and a conditional acts as follows:

    (boolean) ? ('head 'tail1 'tail2 ...)

This is most notable when dealing with nullary operators (variables and some I/O operators). It allows for defining a variable head/tail result:

    , =$ 3 5 7
    2?~,
    = 5 7

Another detail note is that with the concatenate-in-place `;` syntax, deferred execution is not always possible. In particular, if the "head" of a list has the `;` prefix, then Primell will always evaluate it. This is so that Primell can figure out what the head and tail actually are. In particular the initial `;` term could evaluate an empty list and so the head would actually be the next item (or so on in a sequence of `;`). If it is not an empty list though, the remainder of the tail will still have deferred evaluation.

For similar reasons, if the conditional operator is used as the operator in a right-handed for-each, then *any* `;` in the right-hand operand will cause full evaluation of the entire right-hand. If there are no `;` present in the right-handed for-each, that's madness, and will be implemented soon.

# Branching

*Note: Branching currently has a few implementation bugs. Most examples here do not output currently (as Primell detects the last operation was assignment and so does not output... which is technically correct, but the branch should override that). Also branching is not yet supported in command-line REPL mode, it must be run as a file*

Primell is a functional language and doesn't support control flow in the same way that procedural languages do. However, Primell does have a **branch** functionality which is half-way between a function call and a `goto` statement. It comes in three flavours: absolute `!|`, relative forward `!/` and relative backward `!\`. Branches execute a line of code as indicated by its numeric argument and returns the result in-place. For absolute branches, it executes the given line number, while the relative branches interpret the number as a relative offset from the current line number.

    , =+ 5
    2/2 !\
    = 10

If branching to a non-integer line number, it follows the same rules as [indexing](https://github.com/DPenner1/Primell/wiki/Indexing-and-Assignment#indexing) to determine which line to execute.

It's important to note though that branches are a standard unary numeric operator. This means that the default for-each can apply when given a list argument:

    , =+ 5
    , =+ 7
    (2/2 2)!\
    = 17 24

Branching can be effectively combined with the conditional operator to act as a conditional branch. The [Numbers to 100 example](https://github.com/DPenner1/Primell/blob/main/Examples/NumbersTo100.pll) demonstrates this with a conditional branch to the same line, establishing a recursive loop.

# Conditional Loop

*unimplemented intended feature*

# External code

*unimplemented intended feature*
