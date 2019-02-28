# Issue tracking

We track, discuss, and prioritize all bug reports and feature requests using GitHub issues.

- View the [public Rivet backlog](https://github.com/orgs/indiana-university/projects/2)
- See all [open bug reports](https://github.com/indiana-university/rivet-source/issues?q=is%3Aissue+is%3Aopen+label%3A%22bug+%3Abug%3A%22)
- See all [feature requests sorted by most most :thumbsup: reactions](https://github.com/indiana-university/rivet-source/issues?q=is%3Aissue+is%3Aopen+label%3Arequest+sort%3Areactions-%2B1-desc)

## Issue labels

We give all issues one or more of the following labels:

|Type|Description|
|----|-----------|
|`bug`|A verified bug in Rivet's implementation|
|`needs more info`|A reported bug we need more information about to verify|
|`request`|An accepted feature request awaiting implementation|
|`discussion`|A feature request we'd like more information about before we accept or reject it|
|`maintenance`|A needed update or maintenance task for our internal development tools|
|`design`|An issue needing the attention of a visual designer|
|`good first issue`|A good issue for those looking to make their first contribution to Rivet|
|`havent forgotten`|An issue we haven't forgotten about, but have been unable to prioritize; pull requests encouraged|

We'll also label issues with a future Rivet version number (like `1.3.0`) when they're scheduled to be fixed (in the case of bugs) or added (in the case of feature requests) as part of a release.

## Closing issues

In addition to closing fixed bugs and implemented feature requests, we'll close and label issues for the following other reasons:

|Reason|Label|
|------|-----|
|`duplicate`|A duplicate of another bug or feature request|
|`not enough information`|We were unable to get more information from the submitter|
|`add-on candidate`|A feature request we don't think is appropriate for Rivet core, but might make a good add-on for a specific use case|
|`as designed`|The reported bug is in fact Rivet working as intended|
|`question`|A question, which should be [directed to Slack or the mailing list](Questions-comments)|
|`not reproducible`|We can't reproduce the bug|
|`out of scope`|The requested new feature falls outside the purpose of Rivet, its roadmap, or isn't implementable in the near future|