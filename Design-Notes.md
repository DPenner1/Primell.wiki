# Primell's central tenets

Rules:

  - There are no runtime errors
     - Any current runtime errors are a language implementation error, not language design
  - All operators work on all datatypes
     - This contributes to having no run-time errors

Goals:

  - Minimalism
  - Intuitiveness, for very particular people
  - Being non-restrictive, allowing the programmer to <s>make mistakes</s> achieve greatness


# Minimalism vs Intuitiveness

One of Primell's goals is minimalism. The fewer syntax and execution rules, the better. However, it should still be relatively intuitive to to the average programmer, at least in simple cases (and when you use the non-restricted source version, Listell).

Order of execution is one area where these two conflict a little. Primell maintains a relatively strict left-to-right order of execution. This flies in the face of standard math conventions, eg. `2 + 3 * 5` will result in 25 in Primell. Ultimately here, minimalism won out. Primell is just numbers, list and operators, and so is intended to have a lot of operators. If there was an order-of-operator hierarchy, that could get out of hand extremely quickly, and user-defined operators are planned for the future.

One very specific case where the language designer dislikes the unintuitive result of minimalism is the unary negation operator. To fit with the strict left-to-right order, all unary operators are placed after their operand. This works for increment/decrement operators (next prime/prev prime in Primell) `2++`, `5--`, but no one usually puts the negation afterwards. Worse yet, due to the strong distinction Primell draws between unary and binary operators, the syntax doesn't allow for the standard `-` sign to be used for both unary and binary purposes. So, as it stands, the tilde `~` is the unary negation operator, and is also used in a few other natural contexts like negative conditional `?~` and bit-wise negation `` `~ ``, and a few tortured contexts like list reverse `_~` and reciprocal `*~`.

# Syntax

Striving for minimalism, Primell has a relatively simple syntax. Most of Primell's power comes from its operators and their modifiers, so most symbols are used to define those. 

Additionally, the syntax is designed such that spaces should generally not be necessary except for separating items in a list. This is so Primell can be well-minified for when it inevitably replaces JavaScript. Occasionally, a lack of spaces does result in different programs, but those cases are the programmer's fault. For example, the syntax for starting a comment is `~~`. That's the same as unary negation symbol twice, but why would you do that? 

## Concatenation

_Using Listell code, the unrestricted source version of Primell._

Interesting design choice of what should happen if you have `x = (1 2 3)` and then write `(x 4 5 6)`, should it result in `(1 2 3 4 5 6)` or `((1 2 3) 4 5 6)`? The original C# version did the former, but it now does the latter.

Under syntactical minimalism, it should do the former, because you could easily specify `((x) 4 5 6)` if you wanted to achieve the latter result. However, under mechanical minimalism it should do the latter: the variable contains a single object to be added to the list. The tie breaker is an unintuitive result of the append-all strategy combined with Primell's immediate evaluation. 

Consider trying to initialize multiple new variables: `(y z) = (1 2)`. This _looks_ like it should initialize `y` and `z` with `1` and `2`, but Primell actually immediate evaluates and initializes `y` and `z` to empty lists (because what _looks_ like variables are actually nullary operators which produce a result when called - assignment merely functions as a way to define the nullary operator). 

