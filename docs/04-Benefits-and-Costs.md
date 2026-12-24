# Benefits and costs

[← Abstraction Guide](../README.md) | [Previous: Abstraction in practice](03-Abstraction-in-Practice.md) | [Next: Designing good abstractions →](05-Designing-Good-Abstractions.md)

Every abstraction is a trade. You pay with a new concept, a new layer, and some lost control. In return, callers have less to know.

- [Pros and cons at a glance](#pros-and-cons-at-a-glance)
- [Leaky abstractions](#leaky-abstractions)
- [Performance costs](#performance-costs)
- [The wrong abstraction](#the-wrong-abstraction)
- [Weighing the trade](#weighing-the-trade)

## Pros and cons at a glance

| Pros | Why |
| --- | --- |
| **Less to think about** | Callers learn the interface, not the implementation |
| **Change stays contained** | A hidden decision can change without breaking callers |
| **Reuse** | One solution serves many callers |
| **Easier testing** | A slow or costly part can be replaced with a stand-in |
| **Parallel work** | Once a contract is agreed, teams can build each side separately |
| **A shared vocabulary** | "Queue" or "stream" says a lot in one word |

| Cons | Why |
| --- | --- |
| **More to learn** | Each abstraction adds a name, a contract, and a place to look |
| **Harder tracing** | Following a call through many layers takes time, especially while debugging |
| **Hidden costs** | An innocent-looking call may be slow or do a lot of work |
| **Less control** | Features the interface leaves out are hard or impossible to reach |
| **Leaks** | Hidden details still show through when something goes wrong |
| **Lock-in to a bad idea** | A wrong abstraction with many callers is hard to remove |

Several of these are the same property seen from two sides. Hiding a detail is a benefit until you need that detail. The rest of this page looks at the costs, because they are the harder part to judge.

## Leaky abstractions

A **leaky abstraction** forces callers to deal with details it was supposed to hide. Joel Spolsky popularized the term in 2002 with his **Law of Leaky Abstractions**, which says that all non-trivial abstractions leak to some degree.

### A small leak

The `double` type lets you treat numbers with decimals as ordinary numbers. Mostly, that works:

```csharp
Console.WriteLine(0.5 + 0.25 == 0.75);   // True
Console.WriteLine(0.1 + 0.2 == 0.3);     // False
```

The second line is false because a `double` stores numbers in binary, and 0.1 has no exact binary form, just as 1/3 has no exact decimal form (0.333...). The stored values are very slightly off. Normally you never see this, but here the hidden storage format shows through. That is why the money examples in this guide use `decimal`, which stores values like 0.1 exactly.

### A leak in cost

*This example uses more advanced C#.*

Some leaks give the right answer but cost more than you expect. In C#, `IEnumerable<int>` means "a sequence of numbers you can loop over." It hides where the numbers come from:

```csharp
int reads = 0;

IEnumerable<int> prices = LoadPrices();
Console.WriteLine(prices.Count());   // 3
Console.WriteLine(prices.Sum());     // 30
Console.WriteLine(reads);            // 6

IEnumerable<int> LoadPrices()
{
    foreach (int price in new[] { 5, 10, 15 })
    {
        reads++;                     // imagine a slow database read here
        yield return price;          // hand over one value, then pause
    }
}
```

There are three prices but six reads. A method that uses `yield return` doesn't run when you call it. It runs each time something loops over the result, which is called **deferred execution**. Step by step:

| Line | What happens | Total reads |
| --- | --- | --- |
| `prices = LoadPrices()` | Nothing runs yet | 0 |
| `prices.Count()` | Loops over all three values | 3 |
| `prices.Sum()` | Loops over all three *again* | 6 |

Both answers are correct, but the work was done twice. The fix is `LoadPrices().ToList()`, which reads everything once and keeps it. You would only think to do that if you knew what was happening underneath, and that is the leak.

### Other leaks you may meet

| Abstraction | What it hides | How it leaks |
| --- | --- | --- |
| TCP connection | Lost and reordered packets | If the network is down, you still get delays and errors |
| SQL query | How rows are found | The same query can be fast or very slow, depending on indexes |
| Object-relational mapper (ORM), a library that lets you use database rows as objects | The queries it sends | Looping over 100 orders and reading each one's customer can send 101 queries: one for the orders, then one per order (the **N+1 problem**) |
| Remote call that looks local | The network | Timeouts, and not knowing whether the work was done |
| Garbage collection, which frees unused memory for you | When memory is freed | Brief pauses, and memory that stays in use because something still refers to it |

### What to do about leaks

- **As a user,** learn one level below the one you work at. You don't need it every day, but you will need it when something breaks.
- **As a designer,** don't pretend a leak isn't there. Document costs and failures, and make them visible. A name like `DownloadReportAsync` tells the caller more than a **property** (something read like a stored value, such as `page.Report`) that secretly uses the network.
- **Offer an escape hatch** where callers may need one, meaning a supported way to reach the lower level. Many ORMs let you write raw SQL for this reason.

Leaks don't make abstraction pointless. TCP leaks, and nearly everyone is still better off using it than handling lost packets by hand.

## Performance costs

Abstraction can cost time in two ways, and they differ greatly in size.

**The mechanism itself** is usually cheap. Calling a method through an `interface` adds a small lookup to find the right version, and .NET can sometimes remove even that. It matters mainly in code that runs millions of times in a loop.

**The work you can't see** is usually the bigger problem: a property that queries a database, a sequence evaluated twice, or a chain of helpers that each copy the same list.

Some abstractions cost nothing when the program runs. For example, the compiler replaces a C# `const` name with its value. Others make programs *faster*, as when a query optimizer finds a better plan than you would have written.

So don't avoid abstraction out of fear that it is slow. Write clear code, **measure**, and open up only the abstractions that turn out to matter.

## The wrong abstraction

Two pieces of code look alike, so someone merges them into one method. Later, one caller needs something slightly different, so a **flag** (a true-or-false parameter) is added. Then another. You end up here, and you don't need to follow every line, because the difficulty is the point:

```csharp
Console.WriteLine(Notice("Ada", isInvoice: false, isUrgent: true, skipGreeting: false));
// Hi Ada, URGENT: your order has shipped.
Console.WriteLine(Notice("Grace", isInvoice: true, isUrgent: false, skipGreeting: true));
// Invoice for Grace is ready.

static string Notice(string name, bool isInvoice, bool isUrgent, bool skipGreeting)
{
    string text = skipGreeting ? "" : $"Hi {name}, ";
    if (isUrgent && !isInvoice) text += "URGENT: ";
    text += isInvoice
        ? (skipGreeting ? $"Invoice for {name} is ready." : "your invoice is ready.")
        : "your order has shipped.";
    return text;
}
```

Each flag was reasonable on its own. Together, three flags give 2 × 2 × 2 = 8 combinations, of which only a few are ever used. Every caller must understand options meant for other callers, and any edit risks breaking all of them.

Separate methods are shorter and clearer:

```csharp
Console.WriteLine(UrgentShippingNotice("Ada"));   // Hi Ada, URGENT: your order has shipped.
Console.WriteLine(InvoiceNotice("Grace"));        // Invoice for Grace is ready.

static string UrgentShippingNotice(string name) =>
    $"Hi {name}, URGENT: your order has shipped.";

static string InvoiceNotice(string name) =>
    $"Invoice for {name} is ready.";
```

The two messages only *looked* alike. They were never the same idea. Sandi Metz's well-known advice is that duplication is far cheaper than the wrong abstraction. Duplication has a real cost, since a fix made in one copy can be forgotten in another. But each copy can be understood and changed on its own. A wrong abstraction ties unrelated things together, and every new caller makes it harder to undo.

**To back out of one:**

1. Copy the shared code back into each caller.
2. In each copy, delete the branches that caller never uses.
3. Look at what remains. If a real common idea shows up, extract *that*.

Removing an abstraction this way isn't a failure. You know more now than when it was written.

## Weighing the trade

| Abstraction tends to pay off when | It tends to cost more than it gives when |
| --- | --- |
| Several callers need the same idea | There is one caller and no sign of a second |
| The hidden part is complex or likely to change | The hidden part is a line or two |
| You understand the problem well | You are still finding out what the problem is |
| The contract can be stated in a sentence or two | The contract needs many exceptions and flags |
| The boundary is slow, costly, or outside your control | The code is internal and already easy to test |

Treat these as signals, not rules. A single caller can still justify an abstraction if it hides something hard, such as a payment provider.

## In short

- Hiding details is both the main benefit and the main cost.
- All but the simplest abstractions leak. Learn one level below where you work.
- Hidden *work* usually costs more time than the abstraction itself. Measure before worrying.
- If flags keep piling up, the code may be two ideas forced into one. Split it.
