# .github

This repository holds the default community-health files and the shared Renovate preset for the cplieger GitHub account. It is licensed under Apache-2.0. You can copy any file into your own `.github` repository, but the links, labels and policies in them are written for cplieger repositories.

## What GitHub uses from here

GitHub uses a file from this repository for any cplieger repository, public or private, that has no file of that type itself. A repository's own copy in `.github/`, its root or `docs/` takes precedence. A repository with its own `.github/ISSUE_TEMPLATE` folder gets none of the default forms. GitHub shows the defaults on its website only, and they are not part of a repository's clones, packages or downloads. The defaults work only while this repository is public.

- `CODE_OF_CONDUCT.md` is adapted from the [Contributor Covenant 3.0](https://www.contributor-covenant.org/version/3/0/code_of_conduct/), which is licensed under CC BY-SA 4.0.
- `CONTRIBUTING.md` covers pull request titles and, for repositories whose default branch is `dev`, which merges release, the release-notes section of each commit type, the `dev` and `main` branches and version numbers. It also covers the files synced from cplieger/ci, the local checks and review.
- `SECURITY.md` explains how to report a vulnerability privately from a repository's Security tab and how to verify a release. The maintainer acknowledges a report within 7 days and releases a fix before public disclosure, normally within 90 days of the report.
- `SUPPORT.md` says where to ask a question, report a bug or report a vulnerability.
- `.github/ISSUE_TEMPLATE/` holds the bug report, feature request and question forms. Its `config.yml` turns off blank issues and links the security policy.
- `.github/PULL_REQUEST_TEMPLATE.md` asks for a summary, linked issues, testing, an optional release note and a checklist.

The forms add the `bug`, `enhancement` and `question` labels. GitHub needs a form's label to exist in the repository that uses the form. All three are among the labels GitHub creates in every new repository.

## What each repository keeps itself

- `LICENSE`, because GitHub cannot use a default license file. Each repository carries its own, so it ships in clones and downloads. The `LICENSE` here covers this repository only.
- `README.md`.

## The Renovate preset

`default.json` is a [Renovate shared preset](https://docs.renovatebot.com/config-presets/) that extends `config:best-practices`. It does the following:

- Merges minor, patch, digest, pin and lock-file updates automatically once checks pass. Major updates and Go toolchain minor versions wait for manual approval. In cplieger/ci, Renovate merges a pull request itself, on a later run once every check reported on it has passed, instead of turning on GitHub's auto-merge. When it finds such a branch behind main, it rebases the branch and waits for the checks on the updated branch.
- Opens the pull request for the pin of cplieger/ci in a repository's own workflow files only on Monday from 00:00 to 05:59 Paris time. In cplieger/ci itself, and for a cplieger/ci version that a workflow clones, it does so every night.
- Opens vulnerability fixes with a `security` label and never merges them automatically.
- Groups pins that move together into one pull request, such as a Go toolchain version and its per-architecture checksums, or TypeScript's native compiler pinned in a Dockerfile and in `package.json`.
- Offers no separate update of `modernc.org/libc`, because [`modernc.org/sqlite`](https://pkg.go.dev/modernc.org/sqlite#hdr-Fragile_modernc_org_libc_dependency) asks for the exact `libc` version its own `go.mod` names. An update of sqlite brings the version it needs. Security updates still come.
- Titles the pull request of a single dependency, and the squash commit made from it, with the package name and the new version: `update @typescript/native to v7.1.2` instead of `update dependency @typescript/native to v7.1.2`. The same goes for the word `module` on Go modules and `Docker` on image digest updates. A digest update still says `digest`, and a cplieger Go module is named by its path under `github.com/cplieger/`, such as `toolbelt/v3`. A grouped pull request keeps its group's name.
- Tracks version and checksum pins that no built-in manager reads, such as those in Dockerfiles, workflow files, shell scripts and `go.mod`, through custom managers.
- Ignores whole folders rather than disabling the updates inside them. By default every manager ignores a folder named `node_modules`, `bower_components`, `vendor`, `examples`, `test`, `tests`, `__tests__`, `fixtures`, `__fixtures__` or `testdata`, and mise's lock folders `.mise/locks` and `.config/mise/locks`, at any depth in the repository.

Three managers carry a shorter list of their own. `ignorePaths` is not mergeable, so a manager's own list replaces the default one instead of adding to it.

- The `docker-compose` and `dockerfile` managers ignore `node_modules`, `bower_components`, `vendor`, `fixtures`, `testdata` and mise's lock folders. Under `examples`, `test`, `tests`, `__tests__` and `__fixtures__` they still update the images a compose file or a Dockerfile declares.
- The `nuget` manager ignores `node_modules`, `bower_components`, `vendor`, `examples`, `__fixtures__`, `fixtures`, `testdata` and mise's lock folders. `config:recommended` gives it a list of its own that keeps test folders in, because a .NET test project carries real dependencies, so this preset extends that list, and nuget updates the projects under `test`, `tests` and `__tests__`.

Every other manager keeps the default list, the custom managers included, so the version and checksum pins in a Dockerfile under one of those folders stay ignored.

Ignoring the path suits what these folders hold. A manifest under a test, fixture or `testdata` folder is input data an analyzer or a test reads at the version the test chose, which can be a version that is deliberately impossible or was never published, or a copy of another project's file. `testdata` is Go's name for such a folder, and the go tool's `./...` patterns skip it. A copy under `vendor`, `node_modules` or `bower_components` is a dependency something else already installed, and one under `examples` is there for a reader to copy. `ignorePaths` filters each manager's file list before that manager parses anything, so no file under a folder that manager's list names is extracted. A rule that only disabled their dependencies would still extract them on every run and feed their versions into version lookups and the dependency dashboard, and it would not hold back a security update either, because Renovate adds a rule for each vulnerability alert that it applies last and that forces the dependency back on.

A deliberate hold on an ordinary update is a package rule that names the repository and the package and says why. A closed pull request is no hold: Renovate skips an update only while a closed pull request on the same branch and base carries the title it would give that update today, so a change to how the preset titles pull requests can bring the update back. The vulnerability rules described above override such a package rule.

`org-inherited-config.json` applies the preset to every cplieger repository. It extends `github>cplieger/.github`, which Renovate resolves to `default.json`. The self-hosted Renovate runner for the cplieger repositories reads it through Renovate's [`inheritConfig`](https://docs.renovatebot.com/self-hosted-configuration/#inheritconfig) option, so a cplieger repository needs no `renovate.json` of its own.

Another account can extend `github>cplieger/.github` too. The preset's rules also cover cplieger's own packages and repositories. Among them are the `@cplieger/web-terminal-engine` and `@cplieger/web-terminal-ui` npm packages, the docker-caddy build stages and the `ghcr.io/cplieger/*-runner` images, which Renovate leaves alone in Dockerfiles. To leave the cplieger-specific rules out, copy the general rules into your own preset. The preset requests no reviewers, so set `reviewers` in your own configuration if you want Renovate to request reviews.

The reusable workflows and the lint and format configs the repositories share live in [cplieger/ci](https://github.com/cplieger/ci).

## The two-branch Renovate preset

`two-branch.json` is a second preset, for a repository whose default branch is `dev` and whose `main` branch holds the released version. That repository's `renovate.json` extends `github>cplieger/.github:two-branch` alone, because `default.json` already applies through `inheritConfig`. Renovate then opens pull requests against both branches:

- On `dev`, every update both presets allow. Most open as soon as they are released. An npm package waits three days first, and so does every npm package behind it, the `golang` image one day and `docker/buildx` three days. Vulnerability fixes and cplieger's own packages never wait. Where `package.json` gives a range, an npm fix brings the newest version in it that is three days old, or a younger one when the fix itself is younger. Only then can it need a part that was released with it: its pull request stays red until that part is three days old, and then needs its rebase box ticked. Pre-releases of cplieger's own packages are accepted there. Lock-file maintenance runs daily.
- On `main`, only the updates Renovate merges automatically and that change what users receive, in one pull request each Saturday. Major updates, minor versions of Go and npm libraries wherever they are pinned (docker-caddy excepted, whose pins must not fall behind Caddy), of the Go toolchain and of base images, `devDependencies` and the TypeScript native compiler's Dockerfile pin (routine updates to both compiler pins reach `main` by promotion), files under example and test folders, workflow pins and lock-file maintenance stay on `dev`. cplieger's `httpwire`, `wiregen` and `access` libraries stay on `dev` too, because each one is merged by hand. Minor versions of the `renovate/renovate` base image still reach `main`.
- On `main`, updates of the `ghcr.io/actions/actions-runner` base image, minor versions included, skip the Saturday pull request and open as soon as they are released. GitHub stops sending jobs to a self-hosted runner that has not taken a new runner release within 30 days. After a critical security release, it pauses jobs to older runners at once.
- Vulnerability fixes open on both branches at once. Besides `security`, each one gets a label naming its update type, such as `security-patch`. A Go toolchain minor version gets `security-major`.
- On both branches, an fclones or ripgrep update also rewrites the crate license files under `licenses/crates/` in the same commit, so the image build accepts it without a manual step.
- In `cplieger/go`, Renovate merges into `dev` only at night, Paris time. The updates of cplieger's own Go modules go into one batched pull request that opens and updates from 00:00 to 05:59 and has the hours up to 03:59 to itself, so its checks can finish before another update merges and cuts new module tags. Every other update that merges unattended merges from 04:00 to 05:59, up to two per hourly run. Majors of these modules share one pull request, the `httpwire` and `wiregen` updates get one each, and both are merged by hand. The `sse` module keeps its wire group's pull request, which merges in the later hours. The repository releases all its modules from one queue on `dev`, so daytime merges of updates kept its own changes waiting for their releases.
- In cplieger's library repositories, listed in `default.json`, the `dev` updates of cplieger's own Go modules and npm packages go into one batched pull request a day, which opens and updates from 05:00 to 05:59 Paris time and merges once its checks pass. A tag cut later waits for the next day's batch. Majors share one pull request merged by hand. The updates the preset groups or splits on purpose keep their own pull requests in the same hour: the web client set, the `sse` wire group and `httpserver` with `jsonx`, each with its majors, one pull request merged by hand for each `httpwire`, `wiregen` and `access` update, and the `toolbelt` pair. On `main` their patches wait for the Saturday pull request. Applications keep taking the newest version of each cplieger package within three hours.

This project was built with AI assistance. The human maintainer defines architecture, supervises implementation, and makes all final decisions.
