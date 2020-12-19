I use the following terms to refer to units of executable code:

- Routine
  - A section of code that can be called.
- [[Procedure]]
  - A routine that depends on or modifies process-external state
- [[Method]]
  - A routine that depends on or modifies process-internal state
- [[Function]]
  - A routine that does not refer to any state

The types of routines vary in their [[Capabilities|CodeCapability]].

Note that all of these terms refer to static/source-code entities. A [[Closure]] is a runtime instantiation of a routine in which [[FreeVariables]] of the routine are resolved by its enclosing LexicalScope.  We can thus speak of [[ProcedureClosure]]s, [[MethodClosure]]s, and [[FunctionClosure]]s. There can be many different closures in a process that originate from the same routine.
