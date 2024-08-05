# Indexing

In Primell, indexing is just another operator `@`. Lists in Primell are zero-indexed. There are many special cases to deal with the Primell allows:

  - Indexing past the end of a list returns an empty entry: `(2 3)@3` = `()`
  - Accessing with a negative index starts indexing from the end, with wrap-around: `(2 3 5 7)@(2~)` = `3`, `(2 3 5 7)@(5~)` = `7`
  - Accessing with a fractional value rounds to nearest integer first: `(2 3 5 7)@(5/3)` = `5`
  - Accessing with any infinity or NaN returns an empty entry: `(2 3)@(2/(2-2))` = `()`
  
As a standard operator, indexing applies a for-each automatically when passed a list index instead of a numeric index, allowing selection of items from a list in any order:

    (2 3 5 7 11 13 17)@(5 2)
    = 13 5

In Listell, this can be combined with the range operator `..` for list-slicing, including with negative index wrap around (this does not work in Primell, as its "range" operator skips non-primes):

    (2 3 5 7 11 13 17)@(2..6)
    = 5 7 11 13
    (2 3 5 7 11 13 17)@(1~..3)
    = 17 2 3 5
    (2 3 5 7 11 13 17)@(2..(2~))
    = 5 3 2 17

# Assignment

*section todo*

# Assignment to index

*section todo, but in simple cases this works exactly how you think it would based on other programming languages. In harder cases (multi-index, nested lists, sub-sub-index) the implementation isn't even fully tested yet, though at least appears to work for each of those cases individually*
