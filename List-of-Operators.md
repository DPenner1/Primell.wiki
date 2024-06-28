_Note: I haven't reviewed the code in a while, I cannot remember which ones are implemented and which ones are buggy. I have ensured that all examples provided should fully work though, unless otherwise noted._

# Nullary Operators

 - `,`: Variable, system-initialized to an empty list
 - `;`: Variable, system-initialized to an infinite list containing all empty lists
 - `#`: Variable, system-initialized to an infinite list containing all zeroes
 - `:_`: Solicits user to input a list (not yet implemented)
 - `:~`: Solicits user to input a string (notoriously difficult with prime source restriction - also the symbol will probably change to something more intuitive like `:"`)

# Unary Operators

## Numeric Unary Operators

 - `Γ`: Factorial
 - `++`: Next, produces the next prime.
 - `--`: Previous, produces the previous prime. `2--` produces NaN.
 - `+-`: Round to nearest prime
 - `~`: Negate
 - `` `~ ``: Binary Not

## List Unary Operators

 - `_<`: Head, returns the first item of the list (index zero).
 - `_>`: Tail, returns the list with the first item truncated (indexes 1+)
 - `_*`: Distinct, returns the list with duplicate items removed (first instances retained)
 - `_~`: Reverses the list
 - `__`: Flatten, returns the list, with each sub-list being "deconstructed" and added to the list in-place, eg. `((2 3) 5)__` = `(2 3 5)`
 - `_@`: Sort

# Binary Operators

## Numeric Binary Operators

 - `+`: Add
 - `-`: Subtract
 - `*`: Multiply
 - `/`: Divide
 - `%`: Modulo
 - `**`: Exponentiation
 - `//`: Logarithm (not yet implemented)
 - `<`: Less than, returns the smaller number (since boolean is not a base datatype in Primell)
 - `>`: Larger than, returns the larger number (since boolean is not a base datatype in Primell)
 - `..`: Range, generate all primes between left-hand and right-hand numeric operands (inclusive and exclusive bounds, respectively)
 - `…`: Inclusive range, generate all primes between left-hand and right-hand numeric operands (inclusive bounds)
 - `` `& ``: Binary And
 - `` `| ``: Binary Or
 - `` `^ ``: Binary Xor

## List Binary Operators

 - `?`: Conditional, if the left-item is truth, return of the head of the right item, else return tail of the right item
 - `?~`: Negative Conditional, if the left-item is false, return head of the right item, else return tail of the right item
 - `?/`, `?~/`, `?\`, `?~\`: Conditional branching, see "Branches of Truth" article for details (TODO)
 - `\`: List difference (like set difference, but duplicates matter)
 - `&`: List intersection (like set intersection, but duplicates matter)
 - `@#`: Index of, returns the numeric index of the right hand object in the left-hand list (empty list if not found)

## List-Numeric Binary Operators

 - `<<`: Left shift, Shift the list left by the amount specified by the numeric operand
 - `>>`: Right shift, Shift the list right by the amount specified by the numeric operand 
 - `<<<`: Left rotate, Rotate the list left by the amount specified by the numeric operand
 - `>>>`: Right rotate, Rotate the list right by the amount specified by the numeric operand 
 - `@`: Index
 - `@>`: Index from end (not yet implemented)

# Notes

 - Primell numbers are abstract and not considered to be necessarily binary representations. Unary operators on binary numbers do not consider any leading zeroes on integers, and binary operators on binary numbers fill in only the minimum required leading zeroes to match binary lengths of the operands. Its unclear how rationals would undergo binary operations, it probably crashes.
 - I think conditional operators currently actually execute both branches, discarding the incorrect branch's results, but meaning variable assignments get mucked up.