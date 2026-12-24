# Designing good abstractions

[← Abstraction Guide](../README.md) | [Previous: Benefits and costs](04-Benefits-and-Costs.md) | [Next: Glossary →](06-Glossary.md)

Good abstractions are usually *discovered* in working code, not invented in advance. This page covers when to create one, how to shape it, and how to tell whether it is working.

- [When to abstract](#when-to-abstract)
- [Principles for shaping one](#principles-for-shaping-one)
- [Worked example: finding the abstraction](#worked-example-finding-the-abstraction)
- [Warning signs](#warning-signs)
- [Review checklist](#review-checklist)
- [Practice](#practice)
- [Further reading](#further-reading)

## When to abstract

Two things justify an abstraction: it hides something worth hiding, or it removes real repetition. Either way, you must be able to say what it is.

```mermaid
flowchart TD
    A[You are thinking about adding an abstraction] --> C{"Does it hide something hard,<br/>or likely to change?"}
    C -->|No| D{"Is the same idea repeated<br/>about three times?"}
    D -->|No| W["Wait. Plain code is fine"]
    C -->|Yes| E{"Can you describe it<br/>in a sentence or two?"}
    D -->|Yes| E
    E -->|No| W2["Wait. You don't understand it yet"]
    E -->|Yes| G[Create the abstraction]
```

**Is it really the same idea?** Code can look alike by coincidence. Ask: *if one copy changes, must the other always change too?* Suppose an order can hold at most 20 items, and a password must be at most 20 characters. Both checks compare something with 20, but they are unrelated facts. Sharing one `MaxSize` value would mean that changing the order limit also changes the password rule. The problem to fix is duplicated *knowledge*, not text that happens to match.

**Why about three uses?** This guideline is called the **rule of three**. One example shows you nothing about what varies. Two can agree by coincidence. By the third, you can usually see which parts stay the same and which differ. It is a rule of thumb, so skip it when the hidden part is clearly hard or likely to change.

## Principles for shaping one

### Hide the decisions most likely to change

This is David Parnas's advice: start from the decisions that are difficult or likely to change, such as the file format, the payment company, or the way data is stored. Give each one a single home. If a change would require editing many files, that decision isn't hidden yet.

### Prefer deep over shallow

John Ousterhout suggests comparing how much callers must *learn* with how much they *get*. He calls a method, class, or library **deep** if a small interface gives access to a lot, and **shallow** if using it is almost as complicated as doing the work yourself.

| | Deep | Shallow |
| --- | --- | --- |
| Interface | Small | Large compared with what it does |
| Hides | A lot | Very little |
| Example | `File.ReadAllText(path)`: opening, buffering, decoding, closing | `AddToList(list, item)`, which only calls `list.Add(item)` |

Many tiny classes aren't automatically cleaner. If each one is shallow, the complexity has only moved into the connections between them.

### Start from the caller

Write the line you *wish* you could write, such as `reminders.Send(patient, appointment)`, then make it work. This keeps the interface in the caller's terms. If you start from the implementation, its details tend to show up in the interface.

### Name it for what, not how

`SaveOrder` survives a change of storage. `WriteOrderToSqlTable` doesn't. If the best name you can find is `Manager`, `Helper`, or `Processor`, or it needs an "and," the idea may not be clear yet.

### Make the contract complete and small

State what goes in, what comes out, what can fail, and any cost that would surprise a caller. Then remove anything callers don't need. You can usually add something later without breaking existing callers. Removing something they already use breaks them. (Adding to an `interface` is the exception: every class that implements it usually has to change, which is another reason to keep it small.)

## Worked example: finding the abstraction

This example follows one feature as it grows, to show *when* the abstraction becomes worth it.

### Step 1: one case, no abstraction

An app sends an email when an order ships. (`Console.WriteLine` stands in for really sending it.)

```csharp
OrderShipped("ada@example.com", 1001);
// EMAIL to ada@example.com: Order 1001 has shipped

static void OrderShipped(string email, int orderId) =>
    Console.WriteLine($"EMAIL to {email}: Order {orderId} has shipped");
```

Adding an `interface` now would be a guess. There is only one way to notify, and nothing yet shows what will vary.

### Step 2: three cases, and a pattern appears

Text messages are added, followed by push notifications:

```csharp
OrderShipped("email", "ada@example.com", 1001);
OrderShipped("sms", "555-0100", 1001);
OrderShipped("push", "device-7", 1001);
// EMAIL to ada@example.com: Order 1001 has shipped
// SMS to 555-0100: Order 1001 has shipped
// PUSH to device-7: Order 1001 has shipped

static void OrderShipped(string kind, string address, int orderId)
{
    if (kind == "email")
        Console.WriteLine($"EMAIL to {address}: Order {orderId} has shipped");
    else if (kind == "sms")
        Console.WriteLine($"SMS to {address}: Order {orderId} has shipped");
    else if (kind == "push")
        Console.WriteLine($"PUSH to {address}: Order {orderId} has shipped");
}
```

Every new channel makes this method longer, and nothing stops someone from passing `"sms"` with an email address. With three real cases, we can compare them:

| Stays the same | Varies |
| --- | --- |
| The message: "Order 1001 has shipped" | How the message is delivered |
| The moment it is sent | What an address looks like |

### Step 3: name the part that varies

The varying part is one idea: *a way to deliver a message to someone*. We can say it in a sentence, so it is ready to become an `interface`:

```csharp
INotifier[] notifiers =
[
    new EmailNotifier("ada@example.com"),
    new SmsNotifier("555-0100"),
    new PushNotifier("device-7"),
];

OrderShipped(1001, notifiers);
// EMAIL to ada@example.com: Order 1001 has shipped
// SMS to 555-0100: Order 1001 has shipped
// PUSH to device-7: Order 1001 has shipped

static void OrderShipped(int orderId, IEnumerable<INotifier> notifiers)
{
    foreach (INotifier notifier in notifiers)
        notifier.Send($"Order {orderId} has shipped");
}

/// <summary>Delivers a short text message to one recipient.</summary>
interface INotifier
{
    void Send(string message);
}

class EmailNotifier(string address) : INotifier
{
    public void Send(string message) => Console.WriteLine($"EMAIL to {address}: {message}");
}

class SmsNotifier(string phone) : INotifier
{
    public void Send(string message) => Console.WriteLine($"SMS to {phone}: {message}");
}

class PushNotifier(string deviceId) : INotifier
{
    public void Send(string message) => Console.WriteLine($"PUSH to {deviceId}: {message}");
}
```

### What was gained, and what it cost

What improved:

- `OrderShipped` no longer knows how any message is delivered.
- Each address is paired with its channel once, when the notifier is created. After that, no code can mix them up.
- A new channel means one new class and one new line where the notifiers are created. `OrderShipped` stays the same.

What it cost: one `interface`, three classes, and an extra step when reading the code. With one channel, that wouldn't be worth it. With three, it probably is.

**Where might it leak?** Text messages have length limits, and emails have subject lines. The contract says "short text message," which covers the first. If subjects become important, `Send(string message)` may no longer be the right shape. Changing it then is normal, because an abstraction reflects what you know so far.

## Warning signs

| Sign | Likely problem | Try |
| --- | --- | --- |
| Callers must read the implementation to use it safely | Incomplete contract or a leak | Document it, or redesign the interface |
| Boolean flags keep appearing | Several ideas forced into one | Split it into separate methods |
| Methods that only forward calls | A shallow layer | Remove the layer |
| One small change touches many layers | The boundary is in the wrong place | Move the decision into one module |
| An interface with one implementation and no testing need | A guess about the future | Use the class directly |
| Callers check the concrete type (`if (shape is Circle)`) | The interface is missing something | Move that behavior behind the interface |
| Vague names: `DataManager`, `CommonUtils` | No clear idea behind it | Name the idea, or split it up |

## Review checklist

Use this when you add an abstraction or review someone else's:

- [ ] What can callers **stop knowing** because this exists?
- [ ] Can its contract be stated in a sentence or two?
- [ ] Is it named for **what** it does, in the caller's terms?
- [ ] Is the interface much simpler than what it hides?
- [ ] Do the cases it unifies really change together?
- [ ] Are failures and surprising costs visible to callers?
- [ ] Could you replace the implementation without changing any caller?
- [ ] Would the code be worse if you deleted it?

If the last answer is no, delete it.

## Practice

Try each question before opening the answer.

**1.** A class has ten private fields, each with a public getter and setter. Is it a good abstraction?

<details>
<summary>Answer</summary>

No. The fields are encapsulated, but callers still need to know all ten values and how they relate. A better design offers operations that mean something, such as `Reschedule(date)` instead of separate setters for the date, status, and reminder.

</details>

**2.** Two methods in different parts of a system both check that a string is at most 50 characters. One checks a product name, the other a city. Should they share a constant?

<details>
<summary>Answer</summary>

Probably not a shared *constant*. The limits match by coincidence, and either one could change alone. A small helper such as `RequireMaxLength(text, max)` could still be shared, because checking a length *is* one idea. The value 50 isn't.

</details>

**3.** A teammate wants to wrap your logging library in an `ILoggerWrapper` with the same methods, "in case we switch libraries." What would you ask?

<details>
<summary>Answer</summary>

Ask how likely a switch is, and what callers could stop knowing. A wrapper with identical methods copies the library's design, so a library with a different design may not fit behind it. It could be worthwhile if it exposes a smaller interface in your own terms, or adds something such as removing personal data from every message.

</details>

**4.** A class offers `weather.Today`, which looks like a stored value but contacts a web service every time it is read. What is wrong, and how would you fix it?

<details>
<summary>Answer</summary>

It hides a cost and a possible failure. `weather.Today` looks like a quick read, but it can be slow or fail with a network error. A method such as `GetTodayAsync()` is more honest: `Get` says that work happens, and the `Async` ending is the C# convention for work you may have to wait for. Its documentation should say what happens when the service is unavailable.

</details>

## Further reading

| Source | Why read it |
| --- | --- |
| David Parnas, [On the Criteria To Be Used in Decomposing Systems into Modules](https://www.cse.sc.edu/~mgv/csce590f20/ParnasCriteria.pdf) (1972) | The origin of information hiding. Short and still practical |
| Edsger Dijkstra, [The Humble Programmer](https://www.cs.utexas.edu/~EWD/transcriptions/EWD03xx/EWD340.html) (1972) | Why abstraction is the main tool for managing complexity |
| Barbara Liskov and Stephen Zilles, [Programming with Abstract Data Types](https://doi.org/10.1145/800233.807045) (1974) | An early, influential paper on abstract data types |
| Joel Spolsky, [The Law of Leaky Abstractions](https://www.joelonsoftware.com/2002/11/11/the-law-of-leaky-abstractions/) (2002) | An easy, entertaining read on where abstractions fail |
| Sandi Metz, [The Wrong Abstraction](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction) (2016) | How shared code goes bad, and how to recover |
| John Ousterhout, *A Philosophy of Software Design* | A short book on deep modules and reducing complexity |
