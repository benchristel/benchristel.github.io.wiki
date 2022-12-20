The _enneagram_ is a 9-cell grid (3x3 cells) that I use to categorize code. It helps me think about the [[Architecture]] of my programs.

|     | [[Procedure]] | [[Object]] | [[Function]] |
| --- | ----------- | ------- | ------------ |
| app and UX specific |   |   |   |
| domain specific |   |
| domain agnostic |  |

In general, you want to push your code toward the bottom right of the enneagram. Code that's closer to the bottom right is easier to maintain, understand, and test, while code that's closer to the top left is harder to deal with and less likely to be [[Stable]].

## The types of code

_Domain agnostic_ code takes the form of "library" or "general-purpose" code that could be reused in many different applications from many different domains. Domain-agnostic code usually operates on abstract data types like strings, maps, and arrays, which aren't specific to any application domain. For example, a `reverse(array)` function is domain-agnostic. Domain-agnostic [[Procedure]]s may involve common infrastructural concepts like files and HTTP. A `readStringFromFile` procedure is domain-agnostic, as is `sendHttpRequest`.

You can think of domain-agnostic code as augmenting your programming language to make it more expressive.

While domain-agnostic code is portable between many different projects, it usually makes certain architectural assumptions that prevent it from being used in _every_ imaginable project. For example, a domain-agnostic functional programming library like Ramda assumes that at least part of your program will be structured around functional transformations of immutable data. In a program that violates that assumption—like an object-oriented simulation—Ramda would be of little use.

_Domain specific_ code knows about concepts in your application domain. If you're writing an e-commerce application, it might know about products, orders, shopping carts, and payment methods. If you're writing a linguistics application, it might know about lexemes, affixes, and phrases. If you're writing a music production application, it might know about notes, instruments, time signatures, and samples.

Domain specific code *doesn't* know about your application's user experience, or how your app is delivered to users. For example, the same domain-specific code could be reused in a web app, a mobile app, a REST API server, and a CLI tool.

*App and UX specific* code is everything else. It knows about the platform your app runs on, and about the domain code. REST controllers, GraphQL resolvers, and other "entrypoint" code falls into this category.


