Starting in v2.0.0 Rivet will begin using [Style Dictionary](https://amzn.github.io/style-dictionary/#/) to manage and manipulate implementing design tokens as part of a larger structural redesign. This will allow a broader audience to incorporate Rivet styles into their work with less effort.

## What is Style Dictionary

Style Dictionary is a tool creating and managing cross-platform styles. This will allow the Rivet team to create style-related variables in one consistent format, which can then be translated into other relevant formats for the Rivet community to consume in their own projects.

## How is it configured?

```
|-- .tokens.config.json
|-- gulpfile.js
```
There are two main files used to configure the Rivet implementation of Style Dictionary — `.tokens.config.json` and `gulpfile.js`.

### .tokens.config.json

`.tokens.config.json` is housed in the root directory of the project and serves as the main entry point for the token manipulation process. Within the config file we establish where our design tokens are located, how we would like to transform them (ex. scss, less, etc.), how to format/filter the data, and where the output should go.

### gulpfile.js

Because Rivet uses `Gulp` as its primary build tool, processes related to building the design tokens occur within the `gulpfile.js`. New formats and filters are registered to Style Dictionary through the `gulpfile.js`.