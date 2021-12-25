A list of visual design principles for software:

- Principle of the [[NullHypothesis]]: if two things are the same in some respect, make that correspond to a sameness in the UI.
  - ...and if they're different in some respect, make that correspond to a difference in the UI.
  - Examples:
    - Selected tabs and menu items should appear different from non-selected items, and similar to other selected items.
- [[PrincipleOfLeastMarking]]: the "common case" or default value of a variable should be represented as the visual variant that is the _least_ distinct from its environment. E.g. if only one item in a list can be selected at a time, the selected state should be marked by some distinction from the surrounding context (e.g. the background of the page). The unselected state should be _less_ differentiated.
  - In order for this to work, the environment has to be visible.
- [[PrincipleOfMaximalContrast]]: contrast should be as high as it can be, while keeping things visually comfortable.
- [[PrincipleOfRedundancy]]: information should be communicated via several redundant channels. E.g. icons should be distinguishable by shape, color, _and_ position. This maximizes accessibility, because some people will have an easier time distinguishing shapes, some will have an easier time distinguishing colors, and some will find it easier to remember positions.

