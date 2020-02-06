Starting in v2.0.0 Rivet will begin using Style Dictionary to manage and manipulate implementing design tokens as part of a larger structural redesign. This will allow a broader audience to incorporate Rivet styles into their work with less effort.

## What is Style Dictionary

Style Dictionary is a tool creating and managing cross-platform styles. This will allow the Rivet team to create style-related variables in one consistent format, which can then be translated into other relevant formats for the Rivet community to consume in their own projects.

## How does it work?

Style Dictionary uses a configuration file (`tokens-config.json`) in the root directory of the project to control the manipulation of our design tokens. Within the config file we establish where it can find our design tokens, how we would like to transform them (ex. scss, less, etc.), how to format/limit the data, and where the output should go.