# Learning to Love Tests and Types

## The trouble with testing

Most programmers I've talked to believe it's a good idea to write automated tests for all their code. There's a problem, though. Testing sucks!

Let's count the ways:

- Flaky tests
- Slow tests
- Changing the code causes tons of tests to fail
- Hard-to-write tests
- Hard-to-read tests
- Mock boilerplate
- Tautological tests
- Cryptic failure messages
- Hard-to-use testing tools

...and to top it all off:

- Bugs escape to production anyway!

The good news is that all of these problems are avoidable. Simply put, this book shows you a way to test your software that doesn't suck.

## Static types: problem or solution?

My impression is that many programmers feel the same way about **static types** as they do about tests. That is: static types are a sometimes-necessary evil. Sure, they help us write more "correct" code, but they also force us to write a lot of boilerplate in the process. In optionally-typed languages like JavaScript/TypeScript, it's easy to crank out a feature in a couple of hours—only to discover that we've introduced hundreds of type errors, each one a cryptic puzzle we have to solve before we can ship.

This book—you guessed it—shows you a way to use static types that doesn't suck. It focuses on **algebraic type systems**, which are becoming more and more prevalent in modern languages. Algebraic type systems are the ones that let you "or" together types like this:

```ts
type NetworkRequestResult<Data> = "loading" | "error" | {data: Data}
```

## Tests and types are tools

Tests and types are tools designed for you, the programmer. Believe it or not, the people who invented these things were trying to help you! Not to help your manager, nor your software's users. You.

There *is* a way that tests and types can be truly helpful. But you have to let them into your workflow. Embrace them. Play to their strengths. _Rely_ on them, even.

Imagine you're a carpenter and you've only ever used hand tools. Then one day, someone hands you a skil saw. Are you going to keep it turned off, gripping the handle as you furiously push it back and forth, cursing its inability to make simple cuts? Probably not. But that is how many programmers use tests and types.

These things are power tools, and to use them effectively, **you need to change how you work.** This book describes those changes.

#### Test-Driven Development

What changes, exactly, do you need to make to your workflow in order to use tests and types effectively? Let's start with tests.

Test-driven development is a process for writing code, (re-)discovered and popularized by Kent Beck. It's often described as a three-step-cycle:

1. Write a test for functionality you wish you had. Watch it fail.
2. Write the code to make the test pass.
3. Refactor the code to simplify it, while keeping all the tests passing.

By only adding functionality to our code when a failing test forces us to, we ensure that all the functionality is tested. By refactoring code to remove hardcoded values and special-case "if" statements, we ensure that it generalizes beyond the specific cases we've tested.

TDD is, unfortunately, one of the most misused and maligned buzzwords in the software field today. Over the last two decades, lots of people have published their own spin on it, often saddling it with unhelpfully dogmatic baggage. If you learned TDD from one of those sources, you might have found it... well, unhelpfully dogmatic.

Even if you've hated your TDD experiences so far, I hope this book will convince you to give it another chance. To clarify what I think TDD is *not*, here is a short list:

Test-driven development is **NOT**:
- writing tests for every method of every class
- automated testing through the UI
- always writing tests before the production code
- 100% test coverage
- testing classes and functions in isolation by mocking out all their dependencies
- having to wait more than a fraction of a second for your tests to run

If these are the things about "TDD" that have vexed you, you might like the way this book treats it. I believe this treatment is aligned with Kent Beck's vision of the practice. Here's the man himself:

