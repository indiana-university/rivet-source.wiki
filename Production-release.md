Rivet uses a combination of [GitFlow](https://danielkummer.github.io/git-flow-cheatsheet/) and [CircleCI](https://circleci.com/docs/) to control the build and release process. Following the GitFlow model, new releases are created from `develop`, and eventually merged into `develop` and `master`. When a push is made from a release branch, CircleCI will ensure that the package builds correctly, then runs the Cypress tests for the components, and pushes the package to npm with an `rc` tag.

Before moving forward, first make sure that you have [GitFlow setup](https://danielkummer.github.io/git-flow-cheatsheet/) on your local environment.

## Documentation types

This document is divided into two styles of documentation:

- [Written instructions](https://github.com/indiana-university/rivet-source/wiki/Production-release#written-instructions)
- [Snippets](https://github.com/indiana-university/rivet-source/wiki/Production-release#snippets)


***


## Written instructions

### Creating a release

1. Switch to the `develop` branch.
1. Pull any available changes to your local copy.
1. Start a new release using GitFlow. The release should reflect the following pattern: `x.x.x`
1. Once your local copy is ready for consideration, publish it.

Upon publishing your release (and upon each `push` thereafter), CircleCI will build, test, and publish the package to npm with an `rc` tag. During this process, CircleCI will update the version in your `package.json` file. **You will need to pull your release after every publish and push.**

### Finishing a release

1. When you are ready, submit a pull request with a review request for [Levi](https://github.com/levimcg), [Rachel](https://github.com/illusivesunrae), or [Zach](https://github.com/zttodd).
1. If changes are requested, make them.
1. Once the PR is approved, update the `package.json` version to the appropriate release number. **You must include [skip ci] at the end of your commit message.**
1. Finally, `finish` your release.

This process will merge the `release` into `master`, associate it with a `release` tag, back-merge `release` into `develop`, remove `release`, and push the changes and tags to the repository. This will trigger CircleCI to start the build-test-publish process for `master`, publishing a new package version to npm.

### Create a GitHub release

1. Go to GitHub.com and edit the tag on GitHub to create a "Release".
    1. Go to "Releases"
    1. Click the "Tags" tab on the upper left
    1. Find the newly published tag and click "Create release notes" 
1. Add release notes to GitHub.com Release/Tag in the following format. Note the `<!-- end-overview -->` html comment at the end. This is used as a hook to generate the entry in [the Rivet changelog](https://rivet.uits.iu.edu/#changelog), so it's important to remember to include it.
    ```markdown
    Overview sentence: a brief once sentence description of the release.

    ## Feature additions
    A brief overview/highlight of the new features if they exist.

    ## Bug fixes
    A brief overview/highlight of any bug fixes
    <!-- end-overview -->
    ```
1. Attach a ZIP file of `dist` files. This is the file we point to for the Rivet "download" on the documentation site.

**NOTE**: It is important that you attach the .zip file **before** publishing the release. Click the "Publish Release" button to finish creating the GitHub release.

The new version of JavaScript and CSS will automatically be uploaded to assets.uits.iu.edu via GitHub webhook + PHP script (to parse the version) + Shell script on [Sitehost](https://kb.iu.edu/d/axnv) (to create the folders and download the zip and move the files).


***

## Snippets

### Release process complete walkthrough

```
// Create release
git checkout develop
git pull
git flow release start x.x.x

// When ready for consideration
git flow release publish x.x.x

// When ready to merge PR
git add .
git commit -m "Updated package.json to version x.x.x [skip ci]"
git push
git flow release finish -p x.x.x
```

### GitHub release process

1. Create local copies of `dist` files (css/, js/, sass/, index.html) by running the following script `npm run build`
2. Add release notes with following structure to Release/Tag within GitHub:
```
Overview sentence: a brief once sentence description of the release.

## Feature additions
A brief overview/highlight of the new features if they exist.

## Bug fixes
A brief overview/highlight of any bug fixes
<!-- end-overview -->
```
3. Attach `dist` files to the Release **before** publishing.
