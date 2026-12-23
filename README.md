# Auth0 SDK Actions

[![License](https://img.shields.io/:license-Apache%202.0-blue.svg?style=flat)](https://www.apache.org/licenses/LICENSE-2.0)

:books: [Available Actions](#available-actions) - :speech_balloon: [Feedback](#feedback)

Reusable GitHub Actions for building and releasing Auth0 SDKs.

> [!NOTE]
> This repository contains reusable [composite actions](https://docs.github.com/en/actions/sharing-automations/creating-actions/creating-a-composite-action) built for use in Auth0's open source repositories. Keeping them in one place lets every SDK share the same release workflow steps instead of copying them into each repository.

## Available Actions

### Common

| Action | Description |
| --- | --- |
| [`common/get-version`](./common/get-version/action.yml) | Reads the version from the first line of the `.version` file. |
| [`common/get-prerelease`](./common/get-prerelease/action.yml) | Returns `true` if the version contains a `beta` or `alpha` identifier, otherwise `false`. |
| [`common/get-release-notes`](./common/get-release-notes/action.yml) | Returns the body of the pull request whose head branch is `release/<version>`. |
| [`common/tag-exists`](./common/tag-exists/action.yml) | Returns `true` if the given tag already exists in the repository, otherwise `false`. |
| [`common/release-create`](./common/release-create/action.yml) | Creates a GitHub release for the given tag and commit, with optional file attachments. |
| [`common/lint-pr-title`](./common/lint-pr-title/action.yml) | Fails if the pull request title does not follow the [Conventional Commits](https://www.conventionalcommits.org/) format. |

Each action's inputs and outputs are listed in its `action.yml` file.

## Feedback

### Contributing

We appreciate feedback and contribution to this repo! Before you get started, please see the following:

- [Auth0's general contribution guidelines](https://github.com/auth0/open-source-template/blob/master/GENERAL-CONTRIBUTING.md)
- [Auth0's code of conduct guidelines](https://github.com/auth0/open-source-template/blob/master/CODE-OF-CONDUCT.md)

### Raise an issue

To provide feedback or report a bug, please [raise an issue on our issue tracker](https://github.com/auth0/sdk-actions/issues).

### Vulnerability Reporting

Please do not report security vulnerabilities on the public GitHub issue tracker. The [Responsible Disclosure Program](https://auth0.com/responsible-disclosure-policy) details the procedure for disclosing security issues.

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://cdn.auth0.com/website/sdks/logos/auth0_light_mode.png" width="150">
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.auth0.com/website/sdks/logos/auth0_dark_mode.png" width="150">
    <img alt="Auth0 Logo" src="https://cdn.auth0.com/website/sdks/logos/auth0_light_mode.png" width="150">
  </picture>
</p>
<p align="center">Auth0 is an easy to implement, adaptable authentication and authorization platform. To learn more checkout <a href="https://auth0.com/why-auth0">Why Auth0?</a></p>
<p align="center">
This project is licensed under the Apache 2.0 license. See the <a href="./LICENSE"> LICENSE</a> file for more info.</p>
