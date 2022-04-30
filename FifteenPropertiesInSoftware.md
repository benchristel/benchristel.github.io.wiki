See also the page on [[Center]]s.

## [[ChristopherAlexander]]'s Fifteen Properties of Living Structure

### 1. Levels of Scale

Every program in a modern high-level language has levels of scale. Often, there are six or seven levels:

- tokens
- statements
- blocks
- [[Routine]]s
- classes
- modules
- architectural layers

For the levels of scale to work well together, and support each other, the jumps in grain size between them must not be too large. Ratios of between 3:1 and 5:1 are often considered healthy (the phrase "methods should be no more than five lines long" is an oft-repeated software design trope). A line should have a handful of tokens; a method a handful of lines; a class a handful of methods. This is necessary, I think, for us to be able to comprehend the relationship of each whole with its parts—indeed, for us to be able to see it as a _whole_ at all, rather than just an assortment of parts.

An interesting consequence of this constraint on grain size ratios is that it constrains how large the _program_ can be and remain comprehensible. There are various ways to fudge the numbers, but it seems to me that an architectural layer maxes out at around 10,000 lines. If we divide our applications into infrastructure, domain, business, and UI layers, that means the maximum size of a program is around 40,000 lines. This aligns with my experiences of working on programs around that size: 40,000 lines is about as much as I can comprehend.

40,000 lines may seem like a cruelly tight constraint, but I believe this constraint is actually set by what the _user_ can mentally model. That is, 40,000 lines is the maximum size of a program that can effectively serve one person or one use case. I hypothesize that when a program grows beyond this threshold, its users will inevitably find its behavior inscrutable. The threshold precedes the design of languages and programs, not the other way around. That is, our programming languages have developed levels of scale _so that_ we can write 40,000-line programs, which is why we usually see languages with ~6 levels of scale rather than 3 or 12.

Note that the 40,000-line constraint does not apply when several orthogonal programs are composed together. For example, an IDE consists of many mostly-independent pieces: an editor, a syntax highlighter, a terminal emulator, a file browser. Each of these might be 40,000 lines. The whole remains human-scaled because the user does not have to comprehend how these different parts interact. They _don't_ interact, except through the user.

Sometimes, not being able to see the forest for the trees is a good thing. A tree has a maximum size; a forest does not. We need forests, and things that are at the scale of forests, but we have to take them one tree at a time.

### 2. Strong Centers

"A program needs a formal mathematical model at its core" —approximate quote, find attribution

Something should be at the _center_ of a program—the thing around which the other components revolve.

> The entire design sets up a vector field so that every point has the property that from that point the center is in a certain direction: one direction is going to the center, and another is going out away from it. As a result, the whole visual field is oriented towards the center, and the field feels centered.

In a typical [[RubyOnRails]] app, the center is the database. We have a sense that HTTP requests come in at the "edge" and control moves inward through the controller, model, and database, and finally data is returned from the database to the model and back to the controller and the view.

The database is the core of the application; the other parts refer to it (often indirectly) and support it and serve it. If the code were lost and only the database survived, the system would still retain some degree of its wholeness. But lose the database, and the other parts become meaningless.

In a [[FunctionalCoreImperativeShell]] architecture, the center is the domain model, expressed as data types and the operations on those types. Interactions with the database happen on the periphery.

The domain model is the center of the application; the other parts refer to it and support it and serve it. If everything else were lost and only the domain model survived, the software would still retain a degree of its wholeness. You could still use the domain model for stuff, if you happened to have data to feed it. But lose the domain model, and nothing else makes sense.

