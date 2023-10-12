# Editorial style guide

When writing documentation for components and add-ons, please stick to the guidelines on this page where possible.

The Rivet documentation style guide is based on the [UITS editorial style guide](https://kb.iu.edu/d/styl).

## Team name

- "Design Systems", not "Design System"
- Do not capitalize "team"
    - ✅ : "The Design Systems team is hosting a pizza party."


## Stylization

- Use "HTML"
- Use "CSS"
- Use "Sass", not "SASS"
- Use "JavaScript", not "Javascript" or "JS"
- Use "px" and "rem", not "PX" or "REM"
    - Do not include a space between a unit of measure and its value
        - 🚫 : 25 px
        - ✅ : 25px

## Addressing the reader

- Use "you", not "a developer" or "developers"
    - 🚫 : "Width utilities allow a developer to constrain the width of a form field."
    - ✅ : "Width utilities allow you to constrain the width of a form field."

## Nomenclature

- "Rivet" is unnecessary when describing a component or set of utilities in the context of Rivet documentation
    - 🚫 : "Use the Rivet width utilities to constrain an element's width."
    - ✅ : "Use the width utilities to constrain an element's width."
- "component" should be lowercase
- Include the word "component" the first time a component's name is mentioned in a paragraph; it can be left off in subsequent mentions
    - ✅ : "Use a box component to visually group related content. You can apply custom styles to a box."
- Use the indefinite article "a" to refer to a component
    - 🚫 : "Use the box component to group content."
    - ✅ : "Use a box component to group content."
    - _Exception: Use the definite article "the" when referring to bug fixes or enhancements made to "the X component"_
- Use the definite article "the" to refer to a collection of utility classes
    - ✅ : "the flex utilities"
- "variant", not "variation"
- "application", not "app"
- "documentation", not "doc" or "docs"
- "navigation", not "nav"
- Avoid shortening words generally
- CSS classes are "added", not "attached" or "applied"

## Titles and summaries

- Use sentence case for titles and summaries
    - 🚫 : "Using the Calendar Datepicker"
    - ✅ : "Using the calendar datepicker"
- Component summary text should be imperative statements that start with a verb
    - 🚫 : "These utilities make it easy to show or hide content depending on screen size"
    - ✅ : "Show or hide content depending on screen size"
- Do not include periods at the end of titles or summaries
- Do not include the word "variant" in subheadings:
    - 🚫 : "Compact box variant"
    - ✅ : "Compact box"

## Code

Wrap the following items in `code` tags:

- Rivet version numbers, such as `1.7.0`
- HTML elements
    - Do not include `<>` around an element name by itself in running text
        - 🚫 : `<div>`
        - ✅ : `div`
    - Include `<>` around an HTML element in running text with attributes, such as `<div class="rvt-p-all-xxl">`
- CSS class names or parts of class names
    - Include the leading `.` for full CSS class names, such as `.rvt-sr-only`
- CSS properties
    - Do not include the trailing `:` in CSS property names
- Sass variable names
    - Include the leading `$` for Sass variable names, such as `$width-xl`
- JavaScript variables, class names, functions, methods, and custom events
    - Include `()` after JavaScript function and method names, such as `init()`
    - Do not include the leading `.` for JavaScript method names
- Filenames or file paths
- Do not put units of measurement in `code` tags