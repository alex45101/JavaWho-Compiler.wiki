# Building and Running

JavaWho is a .NET 10 project written in C#. There are two ways to build and run it, depending on which one you prefer.

## Prerequisites

- The .NET 10 SDK.
- Either Visual Studio 2026 (or newer with .NET 10 support) **or** the `dotnet` CLI.

## Repository layout

```
JavaWho-Compiler/
  JavaWhoCompiler/      The compiler itself: Tokenizer, Parser, TypeChecker
  CompilerTests/        xUnit tests for each compiler stage
  ConsolePlayground/    Console host used to drive the compiler manually
  CodeExamples/         Sample JavaWho programs (.txt)
```

## Option 1: Visual Studio

1. Open `JavaWhoCompiler/JavaWhoCompiler.slnx` in Visual Studio.
2. Set `ConsolePlayground` as the startup project.
3. Build the solution (Ctrl+Shift+B).
4. Run with F5 (debug) or Ctrl+F5 (without debugger).

To run the test suite, open Test Explorer and run the tests in `CompilerTests`.

## Option 2: .NET CLI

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

## Running a JavaWho program

Today the compiler stops at type checking — there is no JavaScript output yet (see [Code Generation](Code-Generation)). The intended workflow is to load a `.txt` file from `CodeExamples/`, run it through `Tokenizer.Tokenize`, `Parser.Parse`, and `TypeChecker.Check`, and observe success or a thrown error. The `ConsolePlayground` project is the place to wire that up; in its current state on `master` it is a Hello World stub.
