# Lessons Learned

The honest version of "what would you do differently".

## Re-architect the type checker

If we started over, the biggest change would be the structure of the type checker. The current one works, but adding a new feature — a new statement, a new type rule, a new operator — means touching several places and re-reasoning about cases each time. We would design the next version around something easier to extend: clearer separation between expression typing, statement checking, and environment tracking, and a single place to add a new node's rule rather than several.

This was the part of the project that grew the fastest. The type checker is around 1,300 lines and the parser is around 800. As the language got more interesting (subtyping, `super` calls, return-path analysis, void-as-value checks), the cost of every new addition kept climbing.

## Write the test cases *before* convincing yourself the code works

A pattern we hit repeatedly: write an implementation, write tests for the cases we thought of, watch them pass, move on — and then later, while writing an example program or thinking about a different feature, realize "wait, what happens if someone writes *this*?" The answer was usually "something wrong, and our tests didn't catch it."

The cases we kept missing the first time were almost always edge cases in control flow and types: a return inside one branch of an `if` but not the other, an expression statement whose value is `Void`, equality between two unrelated class types, a `super` call with the wrong arity. The fix going forward is to spend more time generating "weird input" *before* writing the implementation, rather than after.

## Things we would keep

- Targeting JavaScript. It removed a lot of work that would not have taught us anything we cared about.
- Keeping the language small. Every feature we cut was a feature we did not have to debug.
- C-like syntax over S-expressions. Reading our own example programs was much easier this way.
- Two-person team size. Communication overhead was low, and we could each own a layer (tokenizer/parser vs. type checker) without stepping on each other.

## Things we are less sure about