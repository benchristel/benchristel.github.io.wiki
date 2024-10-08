```
STATUS: NOTES
```

A list of reasons why code gets worse over time. If we understand the causes of software rot, maybe we can start to do something about it.

- Additive solutions: it's nearly always possible to express a behavioral change by adding code and not removing old (obsolete) code. Unlike physical construction, software development takes place in an infinite-dimensional space, so there is always room to add one more branch or connection. We're never absolutely forced to remove anything.
- [[ChestertonsFence]]: it's risky to delete code even if it looks useless. Determining whether it is really useless is often a fairly involved research project, while the value of getting rid of the code is marginal. As a result, codebases tend to accumulate many Chesterton's Fences. But the total cost of maintaining all these fences is large, so the software dies by a thousand cuts.