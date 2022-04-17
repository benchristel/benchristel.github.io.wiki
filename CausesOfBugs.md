Our job as programmers is to shape a software [[System]]'s [[Behavior]].

A [[Bug]] is an observed delta between the desired behavior and the actual behavior.

One way of classifying bugs is by cause. The three main causes are **slips**, **misfeatures**, and **blunders**. These three causes produce bugs with different cost profiles.

| cause      | net cost to fix | tax on dev. | cure |
| ---------- | --------------- | ----------- | ---- |
| slip       | low             | medium      | code review, type checking, TDD, linters |
| misfeature | low             | low         | user research, user testing |
| blunder    | high            | high        | (unknown) |

## Slips

A _slip_ is a error in translating intent into code. For example, a very common slip is indexing into an array without handling the case where the index is out of bounds. Another is forgetting to `break` out of a `switch` statement in C-like languages. Slips can happen due to imperfect attention, forgetfulness, or tunnel vision. The mark of a slip is that once someone points it out, it is obvious.

To some extent, slips are unavoidable, but we have various techniques for catching them before they make it to production. Code reviews, pair programming, type checking, TDD, and linters each attack the problem from a different angle and are very effective when combined.

Slips caught before they're merged are usually trivial to fix. Finding a slip that makes it to production can be harder, because there is more code to debug, and because the symptoms of the slip can sometimes appear far from the cause (e.g. a null value may be passed through several units of code before it causes something to blow up). Many common types of slips (e.g. buffer overruns) can cause security issues and therefore the _net_ cost of fixing them is probably negative (since leaving them in the code can be disastrous).

Slips that are left in the code can slow down development. Programmers can mistake an existing slip for a regression in their code and thus waste time trying to debug it. Sometimes slips cause crashes or other problems that make manual testing harder.

## Misfeatures

A _misfeature_ is an error in translating user needs into requirements or feature requests. The software team builds what they intend, but the software doesn't solve the user's problem.

Misfeatures can be expensive to fix since large chunks of the software might have to be rewritten; however, the value of fixing them usually offsets the cost. If a misfeature happens to be left in the code, it imposes no tax on development, since, all else equal, programmers can understand code that doesn't solve a real problem as well as code that does. Therefore, the decision to fix a misfeature or not can safely be made outside the software development team.

## Blunders

A _blunder_ is a mistake made by guessing—making a decision and forging ahead without a solid understanding of the situation. This description may seem to imply carelessness, but not all blunders are careless. The usual thought process of a programmer committing a blunder goes like this:

- I have to implement this feature.
- I'm working in a 100,000-line codebase, of which I understand very little.
- I can't take the time to actually understand how it all works (and it might simply be beyond human comprehension).
- The change I've made seems to work for the cases I've tested (though I don't know what other features it might break, or what use cases it might fail to account for).
- I can hope that my reviewers (who understand the code better than I do) will catch any problems. 
- YOLO!

The user-facing problems caused by blunders are not necessarily worse than those caused by slips. However, blunders are extremely dangerous because they indicate that the system has begun to escape the programmers' intellectual grasp. Blunders are often very hard to identify and fix, because by definition they happen in systems where the programmers don't really understand what the code is supposed to do. The mark of a blunder is that when you see its symptom, you can't tell if the behavior is intentional or not.

Blunders impose a significant tax on development. Surprising behaviors lead to "did I break that?" moments when you're implementing a new feature. When it is not clear whether the blundered behavior is intentional, [[ChestertonsFence]] comes into play: the safe thing to do is preserve the behavior exactly as it is. This hampers refactoring and thus makes it harder to evolve the codebase.

The implementation and use of libraries that don't conform to a well-defined specification (like JSON or HTTP) often leads to blunders. The library authors can't foresee all the situations in which their library will be used, so they guess at what it should do in certain cases. Library users don't have a comprehensive understanding of the library's behavior, so they guess that it will probably just work for their use case.

Finding a cure for blunders is the subject of my current research (2022).