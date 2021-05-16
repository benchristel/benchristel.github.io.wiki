> The purpose of abstraction is not to be vague, but to create a new semantic level in which one can be absolutely precise.
>
> —Edsger Dijkstra

A good abstraction leaves out everything inessential while precisely specifying everything that *is* essential.

The word "abstraction" can refer to a lot of different patterns in programming that are used in very different ways. In the strictest sense of the term, even a variable is an abstraction because it expresses a generalization over a set of values. A function that takes parameters is an abstraction. An interface with many implementers is an abstraction.

Every abstraction expresses a generalization over the members of some set.

It's important, though, not to imagine that the abstraction is generalizing what it merely *conceals*. [[IndirectionIsNotAbstraction]], though the two are often conflated.

For example, consider the following procedure call:

```
users = database.findUsersWithPostsInLast10Days()
```

Some programmers call this an "abstraction" owing to the fact that it "hides implementation details". But this is *not* an abstraction: it generalizes nothing (since it takes no parameters); it merely abbreviates. The name of the procedure contains exactly the same information (we hope) as its implementation. If we don't want to read the implementation, hope is indeed our only option. The interface is opaque and provides no insight into its inner workings.

Contrast with this interface:

```
last10Days = DateRange(daysAgo(10), today())
users = database.find(UsersWithPostsIn(last10Days))
```

Here, we've separated concerns and introduced a couple of true abstractions. We now have a concept of a *date range* in which the specific dates have been abstracted away—that is, the concept *generalizes* to any dates. The `database.find` procedure accepts any query object—thus generalizing over the set of possible queries.

Since abstractions generalize, they have a better chance of being [[Stable]] in [[RobertCMartin]]'s sense of the word—they have many callers. We've likely seen `database.find` in other parts of our application and we trust it. It's battle-tested. If there are bugs in this code, we know where to look: the `UsersWithPostsIn(dateRange)` object.

If people have to read a [[Routine]] to understand it, it should be inlined. [[DuplicationIsCheaper]] than ill-conceived indirection.
