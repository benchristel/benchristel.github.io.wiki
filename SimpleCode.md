The word **simple**, applied to code, is often a [[SynonymForGood]]—that is, it often means little more than "understandable" (or sometimes "efficient"). I have a somewhat more precise definition.

By "simplicity", I mean the kind of simplicity demanded by [[OccamsRazor]]. Code is simple when it contains no extraneous non-uniformities or "wrinkles". In simple code, every wrinkle is necessary; smoothing out any wrinkle would have some demonstrable bad effect on the code's [[Behavior]]. Ideally, there should be [[UnitTest]]s that actually demonstrate this.

## Complications

- A statement is more complicated than the absence of a statement.
- A parameter reference is more complicated than a constant reference.
- A variable reference is more complicated than a parameter reference.
- A conditional expression is more complicated than an unconditional one.
- Recursion is more complicated than the absence of recursion.
- A type with more possible values is more complicated than a type with fewer.