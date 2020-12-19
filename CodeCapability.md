The capabilities of a [[UnitOfCode]] comprise:

- the set of effects that might occur as a result of running the code
- the set of external [[Variables|Variable]] that might affect the code's behavior

Examples of capabilities include:

- [[Access]] to [[Variables|Variable]] in an enclosing [[LexicalScope]]
- [[Access]] to [[Variables|Variable]] passed by reference
- Throwing exceptions
- File IO
- Network IO
- Reading the system date/time

The concept of capability does not imply any particular level of granularity. I've found it useful to distinguish four levels of capability:

- [[Access]] to global state, whether [[Process]]-internal or process-external (e.g. a [[Procedure]])
- [[Access]] to non-global state from an enclosing [[LexicalScope]] (e.g. a [[Method]])
- Pure [[Function]]s

The concept of capability implies a [[LargerContext]] in which a [[Process]] evolves.