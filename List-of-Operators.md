# Nullary Operators

 - `:,`: Solicits user to input a csv (not implemented)
 - `:"`: Solicits user to input a string (notoriously difficult with prime source restriction - also the symbol will probably change to something more intuitive like `:"`)  (not implemented)

Variables implicitly execute as nullary operators, producing a value from the void. Practically any string that does not conflict with existing syntax will be taken to be a variable. With the restricted source configuration, these must be symbols only. In Primell, strings of `,` are the standard, with `,,,` and `,,,,,` pre-initialized to infinite lists of empties and zeroes respectively.

# Unary Operators

## Numeric Unary Operators

 - `Γ`: Gamma function (not yet implemented)
 - `++`: Next, produces the next prime
 - `--`: Previous, produces the previous prime. `2--` produces NaN.
 - `+-`: Round to nearest prime
 - `~`: Negate
 - `` `~ ``: Bit-wise Not (not yet implemented)

## List Unary Operators

 - `_<`: Head, returns the first item of the list (index zero).
 - `_>`: Tail, returns the list with the first item truncated (indexes 1+)
 - `_*`: Distinct, returns the list with duplicate items removed (first instances retained) (not yet implemented)
 - `_~`: Reverses the list
 - `__`: Flatten, returns the list, with each sub-list being "deconstructed" and added to the list in-place, eg. `((2 3) 5)__` = `(2 3 5)`
 - `_@`: Sort (not yet implemented)
 - `_:`: Solicits user input Primell code, passing in an operand (not implemented)

# Binary Operators

## Numeric Binary Operators

 - `+`: Add
 - `-`: Subtract
 - `*`: Multiply
 - `/`: Divide
 - `%`: Modulo (not yet implemented)
 - `**`: Exponentiation (not yet implemented)
 - `//`: Logarithm (not yet implemented)
 - `<`: Less than, returns the smaller number (since boolean is not a base datatype in Primell)
 - `>`: Greater than, returns the larger number (since boolean is not a base datatype in Primell)
 - `..`: Range, generate all primes between left-hand and right-hand numeric operands (inclusive and exclusive bounds, respectively)
 - `…`: Inclusive range, generate all primes between left-hand and right-hand numeric operands (inclusive bounds) (not yet implemented)
 - `` `& ``: Bit-wise And (not yet implemented)
 - `` `| ``: Bit-wise Or (not yet implemented)
 - `` `^ ``: Bit-wise Xor (not yet implemented)

## List Binary Operators

 - `?`: Conditional, if the left-item is truth, return of the head of the right item, else return tail of the right item
 - `?~`: Negative Conditional, if the left-item is false, return head of the right item, else return tail of the right item
 - `?/`, `?~/`, `?\`, `?~\`: Conditional branching, see "Branches of Truth" article for details (TODO)
 - `\`: List difference (like set difference, but duplicates matter) (not yet implemented)
 - `&`: List intersection (like set intersection, but duplicates matter) (not yet implemented)
 - `@#`: Index of, returns the numeric index of the right hand object in the left-hand list (empty list if not found) (not yet implemented)

_The Conditional operators will likely be specialized in the future, intuitively you would want them to not even execute the branch they don't return, but Primell's immediate evaluation currently does._

## List-Numeric Binary Operators

 - `@`: Index: Whether you are a programmer who does not know indexing, or a non-programmer looking at Primell, I am impressed.

## Numeric-List Binary Operators

 - `::`: Cons: Prepend number to list

# Assignment

 _Section TODO_

# Notes

 - Some of these operators would frequently produce irrational numbers, eventually there will be an interpreter setting for precision.
 - Bit-wise operators (not yet implemented) are interesting on rationals augmented with infinities. Conceptually in Primell, infinity means an arbitrary amount of 0s and 1s for the binary operators. This results in most bit-wise operations on infinity simply returning the infinity (with possible sign flip) but a bit-wise AND between an infinity and a finite value will generally produce NaN (except for zero, which produces zero). This is because the finite value is effectively zero-extended to the left (two's complement has negative values as one-extended, I have yet to decide if I'll simulate two's complement, or go for a sign-bit). Rationals might seem tricky in binary, but if the fractional value repeats, it does so cyclically so its actually possible to have a well-defined result.