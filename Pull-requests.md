# Pull requests

We welcome pull requests from the community that [fix reported bugs](Bug-reports) or [implement requested features](Feature-requests).

> We are not currently accepting outside contributions to the `2.0.0-dev` branch. This branch is for use by the Rivet team only. Please continue to branch from `develop` as described below.

## Opening a pull request

Please follow the process outlined below when opening a pull request. 

These instructions assume you're familiar with using Git and GitHub. You can [learn more about pull requests](https://help.github.com/articles/about-pull-requests/) on the GitHub website.

1. Fork the `rivet-source` repository, then clone your fork locally. Follow these [instructions on syncing your local fork with the Rivet repository](https://help.github.com/articles/fork-a-repo/#keep-your-fork-synced). 
1. Set your new `upstream` remote to `https://github.com/indiana-university/rivet-source.git`.
1. Create a new feature branch off `develop` (the default branch) with the prefix `feature/` (such as `feature/your-feature-name`).
1. Write your code! Be sure to check out our [coding style guide](Coding-guidelines), [commit message guidelines](Commit-and-pull-request-messages), and [criteria for evaulating new features](Feature-requests#how-we-evaluate-feature-requests).
1. Commit your changes. Be sure to keep your commits narrow in scope and avoid committing changes not related to your fix or feature.
1. Locally merge any `upstream` changes into your feature branch using the command `git pull upstream develop`.
1. Push your feature branch to your fork using the command `git push origin feature/your-feature-name`.
1. [Open a pull request](https://github.com/indiana-university/rivet-source/compare) with a title and clear description of your feature branch against `develop`. Be sure to review our [pull request message guidelines](Commit-and-pull-request-messages).
1. If you're not affiliated with Indiana University, a member of the Rivet team will reach out to have you sign a [Contributor License Agreement](Contributor-license-agreement) if you haven't already done so.

## After opening your pull request

After you open your pull request, a member of the Rivet team will review it during our next project planning meeting. If your pull request is accepted, we'll discuss when your contribution will be merged into `master`.

For more on our review and release process, see the pages about our [development process](Development-process) and [release process](Release-process).