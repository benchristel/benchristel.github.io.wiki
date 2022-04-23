See also the page on [[Center]]s.

## [[ChristopherAlexander]]'s Fifteen Properties of Living Structure

### Levels of Scale
token -> statement -> routine -> class -> module

### Symmetry

`switch` branches
`if` `else` (structured programming)

```
switch (a(boolean)) {
  case true: // ...
  case false: // ...
}
```

The [[FlockingRules]] work essentially by enhancing latent symmetries in the code until some parts are exactly duplicated; those parts can then be factored out. What's left is often some kind of alternating repetition (e.g. a switch statement)

### Shallow Hierarchy
levels of scale really applies to code that we can see or at least comprehend all at once, laid out in front of us.

hierarchies should be no deeper than necessary
- group data in structs—only when fields are present or absent together (when one would make no sense without the others)
- refactor to flatten call hierarchies. Deep hierarchies are hard to read, hard to follow.

### Boundaries
> the boundary must at the same time be distinct from the center being bounded, must keep this center distinct and separate from the world beyond it, and yet also have the capacity of uniting that center with the world beyond the boundary. Then the boundary both unites and separates. In both ways, the center that is bounded becomes more intense.

anti-corruption layer
parse, don't validate
functional core, imperative shell
interfaces, dependency inversion

Code is intensified by the boundary because then it can have better shape: a more cohesive purpose, uncontaminated by the concerns of things external to itself. But the boundary is also quite literally the thing that connects the bounded code to the world outside.

I honestly am not completely sure how Alexander's words above about uniting and separating apply to art and architecture. But I am very sure that they apply to software.

Shared boundary object — Tracker backlog (cite Todd's research)

### Strong Centers
"A program needs a formal mathematical model at its core" —approximate quote, find attribution

Something should be at the _center_ of a program—the thing around which the other components revolve.

> The entire design sets up a vector field so that every point has the property that from that point the center is in a certain direction: one direction is going to the center, and another is going out away from it. As a result, the whole visual field is oriented towards the center, and the field feels centered.

In a typical Rails app, the center is the database. We have a sense that HTTP requests come in at the "edge" and control moves inward through the controller, model, and database, and finally data is returned from the database to the model and back to the controller and the view.

The database is the core of the application; the other parts refer to it (often indirectly) and support it and serve it. If the code were lost and only the database survived, the system would still retain some degree of its wholeness. But lose the database, and the other parts become meaningless.

In a "functional core, imperative shell" architecture, the center is the domain model, expressed as data types and the operations on those types. Interactions with the database happen on the periphery.

The domain model is the center of the application; the other parts refer to it and support it and serve it. If everything else were lost and only the domain model survived, the software would still retain a degree of its wholeness. But lose the domain model, and nothing else makes sense.

In Druthers 3.0, Gavin and I made a CRDT model the center of the program. Other parts of the program are, by necessity, acutely aware of the details of this model and the valid ways of interacting with it. Despite this arguable compromise of the design (OO proponents would probably like the data representation to be a bit more isolated from its clients) the program is extremely robust in the ways we wanted it to be; there are no race conditions that lead to bad states, which is an important property for a peer-to-peer, offline-first app to have.

### Good Shape
Functions/methods/classes are inward-looking. Names and comments don't refer to their callers. It's possible to understand the thing because it is coherent, centered in itself, even though it is related to and supported by many other centers.

### Orthogonal Representation
type-driven design
orthogonal APIs
orthogonal UX (not railroaded)

### Echoes
self-similarity at different levels of scale
services -> objects
computers -> objects
processes -> coroutines
APIs -> APIs

### The Void
in a good design, emptiness becomes interesting and powerful. Functions like `noop` and `identity`  are useful and actually used; `null` means something; the null object pattern may be used. An implementation of an interface with trivial methods may be good for something.

`echo` by itself, seems so trivial as to be nearly useless. But it's useful not only for printing output in scripts but for creating a file containing text typed on the command line: `echo contents > /tmp/foo`

`/dev/null`

### Simplicity and Inner Calm
Unix's Rule of Silence. Often the best thing to say is nothing.

When data is normalized, the right algorithms arise without effort.

Distinctions should only be introduced when they are a net help.

This is not a call to austere minimalism: including everything that helps is just as important as leaving out what doesn't.

### Deep Interlock and Ambiguity
does an interface belong to its caller or its implementer?
or is it a meeting place for both?

### Roughness

> An irregular world struggling to be regular always achieves a certain level of regularity which is interrupted by unusual configurations created by the very forces that produce the regularity as they act against a framework of three-dimensional constraints inherent in space. [...] The quality of roughness, far from being caused by inaccuracy or "sloppiness," instead occurs where there is a partial misfit between a very well-defined order and the space or configuration where it occurs. —The Phenomenon of Life p. 279

### Not-Separateness
Programs interact with other systems, both at runtime and during development. A library that flouts the norms of its programming language won't see much use, simply because it doesn't fit with the programs that exist or the mindset of the people working on them. Programs need not only to be comprehensible in the abstract but to be comprehensible through the tools (e.g. editors) that programmers are actually using.

## These are descriptive, not prescriptive

You can't just make things with the fifteen properties and expect them to be good.

But if we try to make our software useful, usable, and habitable, it _will_ develop these properties.