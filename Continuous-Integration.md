Continuous Integration testing (CI) ensures that all automated tests are run each time somebody pushes code to the GitHub repository. We are currently using GitHub Actions to run our test suite. The tests should run automatically on your fork and on any PR that you submit.

The CI actions will create a temporary merge of your branch into master for testing. (This ensures we're testing the potential outcome of merging, instead of an outdated branch. It also enables testers to re-trigger CI and get the latest results without rebasing the branch.)
This means the test results may vary from your development environment. If you have a failure in CI, make sure to **[rebase](https://github.com/openfoodfoundation/openfoodnetwork/blob/d215294c40029abf6c892f6c4863b3dfca4d1709/CONTRIBUTING.md#submitting-a-pull-request)** on the latest master branch before investigating. 

## Buildkite

Buildkite provides a nice user interface to manage your own CI servers. The Australian team uses it a bit differently. We use the user interface to trigger deployments to staging and production servers. It uses the Github API to check if other CI runs were successful. It is a paid service. See [Deployment with Buildkite](https://github.com/openfoodfoundation/ofn_deployment/wiki/Deployment-with-Buildkite) for more information.