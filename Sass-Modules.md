# Sass Modules

DRAFT!

## File Structure

* single component (e.g., Button, Input, Icon, etc.)
* parent/child components (e.g., App, App/Header, App/Footer, etc.)
* `_config.scss` - defines the low-level parts for building CSS
  * `@use "config";` should NEVER generate CSS output
* `index.scss` - pulls in `_config.scss` and other sub-components in order to generate CSS output
  * `@use "input";` should ALWAYS generate CSS output

## Index
TBD...


## Config

* `apply` (required)
  * named after the CSS [`@apply` proposal](http://tabatkins.github.io/specs/css-apply-rule/#defining)
  * Encapsulates the root CSS selector for a given component (which should be applied via an associated Ember component)
* `appearance` (required)
  * generates full appearance styles for the given component
  * you can define additional mixins to break this up if needed
* `layout` (optional)
  * generates CSS for the purposes of layout only
  * likely a subset of `appearance` styles
  * you can define additional mixins to break this up if needed


The component configuration should define everything necessary to generate CSS in an external Sass file.

The reason for this update is to support faster composition of CSS using existing styles.  The `_config` file contains everything you need to generate CSS, but it doesn't actually generate CSS on its own.  The `index` file is the Sass module entry point and should `@use` or `@import` modules for the purposes of generating CSS output.

This abstraction centralizes the component style definitions so that composition and customization is much easier.  

For example, I could define a bespoke custom form field as follows.

```scss
@use "pds/components/input/config" as Input;
@use "pds/components/button/config" as Button;

.myCustomInputField {
  @include Input.apply {
    /* custom styles for an Input component */
  }

  @include Button.apply {
    /* custom styles for a Button component */
  }
 
  ...
}
```

As long as the template makes use of the Ember components, this styling will never break in a host application.  If the CSS selector has to be changed for any reason, it would only require updating the component template and the `apply` mixin, and all existing host styles will continue to work.
