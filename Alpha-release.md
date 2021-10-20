# Alpha release

Rivet uses [GitHub Actions](https://github.com/features/actions) to manage builds and releases.

This article describes how to create a production release for the `2.x.x` alpha branch of Rivet.

## 1. Merge all feature branches into `2.0.0-dev`

Merge any branches containing changes related to the new release into `2.0.0-dev`.

Be sure to label these pull requests with the version number of the new release, such as `v2.0.0-alpha.8`. The version number label must follow the format `v2.0.0-alpha.x`.

## 2. Label all relevant feature branch pull requests with the new version number

If any merged pull requests related to the new release have not already been labeled with the version number, do so now.

The automated release workflow uses these labels to identify which pull requests should be included in the changelog.

## 3. Create a release branch off `2.0.0-dev`

Create a branch off `2.0.0-dev` for the new release. The branch should use the `release/2.0.0-dev.alpha.x` naming convention, such as `release/2.0.0-alpha.8`.

## 4. Update the version number in `package.json`

In the `release/2.0.0-alpha.x` branch, update the version number in `package.json` to match the version number of the new release.

> **Make sure you are updating the version number in `package.json`, and not `package-lock.json`!**

## 5. Open a pull request against `2.0.0-master` and request review

Open a pull request from `release/2.0.0-alpha.x` against `2.0.0-master` and request the review of the other Rivet team members. 

> **Do not label this particular pull request with the version number.**

## 6. Merge `release/2.0.0-alpha.x` into `2.0.0-master`

Once your pull request is approved, merge `release/2.0.0-alpha.x` into `2.0.0-master`.

> Don't forget to backmerge `master` into `develop` to sync up the branches once you're finished with the release.

## 7. Create and push a new release tag

Create and push a release tag for the new Rivet version. The tag name must follow the format `v2.0.0-alpha.x` with `x` being the alpha release number.

```
git tag -a v2.0.0-alpha.x -m "Release v2.0.0-alpha.x"
git push --tags
```

Doing so will trigger the [automated release workflow](https://github.com/indiana-university/rivet-source/blob/2.0.0-master/.github/workflows/alpha.yml). This workflow pushes the updated package to `rivet-core@latest` on npm. It also creates a draft release with its tag, title, and body pre-populated.

## 8. Confirm publishing of the `rivet-core` npm package

Go to the [`rivet-core` page on npm](https://www.npmjs.com/package/rivet-core) and confirm that the package was updated to the latest version by clicking the **Versions** tab.

## 9. Review and publish the draft release

The automated release workflow from the previous step creates a [draft release](https://github.com/indiana-university/rivet-source/releases).

Confirm the following:

* The title follows the pattern "Release v2.0.0-alpha.x", such as "Release v2.0.0-alpha.8"
* The release tag follows the pattern `v2.0.0-alpha.x`, such as `v2.0.0-alpha.8`
* The release body text contains a list of pull requests related to the new release
* **This is a pre-release** option is checked
* A `rivet.zip` file is attached to the release

If everything looks correct, publish the release. This will update the changelog on [v2.rivet.iu.edu](https://v2.rivet.iu.edu) when the site is rebuilt in the next steps.

## 10. Create a release branch on the v2.rivet.iu.edu site

Open the `rivet-v2-rfc-site` repo locally. Create a `release/2.0.0-alpha.x` branch off `develop` where `x` is the alpha release number.

Run `npm run start` to rebuild the site and open it in your browser at `localhost:8080`.

Go to `http://localhost:8080/docs/getting-started/changelog/` to confirm the changelog has been updated.

## 11. Update the Rivet package used by the v2.rivet.iu.edu site

Run the following command, replacing `x` with the alpha release number:

```
npm i rivet-core@2.0.0-alpha.x -D
```

Confirm the Rivet version number has been updated in `package.json`.

## 12. Make any necessary updates to alpha documentation

If any updates are needed to documentation on the back of changes made in the latest alpha, make them now.

## 13. Merge the `release/2.0.0-alpha.x` branch of v2.rivet.iu.edu site into `develop`

This will publish the updated v2 documentation site to [rvtnext.sitehost-test.iu.edu](https://rvtnext.sitehost-test.iu.edu). If everything looks good, merge `develop` into `master`, which will republish the v2 documentation site to Sitehost.