In [Druthers 3.0](https://druthers.app), [[GavinMorgan]] and I made a CRDT model the center of the program. Other parts of the program are, by necessity, acutely aware of the details of this model and the valid ways of interacting with it. Despite this arguable compromise of the design (OO proponents would probably like the data representation to be a bit more isolated from its clients) the program is extremely robust in the ways we wanted it to be; there are no race conditions that lead to bad states, which is an important property for a peer-to-peer, offline-first app to have.

### 3. Boundaries

> the boundary must at the same time be distinct from the center being bounded, must keep this center distinct and separate from the world beyond it, and yet also have the capacity of uniting that center with the world beyond the boundary. Then the boundary both unites and separates. In both ways, the center that is bounded becomes more intense.

Examples of boundaries in software:

- [[AntiCorruptionLayer]]
- [[ParseDontValidate]]
- [[FunctionalCoreImperativeShell]]
- [[Interface]]s, [[DependencyInversion]]

Code is intensified by the boundary because then it can have better shape: a more cohesive purpose, uncontaminated by the concerns of things external to itself. But the boundary is also quite literally the thing that connects the bounded code to the world outside.

I honestly am not completely sure how Alexander's words above about uniting and separating apply to art and architecture. But I am very sure that they apply to software.

[[ToddSedano]] et al. theorize that a product backlog in a software project is "a [boundary object](https://en.wikipedia.org/wiki/Boundary_object) that helps bridge the gap between the processes of generating user stories and realizing them in working code". https://works.bepress.com/cecile_peraire/43/

### 4. Alternating Repetition

Unix pipelines: the filter programs repeat, and so do the streams of data between them. Both form strong centers.
One way of seeing the pipeline is to see the filters as primary. Another is to see the streams of data as primary.

More generally, [[Routine]]s and data alternate throughout the structure of a program. Data types form the space
"between" routines, since data are passed from routine to routine. I've seen too many programs
where programmers only thought about the routines, and the data was neglected. In a well-designed program, the
data is as coherent as the code that processes it. The code becomes _more_ coherent when the data is coherent.

In [[TestDrivenDevelopment]], the rhythm of writing a test and then writing the code to make it pass repeats and
alternates. Either the tests or the code can be viewed as primary; both are strong centers.

This property seems like a special case of Positive Space (below). Repetition is inevitable; it happens whenever it is necessary. It becomes
_Alternating_ Repetition only when both alternating sequences of centers are positive.

### 5. Positive Space

Functions/methods/classes are inward-looking. Parameter names, function names, and comments don't refer to the functions' callers. It's possible to understand each [[UnitOfCode]] because it is coherent, centered in itself, even though it is related to and supported by many other [[Center]]s.

> In all these cases, the positiveness of the space — what we might also call the convexity and compactness of the centers which form — is the outward manifestation of internal coherence in the physical system. —_The Phenomenon of Life_, p. 262

### 6. Good Shape

This is a very spatial property. I don't know of an analog in software. I am honestly not too sure how it's supposed to be
different from Positive Space (above).

### 7. Local Symmetries

Consider the following:

```js
// Example 1:
function foo() {
  if (someCondition) {
    return "a"
  }
  return "b"
}

// Example 2:
function foo() {
  if (someCondition) {
    return "a"
  } else {
    return "b"
  }
}
```

The addition of the `else` in Example 2 doesn't impact the meaning of the program, but
it does enhance its symmetry. This symmetry lets us read the code breadth-first, outside-in.
If we collapse the blocks in both examples, we see:

```js
// Example 1:
function foo() {
  if (someCondition) { ... }
  return "b"
}

// Example 2:
function foo() {
  if (someCondition) { ... }
  else { ... }
}
```

Only in Example 2 is it clear that the two branches are mutually exclusive.

In Go, sometimes we see the following pattern, which shuns even the asymmetry
of the `else` keyword, and makes `false` as primary as `true`:

```go
switch someCondition {
  case true: // ...
  case false: // ...
}
```

[[KatrinaOwen]] says to make similar things appear similar, so the important differences can stand out.
Symmetry is what remains when we make similar things more similar until all the unnecessary distinctions have been sublimated away. As [[ChristopherAlexander]] puts it:

> Complexity (in the bad sense) consists of distinctions which unnecessarily complicate a structure. To get simplicity, on the other hand, we need a process which questions every distinction. Any distinction which is not necessary is removed. To remove a distinction we replace it by a symmetry.

The [[FlockingRules]] work essentially by enhancing latent symmetries in the code until some parts are exactly duplicated; those parts can then be factored out.

### 8. Deep Interlock and Ambiguity

does an interface belong to its caller or its implementer?
or is it a meeting place for both?

Does data belong to its producer or its consumer? or both?

### 9. Contrast

In a poorly-designed program, the contrast between different parts is low. All the code has the same texture:
a mishmash of different stuff. Each file you look at has some of everything: a bit of SQL, a bit of math,
a sprinkling of HTML. Imagine a PHP app written by a college student in 2008.

[[SandiMetz]] has a technique she calls the [[SquintTest]]: you lean back and squint at the code, looking for
changes in shape and changes in color. The more coherence and consistency you see in each part, the better
the code is.

When concerns are separated, there is contrast between the parts. The view code looks very different from the database
access code. When you open a file, you can tell at a glance what type of thing it is, and know where it fits
in the architecture.

### 10. Gradients

When you look at the methods of a class or the functions in a module, there is usually a gradient from public/primary
to private/secondary.

When you read the tests for a module, there is a gradient from error cases to edge cases to central cases.

These gradients exist because of another gradient: human attention, as a function of the position of the scrollbar. We tend to start reading at the top of the file and scan downward. If we can't find what we're looking for, our attention is likely to drift. Good code acknowledges this by putting the stuff people  look for at the top.

### 11. Roughness

> An irregular world struggling to be regular always achieves a certain level of regularity which is interrupted by unusual configurations created by the very forces that produce the regularity as they act against a framework of three-dimensional constraints inherent in space. [...] The quality of roughness, far from being caused by inaccuracy or "sloppiness," instead occurs where there is a partial misfit between a very well-defined order and the space or configuration where it occurs. This forces an apparent irregularity,
not for its own sake but to create a greater regularity. 
> 
> —The Phenomenon of Life p. 279

To make each piece of a program coherent, we sometimes have to stitch them together a bit at the edges.

No matter how good our type system is, there will be invariants it can't express, so we have to have a few runtime assertions.
These "holes" in a program's fabric are unavoidable, but by choosing where to put them we can keep the program intelligible.

### 12. Echoes

self-similarity at different levels of scale

- services -> objects
- computers -> objects
- processes -> coroutines
- APIs -> APIs

### 13. The Void

> differentiation of minor systems almost always occurs in relation to the "quiet" of some larger and more stable system.

Innovation blooms when programming languages, operating systems, and other platforms change slowly, and are unopinionated, quiet, and "empty".

### Simplicity and Inner Calm

[[OccamsRazor]]

Unnecessary distinctions should be removed.

Code should not be duplicated.

Data should be normalized.

When data is normalized, simple, unduplicated code arises without effort.

### 15. Not-Separateness

Programs interact with other systems, both at runtime and during development. A library that flouts the norms of its programming language won't see much use, simply because it doesn't fit with the programs that exist or the mindset of the people working on them. Programs need not only to be comprehensible in the abstract but to be comprehensible through the tools (e.g. editors, debuggers) that programmers are actually using.

## A couple more programming-specific ones:

### 16. Shallow Hierarchy

levels of scale really applies to code that we can see or at least comprehend all at once, laid out in front of us.

hierarchies should be no deeper than necessary
- group data in structs—only when fields are present or absent together (when one would make no sense without the others)
- refactor to flatten call hierarchies. Deep hierarchies are hard to read, hard to follow.

### 17. Orthogonal Representation

type-driven design
orthogonal APIs
orthogonal UX (not railroaded)

## These are descriptive, not prescriptive

You can't just make things with the fifteen properties and expect them to be good.

But if we try to make our software useful, usable, and habitable, it _will_ develop these properties.