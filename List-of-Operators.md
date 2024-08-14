_Note: This page shows the intended future of Primell/Listell. Symbolic operators will actually be aliases to conventionally named operators, though these of course cannot be used directly in Primell._

# Nullary Operators

|  Operator  |  Alias  |  Function  
| ---------- | ------- | ---------- 
| `readl`    | `<_`    | _(not yet implemented)_ Solicits user to input a csv list.
| `reads`    | `<"`    | _(not yet implemented)_ Solicits user to input a string.

Variables implicitly execute as nullary operators, producing a value from the void. With the restricted source configuration, these must be strings of symbols only. In Primell, strings of `,` are the standard, with `,,,` and `,,,,,` pre-initialized to infinite lists of empties and zeroes respectively. (Note: the precise characters allowed/not allowed in identifiers is currently under revision.)

# Unary Operators

## Numeric Unary Operators

|  Operator  |  Alias  |  Function  
| ---------- | ------- | ---------- 
| `#next`    | `++`    | **Primell**: Next prime. **Listell**: (Increment by 1 or next integer, I can't remember).
| `#prev`    | `--`    | **Primell**: Previous prime. **Listell**: (Increment by 1 or previous integer, I can't remember).
| `#round`   | `+-`    | **Primell**: Round to nearest prime. **Listell**: Round to nearest integer.
| `#neg`     | `~`     | Negate.
| `#rec`     | `*~`    | Reciprocal.
| `#bitneg`  | `` `~ ``| _(not yet implemented)_ Bit-wise negate.
| `#factor`  | `/*`    | **Primell**: Returns a list of the prime factors. **Listell**: _(not yet implemented)_ Returns a list of all factors. **Both**: The list is ordered smallest to largest. If negative, a -1 is at the front. If rational, the list includes the reciprocals of the denominator's factors. If zero, an infinite list of factors are returned (everything divides zero). Behaviour with infinities TBD.
| `#digits`  | `/#`    | Returns the base-dependent digits as a two-item list. The first item is the digit list of the integer component, a single zero in the case of a number between (-1, 1) exclusive. The second item is the digit list of the fractional component, empty in the case of an integer, infinite in the case of a repeating decimal.
| `#branchf` | `!/`    | Branch forward, details at the [Conditionals and Control Flow](https://github.com/DPenner1/Primell/wiki/Conditionals-and-Control-Flow) page.
| `#branchb` | `!\`    | Branch backward, details at the [Conditionals and Control Flow](https://github.com/DPenner1/Primell/wiki/Conditionals-and-Control-Flow) page.
| `#brancha` | `!\|`    | Absolute branch, details at the [Conditionals and Control Flow](https://github.com/DPenner1/Primell/wiki/Conditionals-and-Control-Flow) page.

## List Unary Operators

|  Operator  |  Alias  |  Function  
| ---------- | ------- | ---------- 
| `_head`    | `_<`    | Head, returns the first item of the list (index zero).
| `_tail`    | `_>`    | Tail, returns the list with the first item truncated (indexes 1+).
| `_rev`     | `_~`    | Reverses this list.
| `_flat`    | `__`    | Flattens the list, with each sub-list being "deconstructed" and added to the list in-place, eg. `((2 3) 5)__` = `(2 3 5)`
| `_printl`  | `>_`    | _(not yet implemented)_ Outputs a csv list.
| `_prints`  | `>"`    | Outputs a string.

# Binary Operators

## Numeric Binary Operators

|  Operator  |  Alias  |  Function  
| ---------- | ------- | ---------- 
| `#plus#`   | `+`     | Add.
| `#sub#`    | `-`     | Subtract.
| `#mul#`    | `*`     | Multiply.
| `#div#`    | `/`     | Divide.
| `#mod#`    | `%`     | _(not yet implemented)_ Modulus (positive remainder).
| `#pow#`    | `**`    | Exponentiation _(not yet implemented for non-integer rationals)_.
| `#log#`    | `//`    | _(not yet implemented)_ Logarithm.
| `#min#`    | `<`     | Returns the smaller number *(note: This is not a less-than operator as Primell has no reasonable boolean type to return. This could change in the future as it has been a difficult restriction to work around)* 
| `#max#`    | `>`     | Returns the larger number.
| `#range#`  | `..`    | **Primell**: Returns a list of all primes between the specified numbers. **Listell**: Returns a list of all integers between the specified numbers. **Both**: Inclusive left bound, exclusive right bound.
| `#rangei#` | `...`   | **Primell**: Returns a list of all primes between the specified numbers. **Listell**: Returns a list of all integers between the specified numbers. **Both**: Inclusive bounds.
| `#bitand#` | `` `& ``| _(not yet implemented)_ Bit-wise And.
| `#bitor#`  | `` `\| ``| _(not yet implemented)_ Bit-wise Or.
| `#bitxor#` | `` `^ ``| _(not yet implemented)_ Bit-wise Xor.

## List Binary Operators

|  Operator  |  Alias  |  Function  
| ---------- | ------- | ---------- 
| `_concat_` | `<::>`  | Concatenate two lists together.
| `_cond_`   | `?`     | Conditional operator (if-else), details at the [Conditionals and Control Flow](https://github.com/DPenner1/Primell/wiki/Conditionals-and-Control-Flow) page. _(This is not a standard operator and could be redesigned later.)_
| `_findi_`  | `@_`    | Returns the numeric indexes of the right hand object in the left-hand list (empty if none found).
 
## List-Numeric Binary Operators

|  Operator  |  Alias  |  Function  
| ---------- | ------- | ---------- 
| `_at#`     | `@`     | Index, details at [Indexing and Assignment](https://github.com/DPenner1/Primell/wiki/Indexing-and-Assignment) page. _(This is not a standard operator due to the interaction with assignment, and could be redesigned later.)_
| `_append#` | `::>`   | Append a number to the list

## Numeric-List Binary Operators

|  Operator  |  Alias  |  Function  
| ---------- | ------- | ---------- 
| `#cons_`   | `<::`   |  Prepend a number to the list.

# Notes

 - Some of these operators would frequently produce irrational numbers, eventually there will be an interpreter setting for precision.
 - Bit-wise operators (not yet implemented) are interesting on rationals augmented with infinities. Conceptually in Primell, infinity means an arbitrary amount of 0s and 1s for the binary operators. This results in most bit-wise operations on infinity simply returning the infinity (with possible sign flip) but a bit-wise AND between an infinity and a finite value will generally produce NaN (except for zero, which produces zero). This is because the finite value is effectively zero-extended to the left (two's complement has negative values as one-extended, I have yet to decide if I'll simulate two's complement, or go for a sign-bit). Rationals might seem tricky in binary, but if the fractional value repeats, it does so cyclically so its actually possible to have a well-defined result.