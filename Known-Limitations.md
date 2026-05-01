# Known Limitations

JavaWho is intentionally small. Most of these limits are choices we made to keep the compiler tractable for a course project, not bugs.

## Structural

- **Methods can only be defined inside classes.** There are no top-level or free functions.
- **All classes must appear at the top of the file.** The program is a sequence of class definitions followed by entry-point statements. You cannot interleave them.
- **One source file.** There is no module or import system.
- **No static methods or static fields.** Everything is per-instance.

## Types and values

- **Built-in types are limited to `Int`, `Boolean`, `Void`, and `String`.** Plus any class type the user defines.
- **No arrays, lists, maps, or other collections.** There is no way to hold more than one value of a type without writing your own linked-list-style class.
- **No `null`.** A class-typed variable is either uninitialized (and unreadable) or holds a real object.
- **No generics.**

## Expressions and operators

- **Only one comparison operator: `<`.** There is no `>`, `<=`, or `>=`. To express "greater than", swap the operands.
- **Comparisons do not chain.** `a < b < c` is a parse error. Each `<` expression takes exactly two operands.
- **No logical operators.** There is no `&&`, `||`, or `!`. Boolean expressions are built out of comparisons and `==` / `!=`.
- **No bitwise operators.**
- **No compound assignment.** No `+=`, `-=`, `++`, `--`. You write `x = x + 1`.
- **`+` is the only string operation.** No indexing, no length, no substring.

## Control flow

- **`while` is the only loop.** No `for`, no `do/while`, no `foreach`.
- **No `continue`.** Only `break`.
- **No exceptions, no `try`/`catch`.**
- **No `switch`.**

## OOP

- **Field access only through `this`.** Inside a method, you must write `this.Field`. From outside the class, fields are not reachable at all — expose them through methods.
- **No access modifiers.** There is no `public` / `private` / `protected`. The "all access goes through methods" rule above is what stands in for visibility.
- **No interfaces or abstract classes.** Inheritance is single-parent class inheritance only.
- **No method overloading.** A class has at most one method with a given name.
- **No constructor overloading.** A class has exactly one `init`.

## Tooling

- **No code generation yet.** Tokenizing, parsing, and type checking work end-to-end. The JavaScript backend is a work in progress on a separate branch — see [Code Generation](Code-Generation).
- **No optimization pass.** This was an explicit non-goal listed in the original proposal.
- **No standard library beyond `println`.**
