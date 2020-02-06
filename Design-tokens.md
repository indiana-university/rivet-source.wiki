Currently, Rivet uses sass variables exclusively to maintain consistency and reduce duplication across our sass files. Starting in v2.0.0 Rivet will begin implementing design tokens as part of a larger structural redesign. This will allow a broader audience to incorporate Rivet styles into their work with less effort.

## What are design tokens?

Design tokens are a platform-agnostic way of storing style-related variables (such as colors, spacing, typography, etc.). This allows us to store variables in a single, consistent format, which can then be manipulated in order to produce translations for a wider variety of platforms (ex. sass, less, iOS, android, etc.).

## How are alternate formats produced?

Rivet v2.0.0 will use a tool called [Style Dictionary](https://amzn.github.io/style-dictionary/#/) to manage and manipulate its design tokens. Style Dictionary accepts design tokens in the form of `.json` files, which can then be manipulated using a combination of filters and formats to produce translations for various platforms.

