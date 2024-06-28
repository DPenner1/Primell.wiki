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

(work in progress)

## List Binary Operators

 - `?`: Conditional, if the left-item is truth, execute head of the right item, else execute tail of the right item
 - `?~`: Negative Conditional, if the left-item is false, execute head of the right item, else execute tail of the right item

(work in progress)

# Notes

 - Primell numbers are abstract and not considered to be necessarily binary representations. Unary operators on binary numbers do not consider any leading zeroes on integers, and binary operators on binary numbers fill in only the minimum required leading zeroes to match binary lengths of the operands. Its unclear how rationals would undergo binary operations, it probably crashes.
 - I think conditional operators currently actually execute both branches, discarding the incorrect branch's results, but meaning variable assignments get mucked up.