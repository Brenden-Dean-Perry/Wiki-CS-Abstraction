# Abstraction Guide

**Abstraction** means focusing on what matters for your purpose and leaving out the rest.

You already do this every day. To drive a car, you use a steering wheel and pedals. You don't think about how the engine or motor works, and you can switch from a gasoline car to an electric one without relearning how to steer. The controls stay the same while the machinery behind them changes.

Software uses the same idea. When you write `File.ReadAllText("notes.txt")`, you think "read this file." You don't think about where the file sits on the disk or how its bytes become letters.

**What you need to know first:** variables, `if`, loops, and how to call a method (a named block of code, called a function in some languages). Everything else is explained as it comes up.

## Contents

- [The problem it solves](#the-problem-it-solves)
- [The three parts of an abstraction](#the-three-parts-of-an-abstraction)
- [Why it is powerful](#why-it-is-powerful)
- [Where to go next](#where-to-go-next)
- [Reading the C# examples](#reading-the-c-examples)
- [Where the idea came from](#where-the-idea-came-from)

## The problem it solves

A shop gives 10% off orders over 50, then adds 8% sales tax. Here is the checkout code:

```csharp
decimal[] cart = [20.00m, 35.50m, 10.00m];

decimal total = 0;
foreach (decimal price in cart)
    total += price;             // 65.50

if (total > 50)
    total *= 0.90m;             // 10% off: 58.95

total *= 1.08m;                 // 8% tax: 63.666

Console.WriteLine($"You pay {total:F2}");   // You pay 63.67
```

This works. But the invoice needs the same total, so someone copies these lines. Then the refund screen needs them too. When the tax rate changes, you must find and fix every copy, and missing one means customers see different totals in different places.

Now put the same lines in a method and give it a name:

```csharp
decimal[] cart = [20.00m, 35.50m, 10.00m];

Console.WriteLine($"You pay {TotalFor(cart):F2}");        // You pay 63.67
Console.WriteLine($"Invoice total: {TotalFor(cart):F2}"); // Invoice total: 63.67

static decimal TotalFor(decimal[] prices)
{
    decimal total = 0;
    foreach (decimal price in prices)
        total += price;

    if (total > 50)
        total *= 0.90m;

    total *= 1.08m;
    return total;
}
```

The calculation didn't change. What changed is **how much the rest of the program has to know**. The checkout and the invoice no longer deal with discounts or tax. They ask for a total and get one.

That is abstraction. `TotalFor` is a simple idea ("the total for these prices") standing in for a set of details.

## The three parts of an abstraction

| Part | In the car | In the code |
| --- | --- | --- |
| **Interface**: what you use | Pedals and steering wheel | The name `TotalFor`, the prices you give it, and the number you get back |
| **Contract**: what you are promised | "Press the brake and the car slows down" | "Returns the final price, with discount and tax applied" |
| **Implementation**: how it is done | Brake pads, hydraulics, or an electric motor | The lines inside the method |

```mermaid
flowchart LR
    A[Checkout page] --> I
    B[Invoice] --> I
    C[Refund screen] --> I
    I["<b>Interface</b><br/>TotalFor(prices)"] --> D["<b>Implementation</b><br/>discount rule<br/>tax rate<br/>order of steps"]
```

Everything on the left depends only on the box in the middle. The box on the right can change freely, as long as the promise is still kept.

> **"Interface" has two meanings.** In this guide it usually means *the part you use*, as above. C# also has a keyword, `interface`, which is one way to write such a thing down in code. When the keyword is meant, it appears in code style: `interface`.

## Why it is powerful

1. **Less to think about.** You can use `TotalFor` without reading it.
2. **Change stays in one place.** A new tax rate is one edit.
3. **Work can be reused.** Any screen that needs a total can ask for one.
4. **Abstractions stack.** Each one can be built from others. A web app relies on a framework, which relies on an operating system, which relies on hardware. Nobody has to think about all of it at once.

Abstraction also has costs. The second program is longer than the first, and a reader must now look in two places to see everything. A badly chosen abstraction can be worse than none, so this guide covers judgment as well as technique.

## Where to go next

Pages 1 and 2 introduce the ideas the later pages use, so start there if you are new. Page 2 gets harder as it goes, and it tells you where you can stop and come back later.

| Page | What it covers | Level |
| --- | --- | --- |
| [1. How abstraction works](docs/01-How-Abstraction-Works.md) | Contracts, choosing what to leave out, and levels | Beginner |
| [2. Forms of abstraction](docs/02-Forms-of-Abstraction.md) | Six kinds you will meet in code, with an example of each | Beginner, then intermediate |
| [3. Abstraction in practice](docs/03-Abstraction-in-Practice.md) | How files, networks, databases, and tests use it | Intermediate |
| [4. Benefits and costs](docs/04-Benefits-and-Costs.md) | Pros and cons, leaks, speed, and the wrong abstraction | Intermediate |
| [5. Designing good abstractions](docs/05-Designing-Good-Abstractions.md) | When to create one, a worked example, warning signs, a checklist, and practice questions | Intermediate |
| [6. Glossary](docs/06-Glossary.md) | Every key term in one line | Look things up |

**Only have ten minutes?** Read this page, then [pros and cons](docs/04-Benefits-and-Costs.md#pros-and-cons-at-a-glance).

## Reading the C# examples

You don't need to know C# well. These are the symbols most likely to be unfamiliar:

| You see | It means |
| --- | --- |
| `20.00m` | A `decimal`, a number type suited to money. The `m` marks it as one |
| `[1, 2, 3]` | A list of values |
| `$"Hi {name}"` | Text with a value inserted where the braces are |
| `{total:F2}` | Insert the value with two decimal places |
| `static int Twice(int n) => n * 2;` | A short way to write a method that only returns `n * 2` |
| `// text` | A comment. In these examples, comments also show what is printed |

Every C# block is a complete program. To run one, create a console project with `dotnet new console` (.NET 10 or later), replace everything in `Program.cs`, and run `dotnet run`.

## Where the idea came from

*This is background. You can skip it.*

Early programs were written in terms of the machine: its storage locations and its instructions. As programs grew, there were too many details to manage at once, so programmers found ways to name and hide them, first with reusable subroutines and later with high-level languages.

In the 1960s and 1970s, this practice was studied and turned into principles:

- **Ole-Johan Dahl and Kristen Nygaard** introduced classes and objects in the language Simula 67.
- **David Parnas** (1972) argued that each part of a program should hide one design decision that is difficult or likely to change. This is called **information hiding**.
- **Edsger Dijkstra** (1972) pointed out that abstraction isn't about being vague. It creates a new level at which you can be completely precise.
- **Barbara Liskov and Stephen Zilles** (1974) described **abstract data types**: types defined by what you can do with them, not by how they store their data.

[Further reading](docs/05-Designing-Good-Abstractions.md#further-reading) links to several of these papers.
