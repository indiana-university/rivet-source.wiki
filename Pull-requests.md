# Pull requests

We welcome pull requests from the community that [fix reported bugs](Bug-reports) or [implement requested features](Feature-requests).

> We are not currently accepting outside contributions to the `2.0.0-dev` branch. This branch is for use by the Rivet team only. Please continue to branch from `develop` as described below.

## Setting up your development environment

The following section describes how to set up a local development environment for working on Rivet.

### Install Node and npm

Before you can start working with Rivet, you'll need to make sure you have Node and npm installed.

To check if you have both installed, run the following command in your terminal:

```sh
node -v && npm -v
```

If both are installed, you should see version numbers for each. If you don't have Node or npm installed, go to the [Node website for installation instructions](https://nodejs.org/en/download/).

### Clone the repo

Once you've installed Node and npm, clone this repo into a folder on your computer.

```sh
git clone https://github.com/indiana-university/rivet-source.git
cd rivet-source
```

Next, install Rivet's dependencies via npm:

```sh
npm install
```

### Start the development server

After you've installed Rivet's dependencies, run the following command: 

```sh
npm run start
```

When you see the following message appear, you can open `http://localhost:3000` in your browser to see the Rivet welcome page:

```sh
✔ Fractal server is now running at http://localhost:3000
```

Rivet uses [Fractal](https://fractal.build/guide/components/#components) for local component development. 

The `start` task you ran above watches all component templates (`.njk`), Sass files (`.scss`), and JavaScript files (`.js`) in the `src` directory for changes. If a change is detected, Fractal will automatically update in your browser.

## Automated testing

Rivet uses [Cypress](https://www.cypress.io/) to run automated end-to-end tests on JavaScript components. To run tests after making changes to Rivet JavaScript, do the following:

1. Start the local development server by typing `npm run start` in your terminal if you haven't already.
1. Open a new terminal window and type `npm run test` to run the Cypress tests.
1. Check the output in your terminal to make sure all the tests ran successfully.

## Opening a pull request

Please follow the process outlined below when opening a pull request. 

These instructions assume you're familiar with using Git and GitHub. You can [learn more about pull requests](https://help.github.com/articles/about-pull-requests/) on the GitHub website.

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