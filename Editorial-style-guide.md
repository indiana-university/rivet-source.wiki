# Editorial style guide

When writing documentation for components and add-ons, please stick to the guidelines on this page where possible.

## Stylization

- Use "HTML"
- Use "CSS"
- Use "Sass" not "SASS"
- Use "JavaScript", not "Javascript" or "JS"
- Use "px" and "rem", not "PX" or "REM"
    - Do not include a space between a unit of measure and its value
        - **Bad example**: 25 px
        - **Good example**: 25px

## Addressing the reader

- Use "you", not "a developer" or "developers"
    - **Bad example**: "Width utilities allow a developer to constrain the width of a form field."
    - **Good example**: "Width utilities allow you to constrain the width of a form field."

## Nomenclature

- "Rivet" is unnecessary
    - **Bad example**: "Use the Rivet width utilities to constrain an element's width."
    - **Good example**: "Use the width utilities to constrain an element's width."
- "component" should be lowercase
- Include the word "component" the first time a component's name is mentioned in a paragraph; it can be left off in subsequent mentions
    - **Example**: "Use a box component to visually group related content. You can apply custom styles to a box."
- Use the indefinite article "a" to refer to a component
    - **Bad example**: "Use the box component to group content."
    - **Good example**: "Use a box component to group content."
- "add-on" should be lowercase with a dash
- Use the indefinite article "a" to refer to an add-on
- Use the definite article "the" to refer to a collection of utility classes
    - **Example**: "the flex utilities"
- "variant", not "variation"
- "application", not "app"
- "documentation", not "doc" or "docs"
- "navigation", not "nav"
- Avoid shortening words generally
- CSS classes are "added", not "attached" or "applied"

## Titles and summaries

- Use sentence case for titles and summaries
    - **Bad example**: "Using the Calendar Datepicker"
    - **Good example**: "Using the calendar datepicker"
- Component summary text should start with a verb
    - **Bad example**: "These utilities make it easy to show or hide content depending on screen size"
    - **Good example**: "Show or hide content depending on screen size"
- Do not include periods at the end of titles or summaries
- Do not include the word "variant" in subheadings:
    - **Bad example**: "Compact box variant"
    - **Good example**: "Compact box"

## Code

Wrap the following items in `code` tags:

- Rivet version numbers, such as `1.5.0`
- HTML elements
    - Do not include `<>` around an element name by itself
        - **Bad example**: `<div>`
        - **Good example**: `div`
        - **Exception**: An HTML element with attributes, such as `<div class="rvt-p-all-xxl">`
- CSS class names or parts of class names
    - Include the leading `.` for full CSS class names, such as `.rvt-sr-only`
- CSS properties
    - Do not include the trailing `:` in CSS property names
- Sass variable names
    - Include the leading `$` for Sass variable names, such as `$width-xl`
- JavaScript variables, class names, functions, and methods
    - Include `()` after JavaScript function and method names, such as `init()`
    - Do not include the leading `.` for JavaScript method names
- Filenames or file paths
- Do not put units of measurement in `code` tags