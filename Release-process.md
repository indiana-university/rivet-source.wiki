# Release process

Rivet follows a monthly release cycle, with releases being pushed to NPM, GitHub, and the Rivet website during the last week of the month.

Monthly releases will be [communicated to developers via email, Slack, and the Rivet website](Communicating-changes).

Bugs and feature requests in the [public Rivet backlog](https://github.com/orgs/indiana-university/projects/2) will be labeled with a version number like `1.3.0` when they are scheduled to be part of an upcoming release.

## Alpha releases

???

## Patch releases

Patch releases to fix show-stopping bugs may be pushed at any time outside the scheduled monthly release period.

Patch releases will be communicated using the same channels as the monthly releases.

## Versioning

We use [semantic versioning](https://semver.org/) to describe Rivet releases, such as `1.3.0`.

- We'll increment the **major version** (first number) when we release a new version of Rivet that's incompatible with previous versions. Major releases happen _very_ rarely and will be led up to with a lot of communication.
- We'll increment the **minor version** (second number) when we add new functionality that's compatible with the current major version of Rivet. Many monthly releases will bump up the minor version.
- We'll increment the **patch version** (third number) when we fix bugs in a backwards-compatible way. Most monthly releases and all patch releases will bump up the patch version.