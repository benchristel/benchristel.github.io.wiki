There are sixteen types of [[Code]] in your application. Each fits in a different place in your architecture, and requires a different [[ConfidenceStrategy]].

## The Types of Code

| .                         | [[Procedure]]s | [[Object]]s | [[Function]]s | [[Data]]  |
| ------------------------- | -------------- | ----------- | ------------- | --------- |
| Glue ([[Controller]]s)    | 1. e.g. REST handlers, GraphQL resolvers, Redux thunks or sagas, some React components | 2. Stateful parsers | 3. Stateless parsers, validators, presenters | 4. framework config
| UI ([[View]]s)            | 5. eliminate!     | 6. React components and UI widgets with state | 7. Pure React components, text formatting functions | 8. HTML
| Domain Logic ([[Model]]s) | 9. eliminate!     | 10. eliminate! | 11. business logic | 12. domain types |
| Infrastructure            | 13. database, file, and network access. RNG. Time. | 14. ADTs, mutexes, iterators, streams | 15. lodash, ramda | 16. strings, numbers, etc. Immutable ADTs. |