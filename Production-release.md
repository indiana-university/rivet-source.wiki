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

Create a branch off `develop` for the new release. The branch should use the `release/1.x.x` naming convention, such as `release/1.8.1`.

## 4. Update the version number in `package.json`

In the `release/1.x.x` branch, update the version number in `package.json` to match the version number of the new release.

> **Make sure you are updating the version number in `package.json`, and not `package-lock.json`!**

## 5. Open a pull request against `master` and request review

Open a pull request from `release/1.x.x` against `master` and request the review of the other Rivet team members. 

> **Do not label this particular pull request with the version number.**

## 6. Merge `release/1.x.x` into `master`

Once your pull request is approved, merge `release/1.x.x` into `master`.

Doing so will trigger the [automated release workflow](https://github.com/indiana-university/rivet-source/blob/develop/.github/workflows/release-v1.yml). This workflow pushes the updated package to `rivet-uits@latest` on npm. It also creates a draft release with its tag, title, and body pre-populated.

> Don't forget to backmerge `master` into `develop` to sync up the branches once you're finished with the release.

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

## 9. Update the Rivet package used by the documentation site

Open the [`rivet-docs` repo](https://github.com/indiana-university/rivet-docs) locally and create a new branch `release/1.x.x` off `develop`.

Run the following command to update the site to use the newly released version of Rivet, replacing `1.x.x` with the new version number:

```sh
npm i rivet-uits@1.x.x -D
```

## 10. Update the version numbers appearing on the site

Update the Rivet version numbers in the following places:

* [`.config.yml`](https://github.com/indiana-university/rivet-docs/blob/develop/config.yml)
* [`content/components/getting-started/npm.md`](https://github.com/indiana-university/rivet-docs/blob/develop/content/components/getting-started/npm.md)
* [`content/components/_index.md`](https://github.com/indiana-university/rivet-docs/blob/develop/content/components/_index.md)

## 11. Add release notes to the changelog JSON

Add information about the newly release version of Rivet to [`data/changelog.json`](https://github.com/indiana-university/rivet-docs/blob/develop/data/changelog.json). Use the following format:

```json
{
  "tag_name": "v1.x.x",
  "published_at": "YYYY-MM-DDT00:00:00Z",
  "body": "Rivet 1.x.x is now available. This release adds some new features and fixes some bugs.<!-- end-overview -->",
  "pulls": {
    "items": [
      {
        "title": "Pull request title",
        "html_url": "https://github.com/indiana-university/rivet-source/pull/123"
      },
      {
        "title": "Another pull request title",
        "html_url": "https://github.com/indiana-university/rivet-source/pull/456"
      },
      {
        "title": "Still another pull request title",
        "html_url": "https://github.com/indiana-university/rivet-source/pull/789"
      }
    ]
  }
}
```

## 12. Merge `release/1.x.x` into `develop`

Merge the `release/1.x.x` branch on `rivet-docs` into `develop`. This will republish the [rivet.iu.edu](https://rivet.iu.edu) website to Sitehost-test. If everything looks okay, merge `develop` into `master` to publish the site live to Sitehost.

## 13. Upload files to `assets.uits.iu.edu`

Download a copy of the latest `.zip` file from the repo and upload the contents to the appropriate folder via SFTP to `assets.uits.iu.edu`. See Scott for SFTP credentials if you need them.