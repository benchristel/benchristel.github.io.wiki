# Untitled Programming Book

## The Goal

You are a programmer. That means you have (at least) two goals.

- code that [[DoesWhatYouIntend]]
- a sense of [[Oneness]] with your work

The first goal is the _sine qua non_ of the second.

A sense of oneness with your work. "Oneness" isn't quite the right word, and there are many possible near-synonyms: connectedness, identity, care, kindness. Oneness involves:

- a feeling of [[Mastery]]: you are confident that you can get the code to do what you need it to do. When you get a feature request, you can often develop plans of action that will work.
- a feeling of [[Compassion]] toward your fellow programmers, the users of your software, and the authors of your dependencies. Compassion also involves doing things that help your coworkers achieve oneness with their work (e.g. writing understandable code with APIs that are hard to misuse).
- a sense of responsibility. If the code's [[Mess]]y or has a [[Bug]], you take it seriously and fix it. This kind of responsibility can't be forced on you by others. You assume it, naturally and inevitably, when you care about the code and the people it affects. If the other qualities of oneness are present, you'll find it easy to fix any problems you cause, so the responsibility won't be a burden.
- non-[[Instrumental]]ity. Instrumentality often appears when you try to get something for free, without putting time or attention into it, or identifying with it. E.g. suppose you use someone else's code that you don't understand very well to try to make a job easier. If what you try doesn't work, it's easy to get frustrated and blame the code or the other person, which causes everyone to suffer. An attitude of non-instrumentality both:
  - recognizes that you may have to put some learning effort in to get the benefit of using the code. Nothing is free.
  - is willing to let go of a dependency on bad code and reimplement the functionality, if that's the pragmatic option.
- continuous attention and course-correction as you work.

Code that [[DoesWhatYouIntend]].

This is an easier goal to agree on than code that is "correct" or "high-quality". What "correct" and "high-quality" mean will depend on your context. But we can all agree that if code doesn't do what we intended it to do, it's no good.

## Why is this not already a solved problem?
Stuff that gets in the way of writing code that does what you intend
- other people's code (= your code; you are also "other people")
- bad relationships with teammates, customers, managers
- nonsensical or counterproductive mandates
- terrible US immigration laws

## The Means

A set of techniques that can help solve problems that you might run into while programming. Emphasis on _you_. Writing code that does what you intend is largely a matter of the experience that _you_ have while programming.

Example problems: Some behavior of your code is hard to test. The test output is hard to understand. You get lost while navigating the codebase and trying to understand what calls what. There are techniques that address all of these problems.

## Anti-goals
Bad software has many causes that are beyond the scope of this book:

- building the wrong feature or product
- ineffective management or communication
- not realizing that you don't [[Grok]] code's [[Behavior]]. You can write code that does the right thing on the [[HappyPath]] and be unaware that it might have a bug in a case you didn't think about.
	- This is especially true for things like security, i18n, migration with backwards/forwards compatibility...
	- errors of omission are much harder to spot than errors of commission.
	- Is experience the only possible teacher here?
		- checklists might help
		- just accept that you can't catch all bugs before shipping. The best you can hope for is to make bugs easy to fix.
- In my view, the problems caused by code that doesn't do what the programmer intended are relatively few and minor compared to problems from other, more systemic causes. They're more easily fixed, for sure.
	- Why, then, am I writing this book?
		- To get you out of the [[AlignmentTrap]]. Earned trust is a precondition for building the right feature/product, and for effective communication.
		- If you have a track record of quickly and reliably delivering software that _really_ works (which is what this book will show you how to do) then managers will get out of your way, start believing your "pessimistic" estimates, etc.

This book is not a set of rules to follow. Not everything in here is appropriate for every situation. Some of it is only appropriate very rarely. The point is not to do what the book says, the point is to use these techniques if and when they improve your experience of programming.

## The Nature of the Problem

[[TheTaskOfProgramming]]

## The Shape of the Solution
Though the [[Wholeness]] of the system is [[Ineffable]] (not amenable to rule-based explication) that doesn't mean it can't be communicated or understood. We can use multiple complementary [[MentalModel]]s ([[36Views]]) to communicate about, and eventually reach a shared understanding of, what we can't explicitly teach.

## Mental Models of Programs
- [[CodeCapability]]: [[Effect]], [[Object]], [[Function]]
	- A note on "programming paradigms"—tl;dr they're silly
