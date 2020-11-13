# Stylesheet Conventions

* [Class Names](#class-names) - Associates markup with styles in a stylesheet.
* [Custom Attributes](#custom-attributes) - Communicates state via markup, providing semantic CSS selectors.
* [Custom Elements](#custom-elements) - Defines custom semantic document structure.
* [Custom Properties](#custom-properties) - Provides configuration hooks for UI customization and accessibility overrides.
* [Selector Order](#selector-order) (recommendation)

## Class Names
CSS classes are meant to associate markup with styles in a stylesheet.

**NOTE:** Avoid using CSS classes to communicate logical state (if JS is required to update element attributes, it's likely a logical state)

```css
/* Block or Modifier must be present */
.prefix[-camelBlock][__camelElement][--camelModifier]
```

* One of the following must be present:
    * Block
    * Modifier
* Helper classes should not be limited to a specific block or element.

Example                  | Prefix | Block  | Element  | Modifier       | Note
------------------------ | ------ | ------ | -------- | -------------- | -----
`.pds-fooBar`            | pds    | fooBar |          |                |
`.pds-fooBar__wizzBang`  | pds    | fooBar | wizzBang |                | 
`.pds-fooBar--fizzBuzz`  | pds    | fooBar |          | fizzBuzz       | block/component modifier (a.k.a. "variant")
`.pds--visuallyHidden`   | pds    |        |          | visuallyHidden | global modifier class (a.k.a. "helper class")

The reason for this convention is to avoid confusion with custom element names, which follow strict kebab-case naming based on [w3c specs](https://html.spec.whatwg.org/multipage/custom-elements.html#valid-custom-element-name).  Otherwise, `.pds-foo-bar` (class name) could easily be confused with `pds-foo-bar` (custom element) when viewing stylesheets. (If a developer can have trouble with a missing/extra semicolon, then it's likely that they'd have trouble with a leading period, too.)

(Note: we _currently_ don't use custom elements, but this convention supports the possibility.)

## Custom Attributes

Custom attributes are required to communicate logical state of an element/component.

1. Avoid using custom attributes for the purposes of applying base component styles.
2. Custom attributes should be used in conjunction with CSS classes to apply visual variation of base component styles.

Custom Attributes should adhere to the following format:

```css
[prefix-state]
```
Example         | Prefix | State
--------------- | ------ | -----
`[pds-invalid]` | pds    | invalid
`[pds-dirty]`   | pds    | dirty
`[pds-touched]` | pds    | touched
`[pds-changed]` | pds    | changed


## Custom Elements
This only applies to custom elements defined via the Custom Elements v1 API.

```css
prefix-element-name
```

1. Strive to stay close to ARIA roles. (e.g., `role="tablist"` should equate to `<pds-tablist>` instead of `<pds-tab-list>`)
2. Avoid camelCase naming (CSS and HTML are case insensitive).


_examples:_

```css
pds-tabset
pds-drawer
pds-modal
```



## Custom Properties

CSS Custom Properties should follow the EPM naming convention.

EPM stands for **E**lement, **P**roperty, **M**odifier


_FORMAT_:

```css
--prefix[-camelElement]-camelProperty[--camelModifier]
```

Example                               | Element    | Property           | Modifier
------------------------------------- | ---------- | ------------------ | -----
`--pds-borderRadius`                  |            | `border-radius`    | 
`--pds-textInput-backgroundColor`     | text input | `background-color` | 
`--pds-textInput-color`               | text input | `color`            |
`--pds-textInput-boxShadow`           | text input | `box-shadow`       |
`--pds-textInput-boxShadow--disabled` | text input | `box-shadow`       | `:disabled`


_PARTS:_

0. **--** (double hyphen)
    * CSS custom properties **must** begin with a double hyphen, per [the spec](https://www.w3.org/TR/css-variables-1/#defining-variables).
1. **`prefix`**
    * likely always `pds`
    * helps prevent naming collisions with 3rd party CSS custom properties
2. _`-camelElement`_ (optional)
    * begins with a single hyphen (`-`)
    * e.g., `--pds-borderRadius: 42px;` (global `border-radius` value)
3. **`-camelProperty`**
    * begins with a single hyphen (`-`)
    * lowerCamelCase equivalent of the associated CSS property (should match JavaScript `style.*` properties)
        * `border-radius` becomes `borderRadius`
        * `font-family` becomes `fontFamily`
        * `line-height` becomes `lineHeight`
        * etc.
4. _`--camelModifier`_ (optional)
    * begins with a double hyphen (`--`)
    * most likely useful for variations of a property
        * `backgroundColor--disabled`
        * `borderColor--invalid`
        * etc.



## Selector Order

**NOTE**: This is a recommendation, not a hard requirement.  The selector order is a result of past experiences and is designed to keep selectors in a relatively consistent order of importance/specificity.

```
<target>[<state>][<validity>][<focus>][<mouse>]
```

- `<state>`
    - cardinality: 0-*
    - priority:
        1. Semantic States (recommended)
            1. `:enabled`
            2. `:disabled`
            3. `:indeterminate` (can only be changed via JS)
            4. `:checked`
        2. Other
            1. `[disabled]`
            2. `.*-indeterminate`
            3. `[checked]`
- `<validity>`
    - cardinality: 0-*
    - priority:
        1. Semantic States (recommended)
            1. Requirement
                1. `:optional` (implied, if not `:required`)
                2. `:required`
            1. Validity
                1. `:valid`
                2. `:invalid`
        2. Visual States
            1. Requirement
	             1. `.*-optional`
	             2. `.*-required`
            2. Validity
                1. `.*-valid`
                2. `.*-invalid`
        3. Mocked Validity
            1. `.mock-valid`
            2. `.mock-invalid`
- `<focus>`
    - cardinality: 0-1
    - triggered by either:
        - keyboard navigation
        - mouse `click`
    - priority:
        1. User
            1. `:focus`
        2. Mocked
            1. `.mock-focus`
- `<mouse>`
    - cardinality: 0-*
    - priority:
        1. User
            1. `:hover`
            2. `:active`
        2. Mocked
            1. `.mock-hover`
            2. `.mock-active`
