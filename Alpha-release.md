Rivet v2 uses [GitFlow](https://danielkummer.github.io/git-flow-cheatsheet/) and [GitHub actions](https://github.com/features/actions) to control the process of testing branches and releasing alphas. Following an adjusted GitFlow model, new releases are created (branches match pattern: `alpha/2.0.0-alpha.x`) from `2.0.0-dev`, and are eventually merged into `2.0.0-dev` and `2.0.0-master`, along with the new alpha tag. Pushing the new alpha tag back to GitHub triggers the `Publish alpha release` action, which tests the build, publishes the new alpha package to npm, and creates a prerelease draft with the `dist` artifact attached.

Before moving forward, first make sure that you have [GitFlow setup](https://danielkummer.github.io/git-flow-cheatsheet/) on your local environment.

## Documentation types

This document is divided into two styles of documentation:

- [Written instructions](https://github.com/indiana-university/rivet-source/wiki/Alpha-release#written-instructions)
- [Snippets](https://github.com/indiana-university/rivet-source/wiki/Alpha-release#snippets)


***


## Written instructions

### Adjusting GitFlow

1. Clone `rivet-source` locally to a new folder to distinguish it from non-alpha work (ex. `rivet-alpha`).
1. Initialize GitFlow. Set your `master` branch to `2.0.0-master`, your `develop` branch to `2.0.0-dev`, and your `release` branch to `alpha/`.

### Creating an alpha release

1. Switch to the `2.0.0-dev` branch.
1. Pull any available changes to your local copy.
1. Start a new release using GitFlow. The release should reflect the following pattern: `2.0.0-alpha.x`
1. Update the version in your `package.json` to reflect the new version number.
1. Once your local copy is ready for consideration, publish it.

### Finishing an alpha release

1. When you are ready, submit a pull request with a review request for [Levi](https://github.com/levimcg), [Rachel](https://github.com/illusivesunrae), or [Zach](https://github.com/zttodd).
1. If changes are requested, make them.
1. `finish` your release.

As part of the GitFlow release `finish` a new `alpha` tag will be generated and pushed back to GitHub. Pushing the tag back to GitHub will trigger the `Publish alpha release` action. This will test the build, publish the new alpha package to npm, and create a prerelease draft with the `dist` artifact attached.

### Publish the prerelease draft

1. Navigate to the `rivet-source` [releases in GitHub](https://github.com/indiana-university/rivet-source/releases).
1. Click 'edit' next to the appropriate draft.
1. Add a description to the prerelease in the following format:
```markdown
    Overview sentence: a brief once sentence description of the release.

    ## Feature additions
    A brief overview/highlight of the new features if they exist.

    ## Bug fixes
    A brief overview/highlight of any bug fixes
```

The new version of JavaScript and CSS will automatically be uploaded to assets.uits.iu.edu via GitHub webhook + PHP script (to parse the version) + Shell script on [Sitehost](https://kb.iu.edu/d/axnv) (to create the folders and download the zip and move the files).


***


## Snippets

### GitFlow settings for `.git > config` file

```
[gitflow "branch"]
	master = 2.0.0-master
	develop = 2.0.0-dev
[gitflow "prefix"]
	feature = feature/
	bugfix = bugfix/
	release = alpha/
	hotfix = hotfix/
	support = support/
	versiontag = v
```

### Alpha release complete walkthrough

```
// Create release
git checkout 2.0.0-dev
git pull
git flow release start 2.0.0-alpha.x

// When ready for consideration
git flow release publish 2.0.0-alpha.x

// Complete release
git flow release finish -p 2.0.0-alpha.x
```

### GitHub release process

1. Add release notes with following structure to Release/Tag within GitHub:
```markdown
    Overview sentence: a brief once sentence description of the release.

    ## Feature additions
    A brief overview/highlight of the new features if they exist.

    ## Bug fixes
    A brief overview/highlight of any bug fixes
```