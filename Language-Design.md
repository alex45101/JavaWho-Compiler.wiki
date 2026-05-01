# Language Design

## Why this language?

JavaWho started from a skeleton our class made available, called pOOP. Out of the options to select from, we picked the OOP track because object-oriented programming was the topic that felt most worth understanding from the inside. Most languages we already use are object-oriented, so the chance to take one apart — classes, inheritance, dispatch, type rules — and put it back together as a working compiler was the most interesting choice.

The README sums up the goal in one line: *"(Pathetic) object-oriented programming. The goal is for us to better understand how object-oriented programming languages work."*

We targeted JavaScript because it is everywhere, easy to run without a separate toolchain, and removes a lot of the noise that would otherwise distract from the parts we actually wanted to learn — the type system and the OOP semantics.

## Why this design?

The design is deliberately small. We wanted enough surface area to make the OOP semantics interesting (classes, fields, methods, inheritance, super, subtyping) and as little else as we could get away with.

Here are the big parts that we took out:

- **One loop.** `while` only. No `for`, no `do/while`.
- **One comparison operator.** `<` only. `>`, `<=`, `>=` were left out because they reduce to `<` and add no new ideas.
- **No logical operators.** No `&&`, `||`, or `!`. Boolean expressions are built out of comparisons and equality.
- **No arrays, no generics, no statics.** None of these change how OOP works, and all of them add real implementation cost.
- **Field access only through `this`.** Inside a method, fields are reached as `this.Name`, not as a bare `Name`.
- **Classes live at the top of the program.** All `classdef`s come first, then the entry-point statements. There is no nesting and no forward-reference dance.

The two pieces we *did* spend our complexity budget on are the things that make OOP non-trivial:

1. **A type checker that understands subtyping.** A `Cat` can be assigned to an `Animal` variable, a method can be called on a base-class type and dispatch correctly, and `super(...)` arguments are checked against the parent's constructor.
2. **Return-path analysis.** A method declared as returning a non-`Void` type must return on every path. The checker walks `if`/`else` and block structure to confirm this, and it also rejects using a `Void` call as a value.