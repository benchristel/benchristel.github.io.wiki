I use the following terms to refer to callable units of code:

- Routine
  - A section of code that can be [[Call]]ed.
- [[Procedure]]
  - A routine that depends on or modifies process-external state (i.e. makes [[SystemCall]]s).
  - If a procedure does not [[Access]] any in-process [[State]], its [[ProcedureClosure]]s are [[Value]]s.
- [[Method]]
  - A routine that [[Access]]es process-internal [[State]]
- [[Function]]
  - A [[Nilpotent]], [[ReferentiallyTransparent|ReferentialTransparency]] routine that operates on [[Value]]s and does not refer to any state.
- [[Constructor]]
  - A [[Nilpotent]], Non-[[ReferentiallyTransparent|ReferentialTransparency]] routine that takes [[Value]] arguments, returns an [[Object]], and does not refer to any [[State]].
- [[Instrument]]
  - A routine that technically makes [[SystemCall]]s, but none that feed back into the logic of the program. For example,
    an [[Instrument]] might [[Log]] to a file or measure performance.

The types of routines vary in their [[Capabilities|CodeCapability]].

Note that all of these terms refer to static/source-code entities. A [[Closure]] is a runtime instantiation of a routine in which [[FreeVariables]] of the routine are resolved by its enclosing [[LexicalScope]].  We can thus speak of [[ProcedureClosure]]s, [[MethodClosure]]s, and [[FunctionClosure]]s. There can be many different closures in a process that originate from the same routine.
