# Software Application Engineering
_How to Write Code You Know Will Work_

###### In this book, bold headlines alternate with supporting details.

###### To get the gist, you can just read the headlines.
As you try to put these ideas into practice, you'll undoubtedly have questions. That is a good time to come back to the book and thoroughly understand the details.

###### The programming language used in this book is TypeScript.
## What is this book about?
###### *Engineering* means applying science and mathematics to the design of practical things, in order to make them more human-friendly, reliable, and economical.

The term **software engineering** is a controversial one in 2022. Programmers, and others involved in the software trade, sometimes muse doubtfully about whether software engineering is a "real" engineering field. I contend that, while much of the software-making that takes place today is not engineering, some of it is, and software could indeed become an engineering discipline in the not-too-distant future. I hope this book will give you a good sense of what such a shift might look like, and get you excited about being involved in it.

###### We apply the scientific method to programming by testing our software. We apply mathematics by using type algebra.

###### Human-friendliness includes safety, usability, accessibility, and aesthetics—that is, how the software makes you feel.
This last is often neglected, but it is vitally important. Too many "engineered" systems seem to be perversely designed to make people confused, anxious, or alienated. This is unfortunate, because engineered systems are capable of the opposite: giving people autonomy, control over important parts of their lives, and a sense of deep joy and satisfaction.

Some people think human-friendliness is a matter best left to UX designers. I think that while designers often know best, engineers have a unique perspective to contribute—one that is sadly underrepresented in many of the software designs in use today. Engineers can point out edge cases the designers may not have thought of, and help clarify the information architecture of the UI so complex information can be presented in an understandable, accurate way. They can also warn designers when a design is likely to cost a lot to implement. A dialogue between the disciplines of UX and engineering is essential to getting a good design.

