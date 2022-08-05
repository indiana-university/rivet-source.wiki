# Coding guidelines

When writing code for use with Rivet, please follow the guidelines on this page.

## HTML

- All markup must be [valid HTML5](https://validator.w3.org/#validate_by_input)
- Use [semantic HTML elements](https://developer.mozilla.org/en-US/docs/Glossary/Semantics#Semantics_in_HTML) to represent content when possible
- Use [Accessible Rich Internet Applications (ARIA) attributes](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA) when you're unable to appropriately describe your content using semantic HTML elements 
- Use 2 spaces for indentation
- Use lowercase tags (`<h1>` not `<H1>`)

## CSS and Sass

Many of these guidelines are borrowed from [Airbnb's coding style guide](https://github.com/airbnb/css/blob/master/README.md).

- Use CSS3
- Use the [block-element-modifier (BEM) naming methodology](https://css-tricks.com/bem-101/) for CSS classes
- Prefer dashes over camelCase for class names
- Prefer dashes over underscores in class names except when using underscores to match the BEM naming convention
- Use 2 spaces for indentation
- Do not use ID selectors
- When using multiple selectors in a rule declaration, put each selector on its own line
- Put one space before the opening brace `{` in rule declarations
- Put one space after, but not before, the `:` character in a CSS rule
- Put a semicolon `;` after each CSS rule in a declaration, including the last rule
- Put the closing brace `}` of rule declarations on its own line
- Put blank lines between rule declarations
- Use [Rivet Sass variables](https://v2.rivet.iu.edu/docs/design-tokens/) for color and spacing where possible (if you are [using Rivet Sass](https://v2.rivet.iu.edu/docs/getting-started/using-rivet-sass/))

```css
.css-rule {
  display: block;
  position: relative;
}

.another-css-rule,
.more-css-rules {
  color: $color-blue;
  width: 100%;
}
```

## JavaScript

- Use [JavaScript Standard Style](https://standardjs.com/)
- Use [JSDoc](https://jsdoc.app/) to annotate your code
- Use `data` attributes instead of CSS classes to target your component's DOM elements with JavaScript. CSS classes should not be used to determine a component's behavior or manage its state.

## Comments

Use comments as often as you can, especially if the reason for a particular block of CSS or JavaScript you've written needs additional context that can't easily be communicated by the code itself.

- Prefer CSS (not Sass) multi-line comments anywhere that actual CSS will be compiled/output. Use Sass-style comments (`//`) in code that doesn't output any actual CSS (variables, mixins, functions, etc)
- Use lots of white space in your comments. It makes code easier to scan and comments easier to read. Comment blocks should have at least one blank line above and below them.
- Break comments that exceed 80 characters on to new lines

```css
/**
 * This is a really nice comment that helps other people.
 */

.css-rule {
  display: block;
}
```