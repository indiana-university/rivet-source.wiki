# Production release

Rivet uses [GitHub Actions](https://github.com/features/actions) to manage builds and releases.

This article describes how to create a production release for the `1.x.x` branch of Rivet.

## 1. Merge all feature branches into `develop`

Merge any branches containing changes related to the new release into `develop`.

Be sure to label these pull requests with the version number of the new release, such as `1.8.1`.

> Merging feature branches into `develop` triggers the [automated test and build workflow](https://github.com/indiana-university/rivet-source/blob/develop/.github/workflows/test-build-v1.yml). If any automated tests fail, correct the relevant issues in your code on a new branch and merge again when your tests pass locally using the `npm run test` command.

## 2. Label all relevant feature branch pull requests with the new version number

If any merged pull requests related to the new release have not already been labeled with the version number, do so now.

The automated release workflow uses these labels to identify which pull requests should be included in the changelog.

## 3. Create a release branch off `develop`

Create a branch off `develop` for the new release. The branch should use the `feature/1.x.x` naming convention, such as `feature/1.8.1`.

## 4. Update the version number in `package.json`

In the `release/1.x.x` branch, update the version number in `package.json` to match the version number of the new release.

## 5. Open a pull request against `master` and request review

Open a pull request from `release/1.x.x` against `master` and request the review of the other Rivet team members. 

> **Do not label this particular pull request with the version number.**

## 6. Merge `release/1.x.x` into `master`

Once your pull request is approved, merge `release/1.x.x` into `master`.

Doing so will trigger the [automated release workflow](https://github.com/indiana-university/rivet-source/blob/develop/.github/workflows/release-v1.yml). This workflow pushes the updated package to `rivet-uits@latest` on npm. It also creates a draft release with its tag, title, and body pre-populated.

## 7. Confirm publishing of the `rivet-uits` npm package

Go to the [`rivet-uits` page on npm](https://www.npmjs.com/package/rivet-uits) and confirm that the package was updated to the latest version.

## 8. Review and publish the draft release

The automated release workflow from the previous step creates a [draft release](https://github.com/indiana-university/rivet-source/releases).

Confirm the following:

* The title follows the pattern "Release v1.x.x", such as "Release 1.8.1"
* The release tag follows the pattern `v1.x.x`, such as `v1.8.1`
* The release body text contains a list of pull requests related to the new release
* A `rivet.zip` file is attached to the release

If everything looks correct, publish the release.