> I get paid for code that works, not for tests, so my philosophy is to test as little as possible to reach a given level of confidence (I suspect this level of confidence is high compared to industry standards, but that could just be hubris). If I don't typically make a kind of mistake (like setting the wrong variables in a constructor), I don't test for it. I do tend to make sense of test errors, so I'm extra careful when I have logic with complicated conditionals. When coding on a team, I modify my strategy to carefully test code that we, collectively, tend to get wrong.
>
> Different people will have different testing strategies based on this philosophy, but that seems reasonable to me given the immature state of understanding of how tests can best fit into the inner loop of coding. Ten or twenty years from now we'll likely have a more universal theory of which tests to write, which tests not to write, and how to tell the difference. In the meantime, experimentation seems in order.
>
> —Kent Beck on Stack Overflow (2008, https://stackoverflow.com/a/153565)

#### Algebraic Type-Driven Design



#### Compositional Reasoning

#### Domain Modeling

## Techniques

In priority order

### Get Feedback in Four Hundred Milliseconds

### Get Feedback on Every Change
### Give Up On Proving Correctness

### Make Optimistic Hypotheses and Disprove Them Ruthlessly

### Demonstrate That Your Tests Can Fail

### Design Tests to Fail Informatively

multiple assertions per test is ok, as long as expected values are unique.

### Keep Test Output Tidy
### Call Your Shots and Investigate Surprises

### Don't Believe Code Coverage Tools
### Don't Bother With Automated Tests For Unconditional, Unstable Code

### Move Logic Where You Can Test It

### Know What—and Why—You're Testing

Don't pretend to do load testing in a functional test.
Avoid realistic values in programmer unit tests.

### Design So You Can Test Only What You're Curious About

### Answer One Question At A Time
### Design Interfaces, Refactor Implementations

### Test Exceptional And Boundary Cases First

### Write Fewer Integration Tests

### Flatten Your Test Suites

### Inline Test Values

### Reduce Test Setup To Its Essence—But No Further
### Use Test Data Builders

### Create New Objects For Each Test

### Keep Assertions Snug

Avoid negative assertions

note about negative assertions being okay when they’re syntactic sugar for tight assertions, e.g. gomega’s Expect(err).NotTo(HaveOccurred())

### Separate Effects, State, and Calculations

A process is the running instantiation of a program...

### Move Effects Up The Call Stack

### Keep Effects Generic

### Maintain Ephemeral State In Objects

### Pass Data to Objects

Avoid passing objects to objects.

### Represent Time as a Message

### Separate Business Logic From Presentation

### Separate Mechanism From Policy

### Call Things What They Are

no missed opportunities for abstraction--often code can be made app-agnostic just by renaming things.

### Treat Tests As An Append-Only List Of Requirements

### Document Desired Behaviors In Tests, Not In Production Code

### Write Characterization Tests For Legacy Code

### Separate Input, Processing, And Output

### Rule Out Inconsistencies Early

== "parse, don't validate"

### Enumerate The Possible States

### Eliminate Conditionals by Simplifying State

### Represent Independent Variables As Independent Variables

### Separate App Code From General-Purpose Code

### Flatten The Call Graph

### Use The Part You're Certain About To Discover The Part You're Uncertain About

### Avoid Mocking Static Dependencies

Use test doubles to evoke an open class of collaborators

### Use Contracts to "Cut" the Dependency Graph

### Design Contracts Around Algebraic Properties

### Fit Contracts To Ubiquitous Interfaces

### Use Types to Prove the Parts Fit Together

### Generate Types From API Specs

### Represent Domain Errors As Algebraic Types

### Represent Infrastructural Errors As Exceptions

### Represent Entities As Data, Not Objects

All essential state wants to be global, so use something like Redux to make that suck less.

You'll need to serialize your essential state, so keep it in a form that's amenable to JSONification.

### Encapsulate Accidental State 

### Design Essential State to Be Persisted and Transmitted

### Version and Migrate Essential State

### Compose Aspects

Caching? Monitoring? Error handling? Null checks? These concerns don't need to be entangled with your business logic.

### Refactor Tests While They're Failing

### Don't Test Functionality Through The UI
UIs are designed for humans, not tests
You need to manually test your UI anyway
### Shun Complicated Testing Tools
### Peer-Review Process, Not Just Code
### Embrace Imperfection
## Glossary

- Test
- Automated Test
- Manual Test
- Formal Test
- Informal Test
- Unit Test
- System Test
- Functional Test
- Non-functional Test
- Integration Test
- Contract Test
- Sum Type
- Union Type
- Object
- Entity
- Essential State
- Accidental State
- Test Double
- Mock
- Stub
- Fake
- Spy
- Dummy

- Call Graph
- Dependency Graph
- 


## Appendix A: Testing and the Philosophy of Science
## Appendix B: The Behavior of a Software System
## Appendix C: Research and Development
Programming is learning
## Appendix D: The Dao of Test-Driven Development