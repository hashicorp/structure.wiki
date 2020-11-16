# JavaScript Conventions


## Naming

member          | format
--------------- | ------
variable        | `lower_snake_case`
constant        | `ALL_CAPS_SNAKE_CASE`
function/method | `lowerCamelCase` | `function doSomething () { ... }`, `{ doSomething: function () { ... } }`
class/module    | `UpperCamelCase` | `import Foo from 'foo';`, `class Bar extends Foo {}`
private member  | `_*` | `_private_var`, `_privateFunction`, `{ _privateMethod: () => { ... } }`


### Variable and Property Names
**Format:** `lower_snake_case`

```javascript
let search = 'Chuck Norris'
let location_data = {
  url: 'https://example.com/people',
  path_arguments: [
    'search=${search}',
  ],
}
```

### Constant Names
**Format:** `ALL_CAPS_SNAKE_CASE`

```javascript
let PI_APPROX = 3.14
let BASE_URL = 'https://example.com'
```

### Function Names
**Format:** `lowerCamelCase`
* reduces confusion with variable names
* recommend using a `verbNoun` format to communicate action

```javascript
let circle = {
  r: 1,
  calculateArea() {
    let result = Math.PI * Math.pow(this.r, 2)
    return result
  },
}

function getCircumference({ r }) {
  let result = 2 * Math.PI * r
  return result
}
```

### Class Names
**Format:** `UpperCamelCase`

```javascript
class Circle {
  constructor(r) {
    // public property
    this.radius = r
    
    // "private" property
    this._initial_radius = r
  }
  
  getArea() { 
    // ...
  }
  
  getCircumference() {
    // ...
  }
}

let circle = new Circle(1) // { radius: 1, _initial_radius: 1 }
circle.getArea() // 3.14159
circle.getCircumference() // 6.28318
```


### Module Names
**Format:** `UpperCamelCase`

* Modules are very similar to classes (but with truly "private" members), so they have the same naming convention.

```javascript
import Foobar from './foobar.js'
import * as Utils from './utils.js'
```


### Private Members
**Classes/Objects:** `_*`
**Modules:** n/a (all members are private by default unless `export`ed)

#### Examples

```javascript
// all module members are "private" unless exported
let private_var = 'some value'

export const anobject = {
  /* 
    "private" but still accessible as Foobar._private_property
    
    More to communicate to consumer that the property name 
    and/or value may change without warning.
  */
  _private_property: 'super secret',
  
  
  /*
    "getter" for a dynamic property 
    
    Foobar.anobject.public_property
  */
  get public_property() {
    return _private_property
  },
}

/* consumed as Foobar.public_variable */
export const public_variable = private_var
```



## YUIDoc
`ember-cli-storybook` makes use of JavaScript comments to generate JSON metadata during the `ember build` phase, so that Storybook can load it at run time.  Comments are written using the [YUIDoc format](https://yui.github.io/yuidoc/syntax/index.html) (which is very similar to JSDoc syntax), but has some extra tags available (via [`ember-cli-addon-docs-yuidoc`](https://github.com/ember-learn/ember-cli-addon-docs-yuidoc/#usage)) to provide Storybook with useful metadata.

**Classes**
- `@field` (alias for `@property`)
- `@accessor` for native getters/setters (requires adding the `@set` tag)
- `@computed` for Ember computed values (assumes that a setter exists)

**Components**
- `@yield` (applied to the class itself)
- `@argument` represents an argument passed into the component (e.g., `<MyComponent @argname={{argValue}} />`)
- `@class` (required to pair Storybook data with the Ember-generated JSON metadata)

```javascript
/**
 * @class FoobarComponent
 * @yield {Hash} hash
 * @yield {number} hash.foo
 */
export default class extends Component {
  /**
   * @argument baz
   * @type {number}
   */
  baz: -1
}
```
