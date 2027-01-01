# Shared GitHub Actions For Darling

This repository hosts GitHub actions that several repositories of the [Darling](https://github.com/darlinghq/darling) project use. Each action has its own branch, and `main` has the documentation and examples.

## Submodule full regression

The `submodule_full_regression_v1` branch checks a change to one of Darling's submodules. It checks out `darling`, replaces the submodule with the commit that is being tested, builds the Debian packages, and uploads them as the `debs` artifact.

To use it, copy [example/submodule_full_regression.yml](example/submodule_full_regression.yml) to `.github/workflows/submodule_full_regression.yml` in the submodule's repository, and set `submodule-path` to the path of the submodule in `darling`, for example `src/external/cocotron`.

The workflow builds only when a maintainer asks for it. The run of a pull request waits for approval in the `ci-approval` environment, and "Run workflow" on the Actions page builds any branch without one. Before you add the workflow, create that environment in the repository's settings (Settings, Environments) and add the maintainers as required reviewers: GitHub creates a missing environment without any protection, and every pull request would then build at once.

It builds all of the packages, so expect a run to take hours. The build passing doesn't say that the change works, because the action doesn't run any tests in Darling.

## Changing an action

The repositories refer to the branch by name, so a change to it affects all of them right away. Try it on another branch first, and use a new version number for a change that isn't compatible.

## Contributing

See [Contributing](https://docs.darlinghq.org/contributing/index.html) for how to submit a pull request.