Good designers already use scientific methods (user testing), and scientifically-derived principles (like Fitts's Law) in their designs. To the extent that these methods and principles motivate the design, design _is_ engineering!

###### Reliability means the software is controllable and doesn't surprise its user.
This means no bugs. A bug is a behavior (often surprising) that doesn't help the user achieve their goal. The bug is surprising because it doesn't fit the user's mental model of the software.

Any surprising behavior can be perceived as a bug, even if it's the behavior the programmer intended.

Reliability is an outcome of observability and testability.
###### Economy means lowering costs and making appropriate cost/value tradeoffs where required.
It might also mean predictability of the cost to develop software, but alas, I cannot claim to have solved that problem. My hope—and it is only a hope—is that simply by lowering the cost of software development and adding functionality in small increments, predictability will cease to be a large concern.

While some might believe engineering is all about tradeoffs, I think that the best solutions come from transcending tradeoffs, which often represent false dichotomies. E.g. in a healthy software project, there is no tradeoff between cost and quality. My experience is that low quality is such a strong driver of increased costs that efforts to improve quality actually speed up the overall pace of feature delivery.

###### This book is about engineering *software applications*—software that people can use to solve particular problems.

Topics covered in this book include:

- How to design code to be defect-free, understandable, and reusable
- How to use tests and types to construct an argument that code is correct
- How to handle errors without sacrificing clarity of code

The approach to software engineering described in this book unifies concepts from different subfields of programming that have historically been thought of as distinct. You'll learn how and when to approach a problem with [[ProceduralProgramming]], [[ObjectOrientedProgramming]], or [[FunctionalProgramming]], and how to combine these styles into a coherent software system. You'll learn when to prefer exceptions over error return values, when to design up-front and when to [[Refactor]], and the value of both [[AlgebraicType]]s and [[SoftwareTesting]]. Along the way, you'll gain a new appreciation for the scientific method, and you'll see how apparently incompatible [[MentalModel]]s can be reconciled as partial descriptions of the same ground truth. Ultimately, you'll learn how to create software that *reliably works*, and you'll be able to explain to yourself and others why you make the design and coding decisions you do.

I call this book _Software **Application** Engineering_ because I do not have enough experience with systems programming to feel confident saying anything about it, or giving examples from it. The ideas and techniques in this book may not be applicable to, say, the engineering of operating systems. That said, I would be very surprised if they were not applicable _at all_ to such systems. Most likely they will just require adaptation or reinterpretation—reading between the lines, if you will. Principles still more general than the ones in this book might someday elucidate a comprehensive theory of information-systems engineering, one that includes applications and systems programming, and perhaps even hardware. That will have to wait for another book, though.

###### "Engineering" does not mean you have to think or act according to rigid, bureaucratic procedures.

Some people worry that if programming becomes engineering, all the fun will be taken out of it. I certainly hope not—and I don't think that's likely, anyway. At "worst," the superficial fun will be replaced by a much deeper _joy_. The worry seems to come from the idea—unfortunately reinforced by too much of the STEM curriculum in schools today—that math, science, and engineering are dry, soulless disciplines, lovable only by people who want to think like machines. That simply isn't accurate. Science and mathematics are, at their heart, the investigation of reality by engaged and curious minds—investigation that is made much easier by creativity and an appreciation of beauty. Nor is the reality that science reveals to us depressing. While twentieth-century philosophy has left us with the idea that reality is fundamentally machine-like and inhuman, closer investigation reveals this view to be miguided. There is nothing _fundamentally true_ about the view that the universe is like a machine—that view is an incomplete mental model, like any other. A deep understanding of software has the power to reveal this to you, through quasi-mystical insight. Once you grok that insight, science and mathematics become a window through which you can glimpse the awe-inspiring and inexpressible metapattern that generates all experience. So don't worry!

###### In fact, curiosity, adaptability, and creativity are the core of the engineering mindset. You need good judgment, too.
## The Goal
###### The first goal of software engineering is to make software that does what we intend. 

Define [[SoftwareSystem]]

Code that [[DoesWhatYouIntend]].

This is an easier goal to agree on than code that is "correct" or "high-quality". What "correct" and "high-quality" mean will depend on your context. But we can all agree that if code doesn't do what we intended it to do, it's no good.

Definitions of [[SoftwareQuality]] often focus on conformance to requirements. For application software, this is problematic, because we almost never have a complete and correct description of "requirements" before we start writing code. We discover "requirements" as we build the software and observe people using it. Furthermore, the "requirements" are not really requirements, in the sense of "behaviors the software must exhibit to be considered a success". They're more like options: "this is one possible way of solving the user's problem". We're constantly weighing the cost and value of these options, some of which may be incompatible with each other, to design the product.

###### Our second goal is to be able to explain, rationally, why we believe that the software does what we intend.
If we can't explain why the system works, to ourselves and others, with evidence and arguments, then we have no firm basis for asserting _that_ it works. Other people are likely to look at the code and see an unintelligible mess—legacy code. We certainly are going to have a hard time keeping it working as we change it....
###### Our third goal is to keep the system going in the face of change, because the context we're operating in always changes over time.
Even if we're developing against a frozen specification, code that we've already written becomes part of the context of future development. We can't keep the whole system in our heads, and it doesn't spring into being all at once like Athena out of the head of Zeus. When developing any system larger than a few lines of code, we have to design, code, and test in small increments. 

Much of the effort of programming is in understanding the context in which the next increment of functionality is to take shape. That means learning about existing code—our own or other people's. I estimate that half of my working hours are spent learning: reading code or documentation, or probing the code with tests or other experiments. A further quarter of my time goes toward communicating and recording what I learned, in code, tests, or documentation—essentially the flip side of learning, since I do this in the hope that it will let my teammates learn what I just learned more quickly. Most of the rest of the time I'm thinking about how to solve a problem computationally—what Rich Hickey calls "hammock-driven development". Only a tiny fraction of my time—a few percent—is spent typing code.

This means that if we want to look for ways to reduce the cost of software development, we must look for ways to reduce the cost of learning and communication. Further improvements in programming language design (which might help with computation problem solving) or input methods (which would help with typing in code) can't reduce the overall cost by more than a quarter or so.

characteristics may be explicable only in the context of history. E.g. "we're leaving this database column around because it's needed for backwards compatibility, even though we don't write to it anymore". While such historical explanations may not be completely avoidable, we should strive to minimize them where possible. Admitting a historical explanation for something basically means that part of the software that was once the "form", the object of design, has escaped our control and become the "context", which our designs must now accommodate.

Worth emphasizing: there is no contradiction between sound design / traceable decisions and agile development. If we learn something new and need to change a decision, the system _should_ be changeable enough for us to completely reverse the old, bad decision and cleanly encode the new decision.

A project that rushes forward without any foresight will have no provisions for change. Effective design and engineering _enable_ change. They don't obstruct it. The techniques described in this book are largely about change-enablement.

## Modeling Software Systems' Behavior
###### In order to know if a software system does what we intend, we first have to be able to describe what the system does. "What the system does" is called its _behavior_.
###### To grasp the behavior of a system, we first divide the system into _components_. The behavior of the system is the set of possible _interactions_ among those components. An interaction is a sequence of discrete _messages_.
###### Creating systems that do what we intend is hard in two ways. First we have to define, even imprecisely, what the system is supposed to do.

[[TheTaskOfProgramming]]

No one pays for code for code's sake—they pay for the behavior of the running system. Therefore, our job as programmers is to shape our [[SoftwareSystem]]'s [[Behavior]]. In general, the behavior is an infinite set of desirable [[Interaction]]s. We're tasked with sculpting an infinitely large shape in hyperspace, using finite means—finite code and finite brainpower.

It's easy to lose sight of this while coding, because code is easy to change. The risk of making the _wrong_ change should give us pause—though too often it doesn't. It's easy to forge ahead with false confidence, thinking (or more soberly, hoping) that things will just work out. The reason this seems easy is that obtaining true confidence seems prohibitively _hard_. It would be nice if our systems had the simplicity and lucidity of textbook examples, but they don't, so we make do.

###### Then we have to encode an infinite set of potential behaviors in a compact form.
## What do programmers actually do all day?
###### About half my programming time is spent learning.
###### A large chunk of the remaining time is spent communicating what I've learned.
###### The rest of the time I'm inventing new things—that is, solving novel problems computationally.
###### The time it takes to type in the code is insignificant compared to all of the other work—learning, communicating, and inventing. It's only 1 or 2 percent of the total.
###### With this in mind, it is obvious why Brooks' Law—that adding staff to a late software project makes it later—is true.
###### Most of our job is _understanding_—and 10 people can't understand something faster than one person can.
Given that learning and understanding are so fundamental to programming, let's spend a few pages considering the nature of understanding. The next chapter, on mental models, delves into this issue.
## Mental Models
###### To make any prediction or inference about the external world, we use a three-step process. First, we abstract the incoming sensory data into a model—a toy virtual universe in our minds.
###### Then, we reason about this model to draw conclusions. We can use the model to "simulate" possible futures and find out what might happen in the external world.
###### Finally, we map our model back onto the world to figure out what we should do or say to get the outcome we want.
###### Programming is hard, in part, because all of our reasoning takes place in the abstracted universe of mental models, which never completely match reality.
The map is not the territory.

This is true even of the hard sciences like physics—observe the apparent contradiction between relativity and quantum mechanics, both of which make correct and useful predictions and without both of which certain phenomena would be inexplicable.

It seems we may always need multiple models to explain our universe—and a _complete_ set of models may always present internal contradictions.

###### Our first technique for dealing with this is to make our models match reality as closely as possible.
Testing software gets us closer to this goal. By testing the software, we can form a better picture for ourselves of how it works.
###### Our second, more powerful technique is to make _reality match the model_ as closely as possible. 
To make a program do what we intend, we have to establish a clea
mapping between the parts of the program and the parts of our mental models of it.

This is one of the claimed benefits of object-oriented design and domain-driven design. Our mental model of the program uses certain concepts, so why not use technologies that let us put those concepts directly into the code?
###### Our third technique, which saves the day when all else fails (as it often does), is to bring multiple, complementary models to bear.

###### This description of the engineering task is, itself, a partial and simplified model.
###### The OODA loop is one model of the model-creation process
The "orient" step is where models get created.

"Decide" could also be phrased "ask a question" (as in, formulate the question to yourself), and "Act" as "do an experiment to answer the question". You then "observe" the results of the experiment, and around the loop you go again.

## Starting with a test
At some point in this book, I'm going to have to show you code. Since we've talked about the behavior model of software systems, writing a test that expreses the behavior of some piece of software seems like as good a place as any to begin.

###### A test is a self-verifying example of correct behavior.
###### 

## Testing the tests
###### Code expresses a theory about how to solve a problem.
###### A test is a reproducible experiment that can disprove the theory expressed by the code.
In other words, a test can quickly, reliably, and automatically tell you, "no, that won't work".
###### In order for a test to be valuable, it must be possible for the test to fail.
###### Tests are worth more when they give understandable failure messages.
###### Therefore, test your tests by watching them fail when the code is broken.
## The Means
What we seek is a workable mental model of our software—what [[PeterNaur]] in [[ProgrammingAsTheoryBuilding]] calls a _theory_ of the software. Actually, we need several mental models. Each model will give us a wrong or incomplete impression of some details, so having multiple models is necessary to fill the gaps.


A set of techniques that can help solve problems that you might run into while programming. Emphasis on _you_. Writing code that does what you intend is largely a matter of the experience that _you_ have while programming.

Example problems: Some behavior of your code is hard to test. The test output is hard to understand. You get lost while navigating the codebase and trying to understand what calls what. There are techniques that address all of these problems.

This book is not a set of rules to follow. Not everything in here is appropriate for every situation. Some of it is only appropriate very rarely. The point is not to do what the book says, the point is to use these techniques if and when they improve your experience of programming.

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

## The True Goal


The first goal is the _sine qua non_ of the second.

A sense of oneness with your work. "Oneness" isn't quite the right word, and there are many possible near-synonyms: connectedness, identity, care, kindness. Oneness involves:

- a feeling of [[Mastery]]: you are confident that you can get the code to do what you need it to do. When you get a feature request, you can often develop plans of action that will work.
- a feeling of [[Compassion]] toward your fellow programmers, the users of your software, and the authors of your dependencies. Compassion also involves doing things that help your coworkers achieve oneness with their work (e.g. writing understandable code with APIs that are hard to misuse).
- a sense of responsibility. If the code's [[Mess]]y or has a [[Bug]], you take it seriously and fix it. This kind of responsibility can't be forced on you by others. You assume it, naturally and inevitably, when you care about the code and the people it affects. If the other qualities of oneness are present, you'll find it easy to fix any problems you cause, so the responsibility won't be a burden.
- non-[[Instrumental]]ity. Instrumentality often appears when you try to get something for free, without putting time or attention into it, or identifying with it. E.g. suppose you use someone else's code that you don't understand very well to try to make a job easier. If what you try doesn't work, it's easy to get frustrated and blame the code or the other person, which causes everyone to suffer. An attitude of non-instrumentality both:
  - recognizes that you may have to put some learning effort in to get the benefit of using the code. Nothing is free.
  - is willing to let go of a dependency on bad code and reimplement the functionality, if that's the pragmatic option.
- continuous attention and course-correction as you work.
