# Glossary

[← Abstraction Guide](../README.md) | [Previous: Designing good abstractions](05-Designing-Good-Abstractions.md)

| Term | Meaning | Explained in |
| --- | --- | --- |
| **Abstract data type (ADT)** | A type defined by what you can do with it, not by how it is stored | [Forms](02-Forms-of-Abstraction.md#2-data-how-a-value-is-stored) |
| **Abstraction** | Focusing on what matters for a purpose and leaving out the rest | [Guide](../README.md) |
| **API** | The set of operations a library or service offers to other programs | [Forms](02-Forms-of-Abstraction.md#6-module-and-service-a-whole-subsystem) |
| **Caller** | Code that uses a method, class, or service | [How it works](01-How-Abstraction-Works.md#what-versus-how) |
| **Composability** | Being able to combine pieces in ways their authors didn't plan | [In practice](03-Abstraction-in-Practice.md#files-one-method-many-destinations) |
| **Contract** | Everything callers can rely on: the signature plus the promised behavior | [How it works](01-How-Abstraction-Works.md#the-contract-is-more-than-the-code-shows) |
| **Declarative** | Describing the result you want instead of the steps to get it | [In practice](03-Abstraction-in-Practice.md#databases-say-what-not-how) |
| **Deep module** | A small interface with a lot of useful behavior behind it | [Designing](05-Designing-Good-Abstractions.md#prefer-deep-over-shallow) |
| **Dependency injection** | Giving an object the things it needs instead of having it create them | [In practice](03-Abstraction-in-Practice.md#application-code-a-boundary-you-can-test) |
| **Dependency inversion** | Making both sides depend on an abstraction instead of on each other | [In practice](03-Abstraction-in-Practice.md#application-code-a-boundary-you-can-test) |
| **Encapsulation** | Keeping data with the code that works on it, and blocking direct access | [How it works](01-How-Abstraction-Works.md#abstraction-and-its-neighbors) |
| **Generic** | Written once for many types, with the type left open | [Forms](02-Forms-of-Abstraction.md#4-generic-which-type-is-used) |
| **Higher-order function** | A method that takes or returns another method | [Forms](02-Forms-of-Abstraction.md#5-control-how-execution-flows) |
| **Implementation** | How a promise is kept: the code behind the interface | [Guide](../README.md#the-three-parts-of-an-abstraction) |
| **Indirection** | Reaching something through an extra step | [How it works](01-How-Abstraction-Works.md#abstraction-and-its-neighbors) |
| **Information hiding** | Keeping a design decision secret so that it can change | [How it works](01-How-Abstraction-Works.md#abstraction-and-its-neighbors) |
| **Interface** | The part you use. In C#, `interface` is also a keyword for writing one down | [Guide](../README.md#the-three-parts-of-an-abstraction) |
| **Invariant** | A rule that is always true for an object | [Forms](02-Forms-of-Abstraction.md#2-data-how-a-value-is-stored) |
| **Leaky abstraction** | One that makes you deal with details it was meant to hide | [Costs](04-Benefits-and-Costs.md#leaky-abstractions) |
| **Level (layer)** | A set of abstractions built on simpler ones below | [How it works](01-How-Abstraction-Works.md#levels-of-abstraction) |
| **Liskov substitution principle** | A stand-in must behave the way callers were told to expect | [Forms](02-Forms-of-Abstraction.md#3-polymorphic-which-version-is-running) |
| **Polymorphism** | One piece of code working with many types, each doing the job its own way | [Forms](02-Forms-of-Abstraction.md#3-polymorphic-which-version-is-running) |
| **Rule of three** | Wait for about three real uses before sharing code | [Designing](05-Designing-Good-Abstractions.md#when-to-abstract) |
| **Signature** | A method's name, inputs, and output type | [How it works](01-How-Abstraction-Works.md#the-contract-is-more-than-the-code-shows) |
| **Substitution** | Swapping one implementation for another that keeps the same contract | [How it works](01-How-Abstraction-Works.md#what-versus-how) |
