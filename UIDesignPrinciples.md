A list of visual design principles for software:

- Principle of the [[NullHypothesis]]: if two things are the same in some respect, make that correspond to a sameness in the UI.
  - ...and if they're different in some respect, make that correspond to a difference in the UI.
  - Examples:
    - Selected tabs and menu items should appear different from non-selected items, and similar to other selected items.
- [[PrincipleOfLeastMarking]]: the "common case" or default value of a variable should be represented as the visual variant that is the _least_ distinct from its environment. E.g. if only one item in a list can be selected at a time, the selected state should be marked by some distinction from the surrounding context (e.g. the background of the page). The unselected state should be _less_ differentiated.
  - In order for this to work, the environment has to be visible.
- [[PrincipleOfMaximalContrast]]: contrast should be as high as it can be, while keeping things visually comfortable.
- [[PrincipleOfRedundancy]]: information should be communicated via several redundant channels. E.g. icons should be distinguishable by shape, color, _and_ position. This maximizes accessibility, because some people will have an easier time distinguishing shapes, some will have an easier time distinguishing colors, and some will find it easier to remember positions.
- [[PrincipleOfEmptiness]]: empty states (e.g. an empty list or empty set) should be distinguished from loading/error states
- [[PrincipleOfUnfamiliarity]]: assume unfamiliarity with the interface and its concepts; do not require users to learn a new visual language to communicate with your software.
- [[PrincipleOfReversibility]]: in most cases, you can make mistakes reversible rather than trying to prevent them. Communicate to users that an action is reversible by using checkboxes, radio buttons, or dropdowns rather than buttons.
- [[PrincipleOfTrust]]: Trust the user with their own data. Don't put roadblocks in their path, like unnecessary validations or confirmation dialogs. In return, they'll trust your software (not to break or lose their data). Be worthy of that trust.
- [[PrincipleOfAttachment]]: Use an inset border to indicate that an element is attached to (or embedded in) its surroundings and cannot be moved or collapsed (e.g. short text inputs). Use an outset border to indicate that the element is free to move or change shape or size (e.g. some textareas, cards).
- [[PrincipleOfConvention]]: Maximize [[Thinginess]]: buttons should look like buttons; inputs should look like inputs.
- [[PrincipleOfConvexity]]: Use convexity to distinguish figures from the ground. Nonconvex shapes are significantly less thingy than convex ones. E.g. scrollbar thumbs have rounded ends to distinguish them from the track.
- [[PrincipleOfBoundedness]]: Orient the user by giving pages a clear structure. Elements like navigation headers, sidebars, forms, main content, etc. should be distinguished by borders or changes in color. More generally, if adjacent regions of the screen have different meanings or effects, they should be visually distinct.
  - One purpose of this principle is to establish a hierarchy of what controls what on a page and which things are grouped together. E.g. if an article has related metadata, the metadata should appear "within" the article and distinct from the rest of the content. If a nav element controls the rest of the page, it should appear distinct from what it controls.
- [[PrincipleOfFeedback]]: If a user takes an action, _something_ should change to tell them that it worked (or didn't).