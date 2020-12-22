A value is a glob of data and/or code that...

- is [[Immutable]]
- is indistinguishable from any [[Equal]] value, and is [[Equal]] to any indistinguishable value.

A value `v1` is *indistinguishable* from another `v2` if, for any [[Procedure]] `p` that does not depend on the pointer identity of the values, the following calls are equivalent: `p(v1, v2)`, `p(v2, v1)`, `p(v1, v1)`, `p(v2, v2)`.

Expressions that operate on and return values are [[ReferentiallyTransparent|ReferentialTransparency]]
