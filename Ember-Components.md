_(Work in Progress)_

## General Guidelines

### Keep components simple
Composition of larger components inherits the complexity of their sub-components.  Keeping components simple, minimizes complexity throughout all components they are composed within.



## Opinionated Guidelines
These guidelines have not been vetted out.  Take them with consideration, but do not feel obligated to adhere to them.

### Avoid component arguments that purely modify appearance
(e.g., `@size="..."` to modify dimensions)

This makes it difficult to debug styles across the system/app, because definitions may exist in markup, JavaScript, _or_ CSS.  Most components should adapt to their contextual surroundings (e.g., scaling to contextual font-size).  Overrides to adaptive behavior should be codified in CSS, so that styling is scoped to the component that require the override.


### Avoid components that are purely for layout
(e.g., `<Grid>`, `<Row>`, `<Column>`, etc.)

* Markup should be for semantic structure.
* Layout should be handled in CSS.