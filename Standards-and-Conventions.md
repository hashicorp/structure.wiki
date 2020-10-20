# Naming Conventions

## Stylesheets
See [[Stylesheet Conventions | Stylesheet-Conventions]] for more details.

* [[Class Names | Stylesheet-Conventions#class-names]]: `.prefix[Block][_element][--modifier]`
* [[Custom Attributes | Stylesheet-Conventions#custom-attributes]]: `[prefix-attr-name]`
* [[Custom Elements | Stylesheet-Conventions#custom-elements]]: `[prefix-element-name]`
* [[Custom Properties | Stylesheet-Conventions#custom-properties]]: `--prefix[-elementName]-propertyName[--modifier]`
* [[Selector Order | Stylesheet-Conventions#selector-order]]: `<target>[<state>][<validity>][<focus>][<mouse>]`

## Sass Modules

**Rule of Thumb:** Private files are prefixed by one or more underscores.

1. Avoid file-based module names.
    * Use directory-based naming, instead.
        * **No:** `pds/foo.scss`
        * **Yes:** `pds/foo/index.scss`
2. Define a `__config.scss` for sharing functionality internally.
    * Module definition may change at any time (including breaking changes).
3. Define `utils.scss` to expose public functionality (optional).
    * Not all modules will expose public functionality.
    * Many may only expose enough to generate required CSS.
    * Avoid introducing backward-incompatible changes to exposed members.


```bash
pds/
  foo/
    __config.scss # private interface
    _partial.scss # isolated partial (best consumed within the module)
    index.scss    # module entry point
    utils.scss    # public interface
    reset.scss    # shared partial
    submodule/
      # ... (wash, rinse, repeat)
```

Item              | Access  | Example          | Consumption
----------------- | ------- | ---------------- | -----------
Config            | Private | `__config.scss`  | `@use 'pds/components/link/__config' as LinkConfig;`
Partial           | Private | `_base.scss`     | `@use 'pds/components/link/base';`
Shared Stylesheet | Public  | `reset.scss`     | `@use 'pds/components/link/reset';`
Entry             | Public  | `index.scss`     | `@use 'pds/components/link';`
Utils             | Public  | `utils.scss`     | `@use 'pds/components/link/utils' as Link;`


### Partials
Sass encourages the use of partials to break up monolithic stylesheets into manageable chunks.  It does so via a naming convention, in which you prefix the file name with an underscore (e.g., `_partial.scss`).  As a convenience, Sass makes the _first_ leading underscore of the physical file name optional when referencing it from from a stylesheet.

Both of the following would resolve to the same file:

* `@use 'partial';`
* `@use '_partial';`



### Config
The underscore prefix is useful for partials, however `@use 'config'` doesn't communicate if `config` is a partial or a private module that exposes low-level functionality. As such, private module configuration is defined using a double-underscore (a.k.a. "dunder") prefixed `__config.scss`.

1. It forces stylesheets to use _at least_ one underscore in module path.
    * Makes it obvious that you're consuming a private interface.
    * `@use '__config';` and `@use '_config';` both resolve to the same file.
    * `@use 'config';` fails to resolve, because Sass only makes the _first_ underscore optional (not both).
2. It visually differentiates private modules from other files, when browsing the file system.
    * Private files have at least one leading underscore in their name.
3. It's isolated from the module entry point.
    * Allows consuming stylesheets to take advantage of functionality _without_ generating CSS as a side effect.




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
