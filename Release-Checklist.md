## Build env

1. Is `git` setup for signed commits? (the release tags are signed)
   `git config --global user.signingkey <gpg signing key>`

1. Run `brew install make git bazaar consul vault`
1. Is homebrew up-to-date? Run `brew update ; brew cleanup`
1. Is the latest consul and vault installed via homebrew? Check with `consul version` and `vault version`.
1. Is `goreleaser` installed? If not run `brew install goreleaser`.
1. Is the `GITHUB_TOKEN` environment variable set with a valid github api token? (required for goreleaser)
   If not, create one at https://github.com/settings/tokens
1. Does https://github.com/magiconair/homebrew-core exist? (required for homebrew update)
1. Check that the docker login works, e.g. `docker login -u magiconair`

## Pre-flight

1. Does the code build? Run `make` to check.
1. Is [Codeship](https://app.codeship.com/projects/222209) green? <a href="https://app.codeship.com/projects/222209"><img alt="Codeship CI Status" src="https://img.shields.io/codeship/3e8307d0-2426-0135-1183-6e6f38f65fc4/master.svg?label=codeship&style=flat-square"></a>
1. Is there a [milestone](https://github.com/fabiolb/fabio/milestones/) for that release in github?
1. Are all issues and pull requests which got merged associated with that milestone?
1. Are all items of the milestone closed?
1. Is the due date of the milestone set to the release date?
1. Does `CHANGELOG.md` contain all changes from the milestone?

## Release

1. Update `CHANGELOG.md` and update the `Unreleased` title to version and date of the release.
1. Commit the `CHANGELOG.md` with message `Prepare for release x.y.z`
1. Run `make release` to tag the code, build the release for all supported platforms, package it with goreleaser and push it to homebrew and github with changelog. This will update the version in `main.go` and commit it.
1. A browser window should open for the homebrew pull request. Mark all `[X]` checkboxes and submit.
