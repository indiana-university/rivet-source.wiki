Currently, Rivet uses sass variables exclusively to maintain consistency and reduce duplication across our sass files. Starting in v2.0.0 Rivet will begin implementing design tokens as part of a larger structural redesign. This will allow a broader audience to incorporate Rivet styles into their work with less effort.

## What are design tokens?

Design tokens are a platform-agnostic way of storing style-related variables (such as colors, spacing, typography, etc.). This allows us to store variables in a single, consistent format, which can then be manipulated in order to produce translations for a wider variety of platforms (ex. sass, less, iOS, android, etc.).

Rivet v2.0.0 will use a tool called [Style Dictionary](https://amzn.github.io/style-dictionary/#/) to manage and manipulate its design tokens.

## Design tokens within Rivet

### Where are the unprocessed tokens stored?

Before Style Dictionary processes the design tokens, they are stored as `.json` files within `src -> tokens`.

```
|-- src
    |-- tokens
        |-- breakpoints.json
        |-- colors.json
        |-- fonts.json
        |-- namespace.json
        |-- shadow.json
        |-- spacing.json
        |-- type-scale.json
        |-- widths.json
        |-- z-index.json
```

### How are alternate formats produced?

Style Dictionary accepts design tokens in the form of `.json` files, which can then be manipulated using a combination of filters and formats to produce translations for various platforms. For more information, please see the details of the [Rivet Style Dictionary implementation](https://github.com/indiana-university/rivet-source/wiki/Style-Dictionary/).

### Where are the tokens stored after processing?

After processing, design tokens are stored in three separate locations  — `src/sass/core/maps/`, `src/sass/core/`, and `tokens/`. The first two locations are for tokens which need to be consumed by Rivet. The third location (`./tokens/`) is used for including token formats in the published Rivet package for users to consume as they need.

```
|-- src
    |-- sass
        |-- core
            |-- maps
                |-- _index.scss
                |-- breakpoints.scss
                |-- color.scss
                |-- type-scale.scss
                |-- width.scss
                |-- z-index.scss
            |-- _index.scss
            |-- variables.scss
|-- tokens/
```