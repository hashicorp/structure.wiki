This page will be updated as best practices are identified.

<!-- TOC -->
* [Guidelines](#guidelines)
  * [Buttons](#buttons)
  * [Links](#links)
* [Glossary](#glossary)
* [Resources](#resources)
<!--/TOC -->

## Guidelines

### General
0. Prefer semantic HTML elements over custom solutions
    * Anti-patterns:
        * `<div>` styled and wired up to act like a `<button>`

### Buttons

0. Avoid styling buttons to look like another component
    * Buttons should look like buttons
    * Anti-patterns: 
        * Buttons that look like links
1. Buttons should be used to trigger an action (not navigation)
    * Anti-patterns: 
        * Button that looks like a link navigates away from current url/route, when pressed.

#### Resources
* ["Disabled buttons suck"](https://axesslab.com/disabled-buttons-suck/) (axesslab)

### Links

0. Avoid styling links to look like another component
    * Links should look like links
    * Anti-patterns: 
        * Links that look like buttons
1. Avoid adding `@click` event listeners to `<LinkTo>`
    * Use a `<button>`, instead.
    * Anti-patterns: 
        * A link that looks like a button triggers an action (e.g., opens a dialog)
2. Avoid "disabling" links
    * Consider hiding the link, instead.

## Glossary

* **Press**: hardware-agnostic term representing user interaction with an element
    * (alias for "click", "tap", "touch", etc.)

## Resources
* [ARIA in HTML](https://www.w3.org/TR/html-aria/) (w3c) -- HTML element to ARIA property mapping
* [Basic Form Hints](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/forms/Basic_form_hints) (MDN; ARIA)
* [Forms](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/forms) (MDN; ARIA)
* [HTML5 Accessibility](https://www.html5accessibility.com/) -- browser support for HTML5 features
* ⭐[WCAG quick ref](https://www.w3.org/WAI/WCAG21/quickref/)
* ⭐[Web Accessibility Tutorials](https://www.w3.org/WAI/tutorials/) (w3c, WAI)

### [A11yproject](https://a11yproject.com)
* [Accessibility Checklist](https://a11yproject.com/checklist/)
* [Accessibility Resources](https://a11yproject.com/resources/)


### [WebAIM](https://webaim.org/)
* ["Creating Accessible Forms"](https://webaim.org/techniques/forms/)
* ["CSS in Action: Invisible Content Just for Screen Reader Users"](https://webaim.org/techniques/css/invisiblecontent)
* ["Semantic Structure"](https://webaim.org/techniques/semanticstructure/)
* ["Using VoiceOver to Evaluate Web Accessibility"](https://webaim.org/articles/voiceover/)
