# Forms of abstraction

[← Abstraction Guide](../README.md) | [Previous: How abstraction works](01-How-Abstraction-Works.md) | [Next: Abstraction in practice →](03-Abstraction-in-Practice.md)

Abstraction isn't one language feature. Methods, classes, and whole services all provide it. They differ in **what they let you ignore**.

| Form | Lets you ignore | Typical C# tool |
| --- | --- | --- |
| [1. Procedural](#1-procedural-the-steps) | The steps of a task | Methods |
| [2. Data](#2-data-how-a-value-is-stored) | How something is stored and kept valid | Classes |
| [3. Polymorphic](#3-polymorphic-which-version-is-running) | Which version of something is running | `interface` |
| [4. Generic](#4-generic-which-type-is-used) | Which type is being used | Type parameters such as `T` |
| [5. Control](#5-control-how-execution-flows) | When and how often code runs | `foreach`, passing code to a method |
| [6. Module and service](#6-module-and-service-a-whole-subsystem) | How a whole subsystem works | Libraries, web APIs |

**New to programming?** Forms 1 to 3 are enough for most of this guide. Forms 4 and 5 use more advanced C#, and you can come back to them later.

## 1. Procedural: the steps

A **procedural abstraction** gives a name to a series of steps. It is the most common form, and often the only one you need.

```csharp
Console.WriteLine(IsLeapYear(2024));   // True
Console.WriteLine(IsLeapYear(1900));   // False

static bool IsLeapYear(int year)
{
    if (year % 400 == 0) return true;
    if (year % 100 == 0) return false;
    return year % 4 == 0;
}
```

The caller asks a question in plain words and doesn't need to remember the rule about centuries.

The parameter matters too. Because `year` can be any value, one method answers the question for *every* year. Replacing a fixed value with a parameter is called **abstraction by parameterization**.

## 2. Data: how a value is stored

A **data abstraction** defines a type by what you can *do* with it, not by how it is stored. The formal name for such a type is an **abstract data type** (ADT). In C#, you usually write one as a class.

```csharp
var account = new BankAccount();
account.Deposit(100);

Console.WriteLine(account.Withdraw(30));    // True
Console.WriteLine(account.Withdraw(500));   // False
Console.WriteLine(account.Balance);         // 70

class BankAccount
{
    public decimal Balance { get; private set; }

    public void Deposit(decimal amount)
    {
        if (amount <= 0) throw new ArgumentException("Amount must be positive");
        Balance += amount;
    }

    public bool Withdraw(decimal amount)
    {
        if (amount <= 0) throw new ArgumentException("Amount must be positive");
        if (amount > Balance) return false;
        Balance -= amount;
        return true;
    }
}
```

`private set` means that anyone can read the balance, but only code inside `BankAccount` can change it. That gives two benefits:

- **The rules can't be skipped.** The balance never goes below zero, because every change passes through `Deposit` or `Withdraw`. A rule that is always true for an object is called an **invariant**.
- **The storage can change.** The class could instead keep a list of every transaction and add them up when asked for `Balance`. Callers wouldn't notice.

Compare this with a plain `decimal balance` variable, where every piece of code that touches it has to remember the rules.

## 3. Polymorphic: which version is running

Sometimes several things can do the same job in different ways. A C# `interface` lists what they can all do, without saying how:

```csharp
IShape[] shapes = [new Circle(1), new Rectangle(2, 3)];

foreach (IShape shape in shapes)
    Console.WriteLine($"{shape.Area():F2}");
// 3.14
// 6.00

interface IShape
{
    double Area();
}

class Circle(double radius) : IShape
{
    public double Area() => Math.PI * radius * radius;
}

class Rectangle(double width, double height) : IShape
{
    public double Area() => width * height;
}
```

Two pieces of syntax to know:

- `class Circle(double radius)` means that you supply a radius when creating a circle: `new Circle(1)`.
- `: IShape` means "this class promises to do everything listed in `IShape`."

The loop never asks which shape it has. It calls `Area()`, and each shape runs its own version. One piece of code working with many types this way is called **polymorphism** ("many forms"). You could add a `Triangle` class without touching the loop.

**The promise is about behavior, too.** A `Square` whose `Area()` returned its *perimeter* would compile, but the loop would print wrong answers. The **Liskov substitution principle** states the rule: anything that stands in for an `IShape` must do what callers of `IShape` were told to expect.

**There is a trade-off.** Adding a new *shape* is easy, but adding a new *operation*, such as `Perimeter()`, usually means editing every shape. This form fits best when you expect new kinds of things more often than new operations.

## 4. Generic: which type is used

*Intermediate. Skip this on a first read if you like.*

Finding the largest number and finding the last word in alphabetical order take the same steps: look at each item, and keep the biggest so far. A **generic** method writes those steps once and leaves the type open:

```csharp
Console.WriteLine(Largest([3, 9, 4]));                   // 9
Console.WriteLine(Largest(["pear", "apple", "plum"]));   // plum

static T Largest<T>(T[] items) where T : IComparable<T>
{
    T best = items[0];
    foreach (T item in items)
        if (item.CompareTo(best) > 0)   // is item bigger than best?
            best = item;
    return best;
}
```

- `T` is a placeholder for a type. In the first call it is `int`, and in the second it is `string`.
- `where T : IComparable<T>` is a **constraint**. It says that `T` can be any type *whose values can be compared with each other*. That is all the method needs, so that is all it asks for.

(The method expects at least one item. An empty array causes an error, which belongs in its contract.)

You have probably used generics already: `List<int>` and `List<string>` share one implementation.

**Polymorphic or generic?** Use polymorphism when each type does the job *differently*, as each shape has its own area formula. Use generics when the steps are the *same* for every type.

## 5. Control: how execution flows

*Intermediate. Skip this on a first read if you like.*

A **control abstraction** hides when, how often, or in what order code runs. `foreach` is one you already use: it visits every item, and you never deal with a counter or an ending condition.

You can write your own by passing code to a method. `Retry` runs whatever you give it and tries again if it times out:

```csharp
int calls = 0;

Retry(3, () =>
{
    calls++;
    if (calls < 3) throw new TimeoutException();   // pretend the network is slow
    Console.WriteLine("Connected");
});
// Attempt 1 failed
// Attempt 2 failed
// Connected

static void Retry(int maxAttempts, Action work)
{
    for (int attempt = 1; attempt <= maxAttempts; attempt++)
    {
        try
        {
            work();
            return;     // it worked, so stop
        }
        catch (TimeoutException)
        {
            Console.WriteLine($"Attempt {attempt} failed");
        }
    }
    throw new TimeoutException("All attempts failed");
}
```

- `() => { ... }` is a **lambda**: a block of code written as a value, so that it can be passed to a method. It doesn't run until someone calls it.
- `Action` is the type of such a block when it takes nothing and returns nothing. `work()` runs it.

The caller says *what* to do, and `Retry` decides *how many times*. A method that takes or returns another method is called a **higher-order function**. (A real version would also wait a little between attempts.)

## 6. Module and service: a whole subsystem

The same idea works at larger scales:

- A **library** offers some public methods and keeps the rest of its code internal.
- A **service** does this over a network. A program sends a request to a payment service without knowing what servers, database, or language it uses. The set of requests a service or library accepts is its **API** (application programming interface).

The more people depend on an interface, the harder it is to change:

```mermaid
flowchart LR
    A["Private method<br/><i>edit one file</i>"] --> B["Internal class<br/><i>edit one project</i>"]
    B --> C["Published library<br/><i>every user must upgrade</i>"]
    C --> D["Public web API<br/><i>callers you may never meet</i>"]
```

A badly named private method takes seconds to fix. A badly designed public API may have to be supported for years. Put your design effort where change is expensive, and don't over-plan where it is cheap.

A network also brings problems that a local call doesn't have. If a payment request gets no reply, did the payment go through? You can't tell from the silence. An interface that hides this possibility makes a promise it can't keep. [Leaky abstractions](04-Benefits-and-Costs.md#leaky-abstractions) covers this problem.

## In short

- Start with a method. Move to a class when data has rules to protect, and to an `interface` when there are several versions of the same job.
- Generics share the same steps across types. Control abstractions hide how code is run.
- The wider an interface is used, the more carefully it should be designed.
