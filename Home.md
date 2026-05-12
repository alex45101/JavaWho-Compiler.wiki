# JavaWho-Compiler Wiki

JavaWho is a small, Java-like, object-oriented language that compiles to JavaScript. It was built as a two-person course project to learn how object-oriented languages work in practice — specifically how classes, inheritance, type checking, and return-path analysis fit together inside a compiler.

The compiler is written in C# (.NET 10) and currently runs through tokenization, parsing, and type checking. Code generation to JavaScript is a work in progress.

## Contents

- [Building and Running](#building-and-running)
- [Syntax and Examples](#syntax-and-examples)
- [Language Design](#language-design)
- [Known Limitations](#known-limitations)
- [Lessons Learned](#lessons-learned)
- [Appendix: Formal Syntax](#appendix-formal-syntax)

---

## Building and Running

JavaWho is a .NET 10 project written in C#. There are two ways to build and run it, depending on which one you prefer.

### Prerequisites

- The .NET 10 SDK.
- Either Visual Studio 2026 (or newer with .NET 10 support) **or** the `dotnet` CLI.

### Repository layout

```
JavaWho-Compiler/
  JavaWhoCompiler/      The compiler itself: Tokenizer, Parser, TypeChecker
  CompilerTests/        xUnit tests for each compiler stage
  ConsolePlayground/    Console host used to drive the compiler manually
  CodeExamples/         Sample JavaWho programs (.txt)
```

### Option 1: Visual Studio

1. Open `JavaWhoCompiler/JavaWhoCompiler.slnx` in Visual Studio.
2. Set `ConsolePlayground` as the startup project.
3. Build the solution (Ctrl+Shift+B).
4. Run with F5 (debug) or Ctrl+F5 (without debugger).

To run the test suite, open Test Explorer and run the tests in `CompilerTests`.

### Option 2: .NET CLI

From the repository root:

```
dotnet build
```

To run the playground:

```
dotnet run --project ConsolePlayground
```

To run the tests:

```
dotnet test
```

### Running a JavaWho program

Today the compiler stops at a half baked code gen. The intended workflow is to load a `.txt` file from `CodeExamples/`, run it through `Tokenizer.Tokenize`, `Parser.Parse`, and `TypeChecker.Check`, and observe success or a thrown error. The `ConsolePlayground` project is the place to test out different programs and *weird* cases.

### Code generation status

The JavaScript backend is being developed on a separate branch and is not yet on `master`. This section will be filled in once that work lands.

---

## Syntax and Examples

For the full grammar, see [Appendix: Formal Syntax](#appendix-formal-syntax). This section walks through the language by example, including a few cases that are intentionally rejected.

### A minimal class

```
class Pet
{
    String Name;
    Int Age;

    init(String name, Int age)
    {
        Name = name;
        Age = age;
    }

    method Info() Void
    {
        println("Pet Name: " + Name + ", Age: " + Age);
    }
}

Pet john;
john = new Pet("john", 8);
john.Info();
```

Notes:
- `init` is the constructor. Every class must declare one.
- Method headers are `method Name(params) ReturnType`. The return type comes after the parameter list, not before the name.
- Fields are declared at the top of the class with `Type Name;`.
- Statements after the last class are the program's entry point.

### `this` and self-dispatch

Inside a method, fields are accessed by their bare name. `this` is used to call another method on the same instance:

```
class Counter
{
    Int Value;

    init(Int start)
    {
        Value = start;
    }

    method Increment() Void
    {
        this.SetValue(Value + 1);
    }

    method SetValue(Int v) Void
    {
        Value = v;
    }
}

Counter c;
c = new Counter(0);
c.Increment();
c.Increment();
```

There is no `this.Value` field syntax — fields are only accessible by name from inside the class. Outside, all field access goes through methods.

### Inheritance and `super`

```
class Cat extends Pet
{
    Int Lives;

    init(String name, Int age, Int lives)
    {
        super(name, age);
        Lives = lives;
    }

    method LoseLives(Int livesToLose) Boolean
    {
        Int tempLives;
        tempLives = Lives - livesToLose;

        if (tempLives < 0)
        {
            return false;
        }

        Lives = tempLives;
        return true;
    }
}

Pet sam;
sam = new Cat("sam", 1, 9);
sam.Info();
```

Notes:
- A subclass constructor calls `super(...)` to run the parent's `init`. The arguments are type-checked against the parent's constructor signature.
- `Pet sam; sam = new Cat(...)` is allowed because `Cat` is a subtype of `Pet`. Calling `sam.Info()` dispatches normally.

### `super` arguments are checked

`super(...)` is type-checked against the parent's `init` signature. Passing the wrong arity or wrong types is rejected:

```
class Cat extends Pet
{
    Int Lives;

    init(String name, Int age, Int lives)
    {
        super(name);       // rejected: Pet.init expects (String, Int)
        Lives = lives;
    }
}
```

The correct call matches the parent's parameter list:

```
init(String name, Int age, Int lives)
{
    super(name, age);
    Lives = lives;
}
```

### Loops, `break`, and string concatenation

```
Int a;
a = 0;

while (a < 5)
{
    println(a);
    a = a + 1;
}

String text;
text = "";

while (text != "aaaa")
{
    if (text == "aa")
    {
        println("double aa");
    }

    println(text);
    text = text + "a";
}
```

Notes:
- `+` is overloaded: `Int + Int` is `Int`, and any combination of `String` with `Int` or `String` is `String`.
- `break` exits the nearest enclosing `while`. There is no `continue`.
- The only comparison operator is `<`. To express "greater than", swap the operands.

### Return-path checking

A non-`Void` method must return on every path:

```
method Bad(Int x) Int
{
    if (x < 0)
    {
        return 0;
    }
    // No return on the else path -- type checker rejects this.
}
```

Adding the missing return makes it valid:

```
method Good(Int x) Int
{
    if (x < 0)
    {
        return 0;
    }
    return x;
}
```

A `Void` method is not required to return, but it must not return a value:

```
method Greet() Void
{
    println("hi");      // ok
    return;             // ok
    return println(0);  // rejected: cannot use a Void call as a value
}
```

### Equality across unrelated types

`==` and `!=` require both operands to share a type relationship. Comparing two unrelated class types is rejected at type-check time:

```
class Pet
{
    String Name;
    init(String name) { Name = name; }
}

class Car
{
    Int Speed;
    init(Int speed) { Speed = speed; }
}

Pet p;
Car c;
p = new Pet("rex");
c = new Car(60);

if (p == c)        // rejected: Pet and Car are unrelated types
{
    println("?");
}
```

`Cat == Pet` is allowed because the two types share a hierarchy.

### Uninitialized variable use

JavaWho checks that a local variable has been assigned before it is read:

```
Int x;
println(x);  // rejected: x has been declared but never assigned
```

Assigning first makes it valid:

```
Int x;
x = 5;
println(x);
```

Using a variable that is not guaranteed to be assigned:

```
method Bad(Int x) Void
{
    Int y;
    if(x < 5)
    {
        y = 4;
    }

    println(y); //rejected: since y is not guaranteed to be assigned
}
```

Adding an else or assigning the variable before the `if` is okay:

```
//assignment with an else
method Good(Int x) Void
{
    Int y;
    if(x < 5)
    {
        y = 4;
    }
    else
    {
        y = 2;
    }

    println(y); //ok
}
```

```
//assignment outside the if
method Good(Int x) Void
{
    Int y;
    y = 2;

    if(x < 5)
    {
        y = 4;
    }

    println(y); //ok
}
```

---

## Language Design

### Why this language?

JavaWho started from a skeleton our class made available, called pOOP. Out of the options to select from, we picked the OOP track because object-oriented programming was the topic that felt most worth understanding from the inside. Most languages we already use are object-oriented, so the chance to take one apart — classes, inheritance, dispatch, type rules — and put it back together as a working compiler was the most interesting choice.

The README sums up the goal in one line: *"(Pathetic) object-oriented programming. The goal is for us to better understand how object-oriented programming languages work."*

We targeted JavaScript because it is everywhere, easy to run without a separate toolchain, and removes a lot of the noise that would otherwise distract from the parts we actually wanted to learn — the type system and the OOP semantics.

### Why this design?

The design is deliberately small. We wanted enough surface area to make the OOP semantics interesting (classes, fields, methods, inheritance, super, subtyping) and as little else as we could get away with.

Here are the big parts that we took out:

- **One loop.** `while` only. No `for`, no `do/while`.
- **One comparison operator.** `<` only. `>`, `<=`, `>=` were left out because they reduce to `<` and add no new ideas.
- **No logical operators.** No `&&`, `||`, or `!`. Boolean expressions are built out of comparisons and equality.
- **No arrays, no generics, no statics.** None of these change how OOP works, and all of them add real implementation cost.
- **Classes live at the top of the program.** All `classdef`s come first, then the entry-point statements. There is no nesting and no forward-reference dance.

The two pieces we *did* spend our complexity budget on are the things that make OOP non-trivial:

1. **A type checker that understands subtyping.** A `Cat` can be assigned to an `Animal` variable, a method can be called on a base-class type and dispatch correctly, and `super(...)` arguments are checked against the parent's constructor.
2. **Return-path analysis.** A method declared as returning a non-`Void` type must return on every path. The checker walks `if`/`else` and block structure to confirm this, and it also rejects using a `Void` call as a value.

### What is JavaWho realistic for?

Given the feature set, JavaWho is realistic for:

- Small teaching examples that exercise OOP: linked-list classes, simple inheritance hierarchies, polymorphic dispatch through a base-class variable.
- Programs that fit in one file and don't need I/O beyond `println`.
- Anything where the point is to demonstrate type rules, subtyping, or return-path analysis.

It is not realistic for:

- Programs that need collections — without arrays you build your own linked list.
- Numerics-heavy work — no `Float` or `Double`.
- File or network I/O — only `println`.

---

## Known Limitations

JavaWho is intentionally small. Most of these limits are choices we made to keep the compiler simple for a course project.

### Structural

- **Methods can only be defined inside classes.** There are no top-level or free functions.
- **All classes must appear at the top of the file.** The program is a sequence of class definitions followed by entry-point statements. You cannot interleave them.
- **One source file.** There is no module or import system.
- **No static methods or static fields.** Everything is per-instance.

### Types and values

- **Built-in types are limited to `Int`, `Boolean`, `Void`, and `String`.** Plus any class type the user defines.
- **No arrays, lists, maps, or other collections.** There is no way to hold more than one value of a type without writing your own linked-list-style class.
- **No `null`.** A class-typed variable is either uninitialized (and unreadable) or holds a real object.
- **No generics.**

### Expressions and operators

- **Only one comparison operator: `<`.** There is no `>`, `<=`, or `>=`. To express "greater than", swap the operands.
- **Comparisons do not chain.** `a < b < c` is a parse error. Each `<` expression takes exactly two operands.
- **No logical operators.** There is no `&&`, `||`, or `!`. Boolean expressions are built out of comparisons and `==` / `!=`.
- **No bitwise operators.**
- **No compound assignment.** No `+=`, `-=`, `++`, `--`. You write `x = x + 1`.
- **`+` is the only string operation.** No indexing, no length, no substring.

### Control flow

- **`while` is the only loop.** No `for`, no `do/while`, no `foreach`.
- **No `continue`.** Only `break`.
- **No exceptions, no `try`/`catch`.**
- **No `switch`.**

### OOP

- **No access modifiers.** There is no `public` / `private` / `protected`. The "all access goes through methods" rule above is what stands in for visibility.
- **No interfaces or abstract classes.** Inheritance is single-parent class inheritance only.
- **No constructor overloading.** A class has exactly one `init`.

### Tooling

- **No optimization pass.** This was an explicit non-goal listed in the original proposal.
- **No standard library beyond `println`.**

---

## Lessons Learned

### Re-architect the type checker

If we started over, the biggest change would be the structure of the type checker. The current one works, but adding a new feature — a new statement, a new type rule, a new operator — means touching several places and re-reasoning about cases each time. We would design the next version around something easier to extend: clearer separation between expression typing, statement checking, and environment tracking, and a single place to add a new node's rule rather than several.

This was the part of the project that grew the fastest. The type checker is around 1,300 lines and the parser is around 800. As the language got more interesting (subtyping, `super` calls, return-path analysis, void-as-value checks), the cost of every new addition kept climbing.

### Need to do more rigorous testing before saying it's done

A pattern we hit repeatedly: write an implementation, write tests for the cases we thought of, watch them pass, move on — and then later, while writing an example program or thinking about a different feature, realize "wait, what happens if someone writes *this*?" The answer was usually "something wrong, and our tests didn't catch it."

The cases we kept missing the first time were almost always edge cases in control flow and types: a return inside one branch of an `if` but not the other, an expression statement whose value is `Void`, equality between two unrelated class types, a `super` call with the wrong parameters. The fix going forward is to spend more time generating "weird input" *before* writing the implementation, rather than after.

### Things we would keep

- Targeting JavaScript. It removed a lot of work that would not have taught us anything we cared about.
- Keeping the language small. Every feature we cut was a feature we did not have to debug.
- C-like syntax over S-expressions. Reading our own example programs was much easier this way.
- Two-person team size. Communication overhead was low, and we could each own a layer (tokenizer/parser vs. type checker) without stepping on each other.

---

## Appendix: Formal Syntax

The complete grammar for JavaWho. This is the authoritative version and is kept in sync with the parser.

```
var is a variable
classname is the name of a class
methodname is the name of a method
str is a string
i is an integer

comment ::= `//` (~newline)* newline
          | `/*` (~`*/`)* `*/`

type ::= `Int` | `Boolean` | `Void` | Built-in types
         classname class type; includes Object and String

comma_exp ::= [exp (`,` exp)*]

primary_exp ::=
  var | str | i | Variables, strings, and integers are
                  expressions
  `(` exp `)` | Parenthesized expressions
  `this` | Refers to my instance
  `true` | `false` | Booleans
  `println` `(` exp `)` | Prints something to the terminal
  `new` classname `(` comma_exp `)` Creates a new object

call_exp ::= primary_exp (`.` methodname `(` comma_exp `)`)*

mult_exp ::= call_exp ((`*` | `/`) call_exp)*

add_exp ::= mult_exp ((`+` | `-`) mult_exp)*

comp_exp ::= add_exp ['<' add_exp]

eq_exp ::= comp_exp [('==' | '!=') comp_exp]

exp ::= eq_exp

vardec ::= type var

stmt ::= exp `;` | Expression statements
         vardec `;` | Variable declaration
         var `=` exp `;` | Assignment
         `while` `(` exp `)` stmt | while loops
         `break` `;` | break
         `return` [exp] `;` | return, possibly void
         if with optional else
         `if` `(` exp `)` stmt [`else` stmt] |
         `{` stmt* `}` Block

comma_vardec ::= [vardec (`,` vardec)*]

methoddef ::= `method` methodname `(` comma_vardec `)` type
              `{` stmt* `}`

constructor ::= `init` `(` comma_vardec `)` `{`
                [`super` `(` comma_exp `)` `;` ]
                stmt*
                `}`

classdef ::= `class` classname [`extends` classname] `{`
             (vardec `;`)*
             constructor
             methoddef*
             `}`

program ::= classdef* stmt+  stmt+ is the entry point
```
