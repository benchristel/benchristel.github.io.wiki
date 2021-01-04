I use the following terms to refer to callable units of code:

- Routine
  - A section of code that can be [[Call]]ed.
- [[Procedure]]
  - A routine that depends on or modifies process-external state (i.e. makes [[SystemCall]]s).
  - If a procedure does not [[Access]] any [[FreeVariable]]s, its [[ProcedureClosure]]s are [[Value]]s.
- [[Method]]
  - A routine that takes and returns [[Value]]s and does not make [[SystemCall]]s, but [[Access]]es [[FreeVariable]]s.
- [[Transmogrifier]]
  - A routine that takes [[Object]]s, returns nothing, does not make [[SystemCall]]s, and does not [[Access]] [[FreeVariable]]s.
  - [[TransmogrifierClosure]]s are [[Value]]s.
- [[Function]]
  - A [[Nilpotent]], [[ReferentiallyTransparent|ReferentialTransparency]] routine that operates on [[Value]]s and does not refer to any state.
- [[Constructor]]
  - A [[Nilpotent]], Non-[[ReferentiallyTransparent|ReferentialTransparency]] routine that takes [[Value]] arguments, returns an [[Object]], and does not refer to any [[State]].
- [[Instrument]]
  - A routine that technically makes [[SystemCall]]s, but none that feed back into the logic of the program. For example,
    an [[Instrument]] might [[Log]] to a file or measure performance.

&nbsp;    | Proc. | Method | Transmog. | Func. | Cons. | Inst.
--------- | ----- | ------ | --------- | ----- | ----- | -----
Nilpotent | No    | No     | No        | Yes   | Yes   | No\*
Ref. Transparent | No | No | No        | Yes   | No    | No\*
Args      | Any   | Value  | Any       | Value | Value | Value
Returns   | None  | Value  | None      | Value | Object | None
Accesses Free Vars | No | Yes | No | No | No | ?
Accesses Free Consts | Yes | Yes | Yes | Yes | Yes | Yes
Closures are Values | Yes | No | Yes | Yes | Yes | ?
Closures are Objects | No | Yes | No | No | No | ?
Inlinable | Yes | No | Yes | Yes |


The types of routines vary in their [[Capabilities|CodeCapability]].

Note that all of these terms refer to static/source-code entities. A [[Closure]] is a runtime instantiation of a routine in which [[FreeVariables]] of the routine are resolved by its enclosing [[LexicalScope]].  We can thus speak of [[ProcedureClosure]]s, [[MethodClosure]]s, and [[FunctionClosure]]s. There can be many different closures in a process that originate from the same routine.

## State Interactions

The ways in which a routine can interact with [[State]] are:

- making [[SystemCall]]s.
- [[Access]]ing [[ProcessGlobalState]].
- receiving [[Object]]s as parameters.
- returning [[Object]]s.
- accessing [[LocalState]] in its enclosing lexical scope.
