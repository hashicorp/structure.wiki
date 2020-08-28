# Naming Conventions

## Stylesheets
See [[Stylesheet Conventions | Stylesheet-Conventions]] for more details.

* [[Class Names | Stylesheet-Conventions#class-names]]: `.prefix[Block][_element][--modifier]`
* [[Custom Attributes | Stylesheet-Conventions#custom-attributes]]: `[prefix-attr-name]`
* [[Custom Elements | Stylesheet-Conventions#custom-elements]]: `[prefix-element-name]`
* [[Custom Properties | Stylesheet-Conventions#custom-properties]]: `--prefix[-elementName]-propertyName[--modifier]`
* [[Selector Order | Stylesheet-Conventions#selector-order]]: `<target>[<state>][<validity>][<focus>][<mouse>]`

## Sass Modules
TBD...

## JavaScript

[TODO: break up into separate sections or separate page]

type            | format
--------------- | ---------------------
variable        | `lower_snake_case`
constant        | `ALL_CAPS_SNAKE_CASE`
function/method | `lowerCamelCase` (e.g., `function doSomething () { ... }`, `{ doSomething: function () { ... } }`)
class/module    | `UpperCamelCase` (e.g., `import Foo from 'foo';`, `class Bar extends Foo {}`)
private member  | `_*` (e.g., `_private_var`, `_privateFunction`, `{ _privateMethod: () => { ... } }`)


## Storybook Sources

```javascript
import Parent from "path/to/parent.stories.js";

const CONFIG = { 
  ...Parent,
  title: `${Parent.title} / Child Title`, // [4]
};

const story_number_one = () => { /* ... */ };
const story_number_two = () => { /* ... */ };

// [1] 
export {
  CONFIG as default, // [2]
  
  story_number_one, // [3]
  story_number_two,
};
```

1. "Revealing Module" pattern - all exports should be in one place (at the bottom of the module).
2. `CONFIG` is an actual constant, so name it as such using the `ALL_CAPS` format.
3. stories are false constants, name them as you would a local/`let` variable using the `lower_snake_case` format.
4. Reuse "parent" hierarchical configurations to reduce duplication of story hierarchy definitions.