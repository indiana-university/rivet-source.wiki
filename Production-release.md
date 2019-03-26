## Creating a Production Release

1. Pull down the latest version of the `develop` branch and create a release branch off of it. Name it like so: `release/x.x.x`.
1. Bump version number `x.x.x`. 
1. Run `npm run build` to build the files that will get included in the NPM package. This task will do the following:
    - Create compiled and minified versions of the Rivet CSS and JavaScript
    - Copies the Sass source files to the root so it's included in the NPM package as well.
    - Moves a sample `index.html` into the root to be included with the NPM package as well.
    - These newly created items will be three folders and an `index.html` : `css/`, `js/`, `sass/`, `index.html` These files/folders are ignored in `.gitignore` and **should not be committed** with the source.
1. Check to make sure the header in the compiled files match the version number you just updated to. `/*! rivet-uits - @version v1.x.x */`
1. Commit changes to your `release/x.x.x` branch and push it to GitHub.
1. Create a new Pull request against `master` for your release branch. **Reviewers make sure to**:
    - check `package.json` for the updated `"version"` entry. It should match the version number on the release branch you are reviewing.
    - Pull the branch down, and run `npm run build`, `gulp`, `npm test` to verify the new version of the build files are properly versioned, etc.
1. Once the release pull request is approved, merge in into `master`.
1. Pull the latest updates from `master` into your local repository and prepare to publish.
1. Back-merge master into develop and push develop
1. Run `npm run build` to confirm that the lastest version of the files are built.
1. Create a new tag `git tag v1.x.x` (or whatever the current version number is in `package.json`). NOTE the `v` prefix on the version number. This is how we have historically named tags in Rivet. **Note:** that GitHub tags/releases use `v1.x.x` but NPM uses `1.x.x`. `v` should only be used on GitHub tags.
1. Push the new tag `git push origin 1.x.x`. This will create an new tag in the GitHub.com interface that we can go back and add release notes and a zip file to once we finish publishing the NPM package.
1. Publish the production package to NPM `npm publish`. This will publish the package to NPM under the `latest` tag. This means that it will become the latest stable version when they run `npm install rivet-uits` without specifying a version.
1. Go to GitHub.com and edit the tag on GitHub to create a "Release".
    1. Go to "Releases"
    1. Click the "Tags" tab on the upper left
    1. Find the newly published tag and click "Create release notes" 
1. Add release notes to GitHub.com "Release"/tag in the following format. Note the `<!-- end-overview -->` html comment at the end. This is used as a hook to generate the entry in [the Rivet changelog](https://rivet.uits.iu.edu/#changelog), so it's important to remember to include it.
    ```markdown
    Overview sentence: a brief once sentence description of the release.

    ## Feature additions
    A brief overview/highlight of the new features if they exist.

    ## Bug fixes
    A brief overview/highlight of any bug fixes
    <!-- end-overview -->
    ```
1. Manually attach a ZIP file of "dist" files (what's in the npm package: `css/`, `js/`, `sass/`, `index.html`) to the GitHub.com Release. This is the file we point to for the Rivet "download" on the documentation site. This file is created as part of the `npm run build` script.
1. **NOTE**: It is important that you attach the .zip file **before** publishing the release. Click the "Publish Release" button to finish creating the GitHub release.
1. The new version of JavaScript and CSS will automatically be uploaded to assets.uits.iu.edu via GitHub webhook + PHP script (to parse the version) + Shell script on Webserve (to create the folders and download the zip and move the files).