With "append-all", they would get concatenated and produce a singular empty list (which I don't know if the code maintains a reference to one of the variables or indeed what I would even want to happen next). So Primell does the latter by default, but a syntax is available for the "append-all" strategy, prefixing with a semi-colon: `(;x 4 5 6)`

The prefix vs postfix semi-colon was a design decision itself: The main issue thing is having it prefix better fits the left-to-right evaluation order of Primell. A post-fix would mean that Primell is done evaluating the object, only to learn right after that it actually needs to append to the object it thought it finished. In addition the post-fix would be a little ambiguous `(x; 4 5 6)`, would that produce `((1 2 3 4)(5 6))` or `(1 2 3 4 5 6)`? Ambiguity could be resolved with yet another syntax (eg. `;;` for really append-all), but the prefix is unambiguous and works. 

While overlooked in the original decision, this ended up working for conditional operators. With both prefix and postfix append, it ends up being impossible to determine what the head and tail of list end up being (in the case of operator applied to head returning an empty list, an append then adds to that empty list "shifting" the tail into the head). With the prefix, it allows straightforward evaluation of that one term, and if it results in an empty list, the next one in a possible `;` chain. But, it at least allows the tail to remain unevaluated even if the head necessarily must be.

## Assignment

In the end, several factors contributed to a more complicated assignment function than was strictly necessary. Intuitiveness definitely won out over minimalism here. It was entirely possible to create a left-to-right assignment like `3 -> x` that acted like all the other operators, but:

  - The syntax for assigning to index would be clunkier, requiring parentheses or `$`: `3 -> (x@2)`, `3 ->$ x@2`
  - The `x = 3` syntax is generally well-understood
  - Doing so allowed additional porting of the combined operator/assignment syntax present in other languages, though Primell does switch the order as compared to the C-family: `x =+ 3`
  - Assignment is primarily to store values for later calculations, usually not for the assignment result itself

As the differences crept up, it just made sense to treat assignment as an independent concept within Primell and draw parallels to the standard operators when possible, rather than the previous approach of considering it a standard operator and slowly adding exceptions to make it behave more intuitively.

## For-each blocks

These were mainly designed with the goal of getting left-handed and right-handed for-each blocks to be concisely notated using few distinct symbols and avoiding nested brackets (of any kind) where possible. 

Right now, combining both at once produces a sort of nested loop. At some point, I'll probably try to extend the syntax to allow for a zip-map functionality (apply operator across like-indices). Ideally with the truncate modifier specially allowed into this syntax

## Source Restriction

Primell only allows symbols and prime numbers. At the moment, things are mostly being further restricted to the ASCII range, but the eventual plan is to follow this pattern for the whole of the Unicode range. However, due to wide use of the Greek alphabet in math, I'll likely make the exception to consider the Greek alphabet as symbols, to add more available symbols and built-in operators.

# Type system

Primell's type system is what the language designer would call "monolithic."

Many modern programming languages have worked against the type errors of early programming languages by introducing type systems with strict rules, but which can be infinitely expanded on with new types. Primell takes the opposite approach, having eliminated type errors by having operators work regardless of datatype, having the boundaries between those datatypes be a bit blurry, and not allowing expansion beyond what Primell deems appropriate.

Current examples of datatype blurriness are:
 
  - Booleans are merely simulated
  - One-item list is automatically unboxed to its contents
  - Strings exist in syntax only: they are converted to a list of numbers
  - Lists are themselves a regular datatype and can thus be elements of other lists (nested lists)

## Infinite Lists

In order to not error, lists get virtually extended with empty entries as needed. This is most notable when indexing, but also occurs with binary numeric operators, whose default with list operands is to operate across like-indexes (and so virtually extends the shorter one).

But, infinities are weird. For example, what if you've generated an infinite list of primes and then try to reverse that list? Because Primell does not error, it tries to produce the most reasonable result possible despite this being a conventionally undefined operation. In scenarios like this, the design is to "bump" the infinity, ie. a larger infinity. Generally, lists generated would be countably infinite and so we take an uncountable infinity to resolve the ambiguity.

In less mathy terms, because of the undefined result at infinity, we just take a larger infinity so there's more virtual extension of empty entries. So reversing any infinite list results in an infinite list of empty entries! Note there's more infinite weirdness here. Because Primell is at its core a functional language, it does not maintain a memory of previous operations. So reversing an infinite list twice does not get you the original list back (unless it was infinite empties to begin with).

Because of the existence of infinite lists, Primell is of course implemented with lazy evaluation. However, it is designed to *look* like it's immediately evaluated. Operators with side effects trigger those side-effects per the left-to-right order of operations. Additionally, Primell does its best to keep track of what lists have infinite lengths and can shortcut evaluate if necessary. For example, indexing at infinity simply results in Primell returning an empty list, without having to evaluate all the way out there. However, at the moment, the implementation may have issues indexing into the small range between int.Max and infinity (exclusive bounds).

# Laziness

The general goal of Primell is to *appear* intuitive from a procedural programmer's point of view, yet remain functional largely to support infinite lists and be overall mathematically inclined.

It took a while for the language designer realize what the balance was so it may be violated in some places, but the current goal is that the language is *parsed* eagerly and/or functions are evaluated eagerly, but the resulting *objects are evaluated* lazily. This can allow for the appearance of immediate evaluation, in particular when functions have side effects, yet still generate lazily evaluated infinite lists.

# Future

I spent most of my free time in July 2024 learning F# and porting the original C#. The goal was getting the existing examples to work. In the end I discovered the Turing machine example didn't actually work correctly in the original C#, so that absolved me of the hardest work. Development will now slow to a sustainable pace.

Smaller things:

  - More operators and modifiers, especially if they existed in the C# version.
  - More infinite list support (and test cases)
  - Further testing/fixes on assignment/indexing functionality. Primell mostly sticks to functional programming except for assignments to variables (and indexes thereof). The way I set-up the data structures in F#, while nice for most other purposes, made assignment to sub-indexes very challenging.

The big remaining goal I want to hit is first-class operators and user-defined operators. This will augment Primell's all-in-one type system. Source files themselves will be considered operators, and thus can be called from other files. A large part of it is planned to effectively mimic Lisp's quote functionality, and this should also help with a better implementation for the conditional operators. This will probably be preceded by general code clean-up/re-arch of the Engine->Parser->Operator call chain with program state being involved in all three.

The main thing that's still a bit up in the air is how existing operators will function on first-class operators-as-objects. Naturally it will be some sort of function composition. There's an immediate problem of composing binary operators - you could chain them and then arbitrarily construct n-parametered operators, but Primell has no syntax to handle that. Function currying is an obvious solution, but the fact Primell binary operators are infix-notated, with left and right arguments immediately makes the syntax for that incredibly unintuitive (at least as far as the design ideas I've been able to come up with). At present, the design is an eval function which takes an operator and a list, with that list being enumerated for the arguments, allowing more than just binary (though super-binary operators cannot be invoked through the normal syntax).