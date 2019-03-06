# Development process

This page describes our process for prioritizing, assigning, and carrying out development for Rivet each month.

As the Rivet team continues to grow and the university continues to explore how to best organize people building websites and software, this process will evolve. We'll be sure to [communicate with developers using Rivet](Communicating-changes) as this process changes.

## Monthly development cycle

Our development cycle is built around [monthly releases](Release-process).

|Time|Tasks|
|----|-----|
|[Last Tuesday of each month](#Last-Tuesday-of-each-month)|Review new bug reports and feature requests, solicit community votes|
|[Last Friday of each month](#Last-Friday-of-each-month)|Community votes on feature requests due|
|[First Tuesday of each month](#First-Tuesday-of-each-month)|Project planning meeting and issue triage|
|[First week of each month](#First-week-of-each-month)|Send out updated project board, refactoring and maintenance|

### Last Tuesday of each month

On the last Tuesday of each month, the Rivet team will meet to review new [bug reports](Bug-reports) and [feature requests](Feature-requests) opened during the previous month. 

After new bug reports and feature requests have been labeled, we'll [reach out to the Rivet community](Communicating-changes) with a link to [all feature requests needing votes ranked by most :thumbsup: reactions](https://github.com/indiana-university/rivet-source/issues?q=is%3Aissue+is%3Aopen+label%3Arequest+sort%3Areactions-%2B1-desc) in Github. In these monthly communications, we’ll ask folks to review the ranked feature list and upvote which requests they want prioritized.

Open issues with the `bug` label will be given highest priority and always go to the top of the `To-do` and `In progress` columns.

### Last Friday of each month

Community votes on feature requests are due on the last Friday of each month.

We'll do our best to prioritize issues important to the community. However, we'll also prioritize at our discretion issues that contribute to the strategic goals of our team, the User Experience Office, or UITS.

### First Tuesday of each month

The following Tuesday (the first week of the new month), we'll meet to plan development for the that month’s release.

Any incomplete issues from the previous month’s `In progress` column will automatically go to the top of the `In progress` list for the next month. These issues have priority over new issues labeled `request` in the `To-do` column, and new feature requests will not be worked on until all issues from the previous month have been completed.

Once open bug reports are prioritized and assigned, the team will pull any new issues labeled `request` from the community-ranked list into the `To-do` column of the [public backlog project board](https://github.com/orgs/indiana-university/projects/2). The `To-do` column will be ordered from top to bottom by most upvotes. 

If there are feature requests in the `To-do` column that we feel confident we can complete or make meaningful progress on in the next month, we'll move them into the `In progress` column and assign them to a Rivet team member.

### First week of each month

Following the monthly planning meeting, we'll [reach out to everyone](Communicating-changes) with the details of our plan for that month and a link to the newly-prioritized project board.

During this time, we may take some time to refactor existing Rivet code or perform needed maintenance on our internal development tools.

## How we prioritize

The table below describes the priority we give to each different kind of issue when determining what to work on during each monthly development cycle:

|Issue|Priority|
|-----|--------|
|Bugs|Very high|
|Incomplete issues from previous month|High|
|Feature requests|Medium|
|Discussions|Low|
|Anything else|Very low|