[[DeepHierarchy]] is the root of all evil in [[SoftwareTesting]], and very possibly the root of half of the evil in [[SoftwareDesign]] (the other half is, as [[DonaldKnuth]] says, [[PrematureOptimization]].

By deep hierarchy, I mean any decomposition of a program into modules where the dependency graph of a random 3-node connected subgraph is more likely to look like A than B below:

```
// A (bad)

    X
    |
    Y
    |
    Z
```

```
// B (good)

    X
   / \
  Y   Z
```

Why is deep hierarchy so bad? The first reason is that process-external [[Effect]]s are a [[Contaminant]]. If module Z has process-external effects in the examples above, then with design A, both X and Y are "infected"—they too will have effects when invoked. In design B, only X is infected; Y remains pure.

When testing design A, we have several options:

1. Don't write tests. The test suite will be very fast, but coverage will obviously be zero.
2. Write only [[IntegratedTest]]s that actually invoke the process-external effects. Accept that the tests will be slow and flaky as a result.
3. Mock module Y in the tests for X, and mock module Z in the tests for Y. Write integration tests for Z that invoke process-external effects. This results in high coverage (measured as % of statements executed by a test) and a fast test suite.

Option 3 seems like the most reasonable one, and it's the one that many teams adopt. However, it's a scam: the apparent test coverage it provides is an illusion.

To see why this is the case, consider the tests for module X, in which we mock out module Y. Note that it must be true that module Y performs some pure [[Calculation]]s in addition to calling Z—otherwise, X would just call Z directly. Also note that since X has a statically analyzable dependency on Y, it relies on the correctness of Y's calculations for its own correctness; i.e. a bug in Y will probably cause a bug in X.

Now we can ask: where is the test that will fail if Y does not perform the calculations that X needs it to perform? And the answer is, "probably nowhere". Sure, Y has tests. But there is no automated check that ensures that the "correct behavior" enforced by those tests is the same "correct behavior" that the tests for X assume when they mock Y.

This is a roundabout way of saying something that is probably pretty obvious: when a test suite always mocks all collaborators of each unit under test, nothing is testing the integration points.

If design A had no flaws other than poor testability, perhaps we might still prefer it over B. But its evils extend beyond testing, into code reusability. Since module Y combines [[Calculation]]s with a dependency on Z's [[Effect]]s, Y cannot be reused except in circumstances where we want Z's effects to happen as well.

"Now wait a minute," I hear you saying. "Isn't the whole point of mocking that it forces us to _break_ static dependencies, so that Y does not _actually_ depend on Z, but can have anything with Z's interface injected into it?" To which I'd reply, yes, that is precisely the point, and if you actually understand what that implies and know how to write a sufficiently abstract contract between Y and Z such that the correctness of Y can be reasoned about in the absence of Z, then congratulations, you can successfully write mocked unit tests without ruining your life. However, most teams that I've worked with can't.