# Primell

Primell is a Lisp-inspired, APL-misinformed toy programming language whose main gimmick is restricted source: only symbols and prime numbers are allowed (which means this is a programming language that won't let you write 0 or 1).

A "serious" version called Listell is configurable, without the source restriction.

# Data Types

There only exists two fundamental data types: Numbers and Lists, with all operators universally working on both. 

Numbers in Primell are arbitrarily-sized rationals, with IEEE-754-like support for infinity, signed zero and NaN.

Lists in Primell are not really lists but they are more like dynamic arrays. Here are its properties:

- 0-indexed
- Can be infinite
- Can be arbitrarily nested
- Is virtually extended with empty entries when indexing off the end (and permanently if specifically assigned to)
- A 1-element list is automatically unboxed. After all, it's not really a list if there's only one item in it!

A corollary of that last point is that a number can be treated as a one-element list in every context. It also means that there's an argument to be made that Primell really has one data type, exhibiting some sort of number-list duality like the wave-particle duality in physics... wait, this is meant to be a toy programming language, not deep philosophy, so on with it!

# Order of Operations

Primell has a strong default of treating all operators equally, with a left-to-right execution order. However, some compromises were made for syntactical elegance. From high to low, the order-of-execution is:

  1. Parentheses & for-each brackets
  2. Operator modifiers
  3. Standard operators
  4. Assignment (right-to-left, advanced users only)
  5. Concatenation

Parentheses work as in normal mathematics, increasing the operation order priority of its contents:

    5 * (7 + 3)
    = 50

There is additionally a `$` symbol for altering the order-of-execution, forcing the right-hand side to be fully evaluated first, in a manner similar to Haskell's `$`: 

    5 *$ 7 + 3

The above example is not, however, recommended. The main use case of `$` is to avoid too many nested parentheses, and one set is not a lot <sup>[citation needed]</sup>.

# Concatenation

Concatenation is the default "operator" and has lowest priority. It is simply writing two objects (number or list) next to each other, creating a list:

    (2 3)(5 7)

It is important to note that `2 3 5 7` and `(2 3)(5 7)` are respectively a 4-item list, and a 2-item list each containing a 2-item list. In terms of lower operator precedence, `2 3 * 5` produces `2 15`. Note that the top-level list never has its parentheses displayed: this would violate the number-list duality, as in the case of `(3)`.

A special "append-all" syntax is available, which incorporates a list directly within the containing list:

    2 3 ;(5 7) 11
    = 2 3 5 7 11

It is most useful with variables (noting `,` is the standard example variable in Primell):

    , = (5 7)
    (2 3 ;, 11)
    = 2 3 5 7 11

Similar standard operators are also available for prepend, append and concatenate: `<::`, `::>`, `<::>`

# Standard Operators

_This section describes how the standard operators work in general, see the [List of Operators](https://github.com/DPenner1/Primell/wiki/List-of-Operators) page for each individual operator's function._ 

Numbers and lists wouldn't mean much at all without being able to perform operations on them. Operators are classed by how many arguments they take, along with whether they are a primarily numeric or list operator. List operators easily act on numbers as a one-item list, however, in some cases a numeric operator working on lists can be trickier.

## Binary Operators

Binary operators take two arguments, with the operator written in between them, like `2 + 5`. They can be chained easily:

    2 + 5 * 3
    = 21

Especially with binary operators, don't forget that Primell executes left-to-right, so it evaluates as `2+5*3` = `7*3` = `21`.

With two lists, Primell applies a binary numeric operator across like indexes:

    (2 3 5) + (2 3 5 7)
    = 4 6 10 7

With a list and a number, Primell applies a foreach-style approach

    2 + (2 3 5 7)
    = 4 5 7 9

For an example of Primell's power, take the indexing operator `@`, a list-numeric binary operator. In most programming languages, it is effectively a binary operator, taking a list and a numeric argument and returning a number. Primell requires all operators to operate on lists so extends this functionality. It is best to start with an example:

    (11 13 17 19 23)@(3 2)
    = 19 17

As can be seen, the index operator simultaneously requests two indexes as specified by the right-hand side. In Listell, this can be combined with the range operator `..` to achieve list slicing, as is available in some languages like Python or F#:

    (5 10 11 14 17 19 20)@(2..6)
    = 11 14 17 19

Note that this really is still applying a foreach-style approach to the numeric argument against the list argument. It can especially get out of hand with nested lists though:

    (11 13 (17 19) 23)@((3 2)(2 3))
    = (23 (17 19)) ((17 19) 23)

## Unary Operators

Unary operators take one argument, with the operator written after them, like `2++`. They can also be chained easily, though this can be abused:

    (2 5 11)++ ~ _>
    = -7 -3

In order, these were the next prime, negation and tail operators (tail returns indexes 1+). As can be seen, numeric unary operators are automatically applied to each element when given a list operand. Unary list operators are visually easy to spot, as they are usually prefixed with an underscore `_` (the exception being I/O operators and code-execution operators). 

## Nullary Operators

Nullary operators take no arguments, they simply exist and it is best not to question it. There are two kinds of nullary operators in Primell. One is what other, less pure, programming languages would call a variable. The other solicits user input.

# Operator Modifiers

Standard operators can be modified systematically with modifiers. 

The **truncate** modifier `` ` `` can be applied to numeric binary operators. When the operator works across lists, this modifier simply truncates the result to the shorter list. Modifying the example from the Binary Operators section:

    (2 3 5) +` (2 3 5 7)
    = 4 6 10

The **fold** modifier `;` can be applied to binary operators and converts the operator into a list unary operator. The operator is applied consecutively for each item in the list:

    (2 3 5 7)+;
    = 17

The **unfold**, modifier `:` can be applied to any operator to generate an infinite list.  With binary operators, it repeatedly applies the right-hand operand to the result:

    3 +: 5
    = 3 8 13 18 ...

With unary operators, it simply repeatedly applies the operator (noting that `++` is the next prime operator):

    2++:
    = 2 3 5 7 ...

With nullary operators, it is a way of simply repeating the operator. There is no example here, because the author cannot fathom a useful reason to do this.

Note that while Primell generally acts as though it were immediately evaluated, this is naturally not the case with the unfold modifier. While operands are indeed immediately are evaluated, but only once, with the remainder of the list generated as needed.

(_Recursive modifier not yet implemented in F# port_) The recursive modifier `^` applies to list unary operators. This applies the operator recursively down all sub-lists. For example a regular list reverse:

    ((2 3 5)(7 11 13)) _~
    = (7 11 13) (2 3 5)

But with recursive reverse:

    ((2 3 5)(7 11 13)) _~^
    = (13 11 7) (5 3 2)

# For-each blocks

Primell can automatically apply operators to all items in a loop in a for-each block specified by `[]` (also referred to as a mapping in functional languages). For example, with the list reverse `_~` operator:

    [(2 3 5)(7 11 13)]_~
    = (5 3 2) (13 11 7)

_Note: Unary numeric operators already default to for-each semantics on lists and so should not produce different results._

The for-each applies only to the immediate contents, successive operators get applied normally:

    [(2 3 5)(7 11 13)]_~_>
    = (13 11 7)

In order to have for-each apply across operators, Primell provides an extended syntax, where the mapping chain is demarcated with a `|`:

    [(2 3 5)(7 11 13) | _~_>]
    = (3 2) (11 7)

Binary operators can also be used in a for-each chain, with the right operand provided in-place:
    
    [(2 3 5)(7 11 13) | _~_> +(3 5)]
    = (6 7) (14 12)

Note that with binary operators, the right-hand operand can also be for-eached, with the operator placed inside the `[]` to distinguish it from the normal left-handed for-each. Using the prepend operator `<::` as an example:

    2[<::(5 7)(11 13)]
    = (2 5 7) (2 7 11)

Yes, right-handed for-each can be combined with the left-handed for-each, but it would be irresponsible to demonstrate such great power.

# Assignment

Assignment is an advanced concept within Primell. While the rest of the language is simple, assignment is a complex operator and in many cases, completely unlike anything else in Primell:

  - Primell is a functional language, so it is recommended that programmers familiarize themselves with the standard operators first before diving into non-functional assignment.
  - Unlike the rest of Primell, assignment operates right-to-left. This is to allow for similar assignment mechanics from other languages to work (eg. `x = y = 3`, or similar, in most programming languages will result in `y` being assigned `3`, then `x` being assigned that same value).
  - Due to being right-to-left, it could not have the same precedence as the standard operators as that would cause ambiguities. It is therefore a step lower.
  - In addition to mutability, while the results of an assignment operation are intuitive on the surface, they are mechanically different from the standard operators.
  - Not only can assignment be modified similar to the standard operators, but the standard operators can themselves serve as modifiers to assignment (along with their own modifiers).

That latter point will be demonstrated here, but a full breakdown of assignment is on the [Indexing and Assignment](https://github.com/DPenner1/Primell/wiki/Indexing-and-Assignment#assignment) page. For example, the following two lines are equivalent: 

    , = , + 2
    , =+ 2

This is similar syntax as other languages, though do note that unlike the C-family of languages, Primell sensibly places the `=` sign before the other operator. Because in the equivalent line `, = , + 2`, `=` comes first. Then `+`. Primell extends this functionality to the unary operators, with the following lines being equivalent:

    , = ,_~
    , =_~

Additionally, as you have run these examples, you may have noted Primell generally outputs the result of each line, but did not for these examples. This is because output is suppressed by default when the last operation performed is an assignment, under the assumption that assignment is usually set-up for later calculation and not in itself useful to output.

# Configuration

The interpreter allows setting some configuration options on source code interpretation:

- The primes-only source restriction can be disabled, but that would be sad.
- Numbers can be inputted in any base up to 64
- Various boolean definitions can be set

Run the interpreter command `?set` to see the full list of settings.

# Style Guide

In Primell, spaces are generally only necessary between integers and identifiers. However, this is mainly an artifact of the language design: The space key on the main designer's keyboard was damaged in a tragic coffee spill. 

For readability, spaces are thus generally recommended between all operators and numbers with the following exceptions:

 1. When calculating constant values. For example,`2*2*5*5` to get the number 100, or `2..11` to get a list of primes between 2 and 11.
 2. Between the index operator `@` and its operands (though there should still be one following complex `@$`).
 3. The first unary operator on an object.
 4. Consecutive unary list operators are written without spaces in between.

