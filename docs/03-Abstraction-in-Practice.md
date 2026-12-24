# Abstraction in practice

[← Abstraction Guide](../README.md) | [Previous: Forms of abstraction](02-Forms-of-Abstraction.md) | [Next: Benefits and costs →](04-Benefits-and-Costs.md)

This page looks at abstractions you probably use every day, often without noticing, and at what makes each one work. The sections stand on their own, so read them in any order.

- [Files: one method, many destinations](#files-one-method-many-destinations)
- [Shared interfaces: fewer connections](#shared-interfaces-fewer-connections)
- [Networks: layers that each solve one problem](#networks-layers-that-each-solve-one-problem)
- [Databases: say what, not how](#databases-say-what-not-how)
- [Application code: a boundary you can test](#application-code-a-boundary-you-can-test)

## Files: one method, many destinations

Suppose you want to print a report on the screen, and also save it to a file. .NET has a type called `TextWriter` that means "anything you can write text to." If the method asks for that, one version handles both:

```csharp
WriteReport(Console.Out);
// Sales report
// Total: 1200

string path = Path.Combine(Path.GetTempPath(), "report.txt");
using (TextWriter file = File.CreateText(path))
{
    WriteReport(file);      // same method, now writing to a file
}
Console.WriteLine($"Saved {File.ReadAllLines(path).Length} lines");   // Saved 2 lines

static void WriteReport(TextWriter output)
{
    output.WriteLine("Sales report");
    output.WriteLine("Total: 1200");
}
```

(`Console.Out` is the screen. `using` closes the file when the block ends.)

`WriteReport` knows what a report says and nothing about where it goes. A `TextWriter` could also send text over a network or collect it in memory.

One level down, .NET has a similar type for raw bytes, called `Stream`. Some streams *wrap* another stream and add something to it. `GZipStream` compresses whatever you write and passes it along, so you can put it in front of a file, a network connection, or anything else that is a `Stream`. Pieces that share an interface can be combined in ways their authors never planned. This is called **composability**.

## Shared interfaces: fewer connections

Suppose 4 programs each need to work with 5 kinds of storage. If each program handles each kind directly, someone has to write 4 × 5 = 20 connections. With one shared interface, each side connects to it once: 4 + 5 = 9.

```mermaid
flowchart LR
    subgraph Programs
        P1[Editor]
        P2[Backup tool]
        P3[Compiler]
        P4[Media player]
    end
    F(["<b>File interface</b><br/>open, read, write, close"])
    subgraph Storage
        S1[SSD]
        S2[USB drive]
        S3[Network share]
        S4[Memory disk]
        S5[Encrypted volume]
    end
    P1 & P2 & P3 & P4 --> F
    F --> S1 & S2 & S3 & S4 & S5
```

In general, with $n$ programs and $m$ kinds of storage, a shared interface turns $n \times m$ connections into $n + m$. In plain words, multiplication becomes addition. The gap widens quickly: 50 programs and 40 kinds of storage would need 2,000 direct connections, but only 90 through a shared interface.

This is a large part of abstraction's power. A new storage device works with every existing program, and a new program works with every existing device. The same pattern appears in:

- **USB**, between devices and computers
- **The Internet Protocol (IP)**, between applications and the many kinds of physical network
- **.NET itself**, between programming languages and processors. C#, F#, and Visual Basic all compile to one shared language, called IL (Intermediate Language), and .NET turns that into instructions for each kind of processor

## Networks: layers that each solve one problem

When a browser loads a page, several layers cooperate. Data travels in small chunks called **packets**. Each layer solves one problem and relies on the layer below for the rest.

Think of mailing a long letter as numbered postcards. The postal service carries each card and may lose one or deliver them out of order. The person receiving them sorts the cards by number and asks for any that are missing. IP is the postal service, and TCP is the numbering and asking again.

```mermaid
flowchart TB
    A["<b>HTTP</b><br/>Requests and responses:<br/>GET /index.html"]
    B["<b>TCP</b><br/>An ordered, reliable stream of bytes"]
    C["<b>IP</b><br/>Moves packets between networks;<br/>they may be lost or reordered"]
    D["<b>Link</b><br/>Wi-Fi or Ethernet:<br/>signals between nearby devices"]
    A --> B --> C --> D
```

The result is that HTTP, the language browsers and web servers speak, can act as if it had a dependable connection, even though the layer that moves the data isn't dependable. **An abstraction can offer more than the layer beneath it does.** (It can't do everything. If the network is down, TCP can only report the failure.)

Because HTTP depends only on what TCP promises, web pages work the same way over a cable or Wi-Fi. Nobody had to write a Wi-Fi version of the web.

## Databases: say what, not how

SQL is the language most databases use for questions, or **queries**. It is **declarative**: you describe the result you want, not the steps to get it. This query asks for the names of all customers in Oslo, in alphabetical order:

```sql
SELECT name
FROM customers
WHERE city = 'Oslo'
ORDER BY name;
```

Nothing here says *how* to find them. The database could read every row, or it could use an **index**, which works like the index of a book: a sorted list that points straight to the right place. A part of the database called the **query optimizer** estimates which is faster and picks a plan. In simplified form:

```mermaid
flowchart LR
    Q["Query<br/><i>what you want</i>"] --> O{Query optimizer}
    O -->|"small table"| S["Scan every row"]
    O -->|"large table with an index on city"| I["Look up 'Oslo' in the index"]
    S --> R[Same rows]
    I --> R
```

If someone adds an index next year, the query may get faster without a single edit. That is possible *because* the query never said how. The less a caller specifies, the more freedom the implementation has to improve.

## Application code: a boundary you can test

Your own programs depend on things you don't control, such as a payment company. How do you test what happens when a card is declined, without a real card?

Put an `interface` between your code and the payment company. Your code uses the `interface`, and you can plug in either the real thing or a stand-in made for testing:

```csharp
var gateway = new FakeGateway(approve: false);
var checkout = new Checkout(gateway);

Console.WriteLine(checkout.Pay(25.00m));    // Card declined. Please try another card.
Console.WriteLine(gateway.LastAmount);      // 25.00

interface IPaymentGateway
{
    /// <summary>Attempts one charge. Returns true if it was approved.</summary>
    bool Charge(decimal amount);
}

// A checkout is given a gateway when it is created.
class Checkout(IPaymentGateway gateway)
{
    public string Pay(decimal amount) =>
        gateway.Charge(amount)
            ? "Thank you for your order."                   // if true
            : "Card declined. Please try another card.";    // if false
}

// A stand-in for tests: it gives whatever answer you choose.
// The real version would contact the payment company.
class FakeGateway(bool approve) : IPaymentGateway
{
    public decimal LastAmount { get; private set; }

    public bool Charge(decimal amount)
    {
        LastAmount = amount;
        return approve;
    }
}
```

```mermaid
flowchart LR
    C[Checkout] -->|depends on| I(["IPaymentGateway"])
    R["Real gateway<br/><i>production</i>"] -.->|implements| I
    F["FakeGateway<br/><i>tests</i>"] -.->|implements| I
```

Look at the arrow directions. `Checkout` and the real gateway both point at the `interface`, and neither points at the other. Two terms describe this:

- **Dependency inversion** is the design: both sides depend on an abstraction, not on each other.
- **Dependency injection** is the technique: `Checkout` is *given* a gateway (`new Checkout(gateway)`) instead of creating one itself. That is what makes the swap possible.

The benefits are concrete:

- You can test a declined card without a network or a real card.
- Changing payment providers means writing one new class.
- `Checkout` contains only checkout rules.

The `interface` is also written in *your* terms. It says `Charge(amount)`, not `CreateProviderSessionV2(...)`. If the provider's vocabulary appears in the interface, your code still depends on that provider.

## What these examples share

| Quality | Where you saw it |
| --- | --- |
| A small interface over a lot of behavior | `TextWriter`, files, SQL |
| A contract that stays stable while the insides change | HTTP over different networks, SQL plans |
| Many users, many providers, or both | Files, USB, IP |
| Named in the caller's terms | `IPaymentGateway` |

[Designing good abstractions](05-Designing-Good-Abstractions.md) turns these qualities into steps you can follow.
