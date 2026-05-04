# Syntax and Examples

For the full grammar, see [Formal Syntax](Formal-Syntax). This page walks through the language by example, including a few cases that are intentionally rejected.

## A minimal class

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

## Inheritance and `super`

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

## Loops, `break`, and string concatenation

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

## Return-path checking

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

## Assignment Path Checking

Using a variable that is not guaranteed to be assigned.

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

Adding an else or assigning the variable before the `if` is okay.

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

## Uninitialized variable use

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
