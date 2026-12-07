# Contribution Guide

Thank you for your interest in contributing to PERSCOM Docs! We welcome contributions from the
community to help improve and grow this project. Please take a moment to read through the following
guidelines to ensure a smooth contribution process.

## Table of Contents
1. [Getting Started](#getting-started)
    - [Fork the Repository](#fork-the-repository)
    - [Clone Your Fork](#clone-your-fork)
    - [Set Up the Development Environment](#set-up-the-development-environment)
2. [Making Changes](#making-changes)
    - [Branching](#branching)
    - [Coding Guidelines](#coding-guidelines)
    - [Testing](#testing)
3. [Submitting Changes](#submitting-changes)
    - [Creating a Pull Request](#creating-a-pull-request)
    - [Pull Request Checklist](#pull-request-checklist)
4. [Community and Communication](#community-and-communication)
5. [License](#license)

## Getting Started

### Fork the Repository

To contribute to this project, you'll need to fork the repository to your own GitHub account. Click
the "Fork" button on the top-right corner of the
[repository page](https://github.com/DeschutesDesignGroupLLC/perscom-docs).

### Clone Your Fork

After forking, clone your forked repository to your local machine:

```shell
git clone https://github.com/<your-username>/perscom-docs.git
```

### Set Up the Development Environment

Install [Node.js](https://nodejs.org/) (v20.17 or higher), then install the dependencies and start
the local preview at http://localhost:3000:

```shell
npm install
npx mint dev
```

Pages live in `docs/`, `guides/`, `integrations/`, and `api-reference/`, and the site navigation
lives in `docs.json`. See the [README](./README.md#documentation-structure) for the full layout.

## Making Changes

### Branching

Create a new branch for your work, using a descriptive name:

```shell
git checkout -b feature/your-feature-name
```

### Coding Guidelines

Please follow the style of the existing pages. Consistency makes it easier to review and merge your
changes.

- Write pages in `.mdx` with frontmatter, and add every new page to the navigation in `docs.json`.
- Changes to `api-reference/openapi.json` must match the API's real behavior: the PERSCOM app
  serves this file from the `master` branch at `https://api.perscom.io/spec.json`, so it is the
  live API contract.
- Keep the specification's paths sorted alphabetically with `python3 scripts/sort_openapi_paths.py`.
- Format JavaScript and JSON files with `npm run format`.

### Testing

Before submitting your changes, run the checks and fix anything they report:

```shell
npx mint broken-links
npx mint openapi-check api-reference/openapi.json
```

## Submitting Changes

### Creating a Pull Request

Once your changes are ready, push your branch to your forked repository on GitHub:

```shell
git push origin feature/your-feature-name
```

Then, navigate to the
[original repository](https://github.com/DeschutesDesignGroupLLC/perscom-docs) and create a pull
request. Provide a clear title and description of your changes.

### Pull Request Checklist

Before submitting your pull request, please make sure you have done the following:
- [ ] Followed the coding guidelines.
- [ ] Run `npx mint broken-links`, and `npx mint openapi-check` if the specification changed.
- [ ] Written clear and concise commit messages.
- [ ] Previewed your changes with `npx mint dev`.

## Community and Communication

Join our [Slack](https://perscom.io/slack) to stay connected with other contributors and
maintainers. We appreciate your feedback and involvement!

## License

By contributing to this project, you agree that your contributions will be licensed under the
[project's license](../LICENSE.md).
