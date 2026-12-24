# How abstraction works

[← Abstraction Guide](../README.md) | [Next: Forms of abstraction →](02-Forms-of-Abstraction.md)

Every abstraction separates **what** something does from **how** it does it. This page explains that split, then shows how abstractions stack on top of each other.

- [What versus how](#what-versus-how)
- [The contract is more than the code shows](#the-contract-is-more-than-the-code-shows)
- [Choosing what to leave out](#choosing-what-to-leave-out)
- [Levels of abstraction](#levels-of-abstraction)
- [Abstraction and its neighbors](#abstraction-and-its-neighbors)

## What versus how

Here is a method that adds up the whole numbers from 1 to `n`. The line that uses it is the **caller**, a word this guide uses often:

```csharp
Console.WriteLine(SumTo(100));   // 5050

static long SumTo(int n)
{
    long total = 0;
    for (int i = 1; i <= n; i++)
        total += i;
    return total;
}
```

There is also a formula for this sum: multiply `n` by `n + 1`, then halve the result. We can swap it in:

```csharp
Console.WriteLine(SumTo(100));   // 5050

static long SumTo(int n)
{
    return (long)n * (n + 1) / 2;
}
```

The *how* is completely different. The first version loops 100 times, and the second doesn't loop at all. The *what* is the same, so the caller didn't change by a single character.

Swapping one implementation for another that keeps the same promises is called **substitution**. It is the main reason to separate what from how: the inside can get faster, simpler, or more correct while everything that uses it stays as it is.

## The contract is more than the code shows

Are the two versions of `SumTo` *really* the same? Try a negative number:

| Call | Loop version | Formula version |
| --- | --- | --- |
| `SumTo(100)` | 5050 | 5050 |
| `SumTo(1)` | 1 | 1 |
| `SumTo(-5)` | **0** | **10** |

They disagree, and neither is clearly wrong, because nobody said what should happen for negative numbers. If a caller relied on getting 0, the "harmless" swap just broke it.

The first line of the method, `static long SumTo(int n)`, is its **signature**: its name, inputs, and output type. The compiler checks the signature. It can't check the rest of the promise, so that part has to be written down:

> `SumTo(n)` returns the sum of 1 through `n`. `n` must be 0 or greater. Otherwise, it throws an error.

Now there is one right answer for every input, and both versions need a check to keep the promise. The full promise, meaning the signature *plus* the behavior callers can rely on, is the **contract**.

A useful contract answers:

- What do I give it, and what do I get back?
- Which inputs aren't allowed, and what happens if I use one?
- What can go wrong?
- Is anything about it surprisingly slow or costly?

Put these answers in names, comments, and tests.

## Choosing what to leave out

An abstraction is always made *for a purpose*. A subway map leaves out streets and true distances because riders need only lines, stops, and transfers. The same map would be useless for walking. It isn't a bad map, just one drawn for a different question.

In the same way, one customer looks different to different parts of a program:

| Part of the program | Keeps | Leaves out |
| --- | --- | --- |
| Billing | Name, payment method, balance | Delivery notes, past support tickets |
| Shipping | Name, address, delivery notes | Balance, payment method |
| Support | Name, contact details, past tickets | Payment method, delivery notes |

So "is this a good abstraction?" can't be answered until you ask "for whom, and to do what?" One giant `Customer` that tries to serve all three keeps everything and simplifies nothing.

**Leaving things out isn't the same as being vague.** A subway map says nothing about streets, but it is exact about which lines meet at which stations. A good abstraction says less, and what it does say is precise.

## Levels of abstraction

Abstractions are built from other abstractions. Each **level** (or **layer**) uses the one below it and offers something simpler to the one above. Here is one action, saving an order, at five levels:

```mermaid
flowchart TB
    L1["<b>Business</b><br/>Place the customer's order"]
    L2["<b>Application code</b><br/>orders.Save(order)"]
    L3["<b>Database</b><br/>INSERT INTO orders ..."]
    L4["<b>Operating system</b><br/>Write these bytes to this file"]
    L5["<b>Hardware</b><br/>Store charge in these memory cells"]
    L1 -->|how?| L2 -->|how?| L3 -->|how?| L4 -->|how?| L5
    L5 -.->|why?| L4 -.->|why?| L3 -.->|why?| L2 -.->|why?| L1
```

Going down answers **how**. Going up answers **why**.

You will hear code called **high-level** (close to the goal) or **low-level** (close to the machine). The terms are relative. A database command is low-level to someone designing a checkout page, and high-level to someone building a disk drive.

### Keep each method at one level

Code is easier to read when a method doesn't jump between levels. This one mixes a business action with the details of building text and writing to a file:

```csharp
PlaceOrder("Ada", 42.50m);   // Thank you, Ada!

static void PlaceOrder(string customer, decimal amount)
{
    if (customer == "" || amount <= 0)
        throw new ArgumentException("Invalid order");

    string folder = Path.GetTempPath();
    string file = Path.Combine(folder, "orders.txt");
    string line = $"{customer}: {amount:F2}\n";
    File.AppendAllText(file, line);

    Console.WriteLine($"Thank you, {customer}!");
}
```

Here, `PlaceOrder` reads as three steps, and each step keeps its own details:

```csharp
PlaceOrder("Ada", 42.50m);   // Thank you, Ada!

static void PlaceOrder(string customer, decimal amount)
{
    CheckOrder(customer, amount);
    SaveOrder(customer, amount);
    ThankCustomer(customer);
}

static void CheckOrder(string customer, decimal amount)
{
    if (customer == "" || amount <= 0)
        throw new ArgumentException("Invalid order");
}

static void SaveOrder(string customer, decimal amount)
{
    string file = Path.Combine(Path.GetTempPath(), "orders.txt");
    File.AppendAllText(file, $"{customer}: {amount:F2}\n");
}

static void ThankCustomer(string customer)
{
    Console.WriteLine($"Thank you, {customer}!");
}
```

You can now read only as deep as you need. To learn what happens when an order is placed, read three lines. To change the file format, open `SaveOrder`.

For a program this small, either version is fine. The difference matters when each step grows to 20 or 50 lines.

## Abstraction and its neighbors

Several terms are often used as if they meant the same thing. They are related, but different:

| Term | What it means | Everyday example |
| --- | --- | --- |
| **Abstraction** | Showing only what matters for a purpose | A car's controls |
| **Information hiding** | Deciding which design choices to keep secret, so they can change | Not telling drivers which brake supplier is used |
| **Encapsulation** | Keeping data together with the code that works on it, and blocking direct access | The engine sits under a closed hood |
| **Generalization** | Making one thing cover many cases | One charging plug that fits many car models |
| **Indirection** | Reaching something through an extra step | A pedal that moves a cable that moves the brake |

The last one causes the most trouble, because an extra step can *look* like an abstraction. Suppose someone adds this method:

`static void WriteLine(string text) => Console.WriteLine(text);`

It adds a step and hides nothing. You still have to know exactly what you knew before. Abstraction usually *uses* indirection, but indirection alone doesn't make anything simpler.

A quick test: **what can the caller stop knowing?** If the answer is "nothing," it isn't working as an abstraction.

## In short

- An abstraction separates **what** from **how**, so the how can change.
- The **contract** is everything callers can rely on, including behavior the compiler can't check.
- What to leave out depends on the **purpose**.
- Abstractions stack in **levels**. Keep each method at one level.
