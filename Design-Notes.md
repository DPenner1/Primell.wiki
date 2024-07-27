# Design notes

_Using Listell code, the intended unrestricted source version of Primell._

## Concatenation

Interesting design choice of what should happen if you have `x = (1 2 3)` and then write `(x 4 5 6)`, should it result in `(1 2 3 4 5 6)` or `((1 2 3) 4 5 6)`? The original C# version did the former, but it now does the latter. 

This is because of an unintuitive result with Primell's immediate evaluation. Consider trying to initialize multiple new variables: `y z =$ 1 2`. This _looks_ like it should initialize `y` and `z` with `1` and `2`, but Primell actually immediate evaluates and initializes `y` and `z` to empty lists (because what _looks_ like variables are actually nullary operators which produce a result when called - assignment merely functions as a way to define the nullary operator). 

Under the former "append-all" strategy, they would get concatenated and produce a singular empty list (which I don't know if the code maintains a reference to one of the variables or indeed what I would even want to happen next). So Primell does the latter, but I'll likely later include the ability to explicitly choose to do the former, maybe with the following syntax: `(x; 4 5 6)`

# Future

I spent most of my free time in July 2024 learning F# and porting the original C#. The goal was getting the existing examples to work. In the end I discovered the Turing machine example didn't actually work correctly in the original C#, so that absolved me of the hardest work. Development will now slow to a sustainable pace.

The initial batch of post-F#-port change will concentrate on

  - Code clean-up
  - Adding more expected operators, especially if they existed in the C# version.
  - One of the main points of switching to F# was easier handling of infinite lists, but I mostly ignored that as I was working on the port
  - Updating the grammar file generally, as I held it static for comparison purposes with C#, but some parts were clunky to work with
    - Making a separate Listell grammar file may come of this.
  - Further work on assignment/indexing functionality. Primell is mostly functional except for that, and the way I set-up the data structures in F# made that especially difficult. In particular I ended up "boxing" values, but surely having the object "reference" the mutable parent would be cleaner.

Once that initial batch has progressed well, the main goal I want to hit is first-class operators and user-defined operators. The solution I'm designing for effectively does both simultaneously. This will augment Primell's all-in-one type system. Source files themselves will be considered operators, and thus can be called from other files.

The main thing that's still a bit up in the air is how existing operators will function on first-class operators-as-objects. Naturally it will be some sort of function composition. There's an immediate problem of composing binary operators - you could chain them and then arbitrarily construct n-valued operators, but Primell has no syntax to handle that. Function currying is an obvious solution, but the fact Primell binary operators are infix-notated, with left and right arguments immediately makes the syntax for that incredibly unintuitive (at least as far as the design ideas I've been able to come up with). Probably it will be implicit empties again - whenever the programmer does something weird, Primell generally returns an empty object, it would make sense to do it here too. If a ternary operator would be created, make one of the operands an empty list instead.