- [[SoftwareSystem]], [[Component]], [[Collaborator]], [[Behavior]]
- Architectures: [[ElmArchitecture]], [[OnionArchitecture]], [[LayeredArchitecture]]
- [[DependencyGraph]], [[CallGraph]], [[TheDependencyGraphIsNotTheCallGraph]]

## Sources of Confidence
- [[InformalReasoning]] - c.f. [[OutOfTheTarPit]]
	- [[GregWilson]] cited some reasearch showing that reading the code finds more bugs per hour than testing
- [[SoftwareTesting]] - passing tests make us more confident
- [[AlgebraicType]] - proofs of some kinds of internal consistency, ruling out many errors that could happen in a program with dynamic types. If our typechecker outputs no errors, that makes us more confident.
	- easiest to see in a language where we can do an apples-to-apples comparison of typed and untyped forms, e.g. TypeScript vs. JavaScript.
- [[CompositionalReasoning]] with [AlgebraicProperties](AlgebraicProperty) (i.e. "semi-formal" reasoning)

## How the Confidence Sources complement each other
- [[InformalReasoning]]
	- Supported by: [[StructuredProgramming]], [[Symmetry]]
	- limiting the number and [[Scope]] of [[Variable]]s
	- limiting the depth of hierarchies (call hierarchy, if statement nesting)
 	- [[Cohesion]] and avoiding [[IdeaFragment]]s
	- See: [[OutOfTheTarPit]]
- [[SoftwareTesting]]
	- Flaw: spot-checking is not a proof.
		- Quote Dijkstra, [[OutOfTheTarPit]]
		- Complement with: [[TestDrivenDevelopment]], [[Simplicity]], [[OccamsRazor]]
		- Complement with: [[AlgebraicType]]s
	- Flaw: process-external [[Effect]]s are hard to test
		- Complement with: [[TestDouble]]s and [[CompositionalReasoning]]
		- ...or [[FunctionalProgramming]], [[FunctionalCoreImperativeShell]], [[Simplicity]], and [[InformalReasoning]] (leaving the [[CompositionRoot]] and entrypoint [[Procedure]]s without [[UnitTest]]s, as [[GaryBernhardt]] does in [[Boundaries]])
	- Flaw: duplicate test coverage makes failures hard to interpret and coverage hard to analyze. The opposite, "over-mocking," leads to situations where all the tests pass but the system as a whole doesn't work.
		- Fix with [[ShallowHierarchy]] (reducing the number of tests that duplicate coverage) and [[CompositionalReasoning]] + [[ContractTesting]] (making sure that mocked collaborators have easy-to-reason-about properties).
		- Use [[AlgebraicType]]s to get a baseline level of confidence that components can work together.
	- Flaw: you're not the [[Oracle]]
		- e.g. you need to call an API that returns some complicated data. It's not clearly documented and you misinterpret the meaning of one of the fields when creating a [[Stub]] of the API. So your [[UnitTest]]s pass, but the system as a whole is wrong.
		- Partial fix: ensure you only make this mistake once by transforming incoming data into a form that's self-documenting or otherwise well-documented, and hard to misuse. I.e. [[ParseDontValidate]].
	- Summary: testing is complemented by TDD (writing the simplest code that passes the tests), an architecture that pushes effects to the boundaries or abstracts them behind contracts with convenient algebraic properties, a shallowly layered architecture, and a discipline of understanding the data that's passed across architectural boundaries.
- [[AlgebraicType]]
	- Flaw: certain generic interfaces are very difficult or impossible to express in certain type systems. E.g. generic variadic functions.
		- This is a shortcoming of current, specific type system technologies, not the mathematics of types
		- Even proponents of dynamic typing rely on the _idea_ of types to make sense of their programs—they just don't have automated tools to check their thinking.
		- Possible resolution: something like Clojure's `spec`? Then you can't write fewer tests, though.
	- Summary: algebraic types are complemented by tests.
- [[AlgebraicProperty]] and [[CompositionalReasoning]]
	- Flaw: error propagation threatens the simplicity of algebraic properties when the implementor has process-external [[Effect]]s.
		- Fix: [[DomainSandwich]], [[CheckedException]]s considered harmful

## Programming Tactics

- [[WalkingSkeleton]]
- [[DohertyThreshold]]
- ...