# jupyterlab-theme-KULeuven

A jupyterlab theme for KULeuven.
It provides also styles jupyterlab-deck slides, but it should also work without jupyterlab-deck.

## Requirements

- JupyterLab >= 4.0

## Install

To install the extension, execute:

```bash
pip install jupyterlab-theme-KULeuven
```

## Uninstall

To remove the extension, execute:

```bash
pip uninstall jupyterlab-theme-KULeuven
```

## Updating JavaScript dependencies

Use Node.js 24 LTS (24.15 or later) and `jlpm`, provided by the JupyterLab
Python installation. Use `jlpm install` when intentionally updating the lockfile,
and include the updated `yarn.lock` in your pull request.

CI checks pull requests to `main` using `jlpm install --immutable` and builds
with Python 3.14 and JupyterLab 4.7 or later within the 4.x series. These are CI
build versions, not new installation requirements for the prebuilt theme.

A push to `main` publishes to PyPI only if it changes the version in
`package.json`. After the upload succeeds, a separate job creates the matching
`v<version>` tag and GitHub Release on the published commit. If the GitHub
Release job fails after PyPI succeeds, rerun only the failed job.
