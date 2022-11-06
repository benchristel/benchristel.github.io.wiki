# Learning to Love Tests and Types

## What Is This Book About?

### "I know I should write tests, but..."

### Confidence, Satisfaction, and Joy

The code is not the product. It is a means to an end. The software must serve the customer, but the code must serve *you*. You're not only *allowed* to reshape the code to make it easier to work with, you are advised to do so.

Two responses to a bug report...

### Test-Driven Development

- Designing code to be easy to test
- Designing tests to give the programmer fast, useful feedback.

### Algebraic Type-Driven Design

### Compositional Reasoning

### Domain Modeling

## Techniques

In priority order

### Start Every Project with a Walking Skeleton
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