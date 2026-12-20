# Maintainer setup

This repository (`industrial-math/.github`) holds everything that applies to the whole organisation.

| Path | Purpose |
|---|---|
| `profile/README.md` | Organisation front page on GitHub |
| `.github/CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md` | Default community files for every repository without its own |
| `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/` | Default PR and issue templates |
| `.github/workflows/pr-signoff.yml` | Reusable workflow *PR-signoff*: checks a PR with aisignoff (the declaration, and changes of protected files), sets labels |
| `.github/workflows/signoff-badges.yml` | Reusable workflow *Signoff-Badges*: publishes the README badges of the PR declarations |
| `.github/workflows/file-signoff.yml` | Reusable workflow *File-signoff*: file-level declarations with aisignoff (lint + badges) |
| `.github/workflows/julia-ci.yml` | Reusable workflow *Julia CI*: tests and Documenter docs of a Julia package, with the signoff report (see [below](#julia-packages-documenter)) |
| `.github/ISSUE_TEMPLATE/signoff-request.yml` | The issue form *Signoff: declare or attest files*, which IMGAgent turns into a `SIGNOFF.toml` pull request |
| `.github/workflows/zensical-docs.yml` | Reusable workflow *Zensical docs*: builds `docs/` with Zensical, adds the signoff report, and publishes it on GitHub Pages (see [below](#documentation-sites-zensical)) |
| `.github/workflows/reuse.yml`, `citation.yml`, `links.yml` | Reusable workflows *REUSE*, *Citation* and *Links* (see [Other checks](#other-checks)) |
| `workflow-templates/pypi-publish.yml` | Template *Publish to PyPI*: builds, tests and publishes a Python package by Trusted Publishing; a whole workflow, not a reusable one (see [below](#python-packages-pypi)) |
| `actions/setup-aisignoff/` | Installs aisignoff at the **organisation's version** (the variable `AISIGNOFF_VERSION`; its fallback is set there) and keeps its blame cache; used by every workflow above, and by a repository's own steps |
| `actions/publish-badges/` | Commits badge files to a repository's `badges` branch (File-signoff, Signoff-Badges) |
| `.github/workflows/pr-signoff-check.yml`, `file-signoff-check.yml`, `reuse-check.yml`, `SIGNOFF.toml` | This repository's own checks, with the reusable workflows above |
| `.github/workflows/workflow-lint.yml`, `.github/zizmor.yml`, `.github/dependabot.yml` | Checks of this repository's workflows (actionlint, zizmor), and Dependabot for their action versions |
| `workflow-templates/` | One-click versions of the caller workflows (*Actions → New workflow*) |
| `logos/` | Optional: logo kits (CC BY 4.0) |

This repository must be **public** for the defaults and the reusable workflows to work.

## 1. Organisation settings (once)

- **Actions → General:** allow `actions/*` and the actions your packages use (julia-actions, codecov, TagBot).
- **Actions → General → Workflow permissions:** "Read and write permissions" and "Allow GitHub Actions to create and approve pull requests" (needed for CompatHelper and Documenter).
- **Actions → General → Access** of *this* repository (`.github` → Settings → Actions → General → Access): "Accessible from repositories in the organization", so other repositories may call the reusable workflows.

## 2. Per repository

1. **Add the workflows.** Go to *Actions → New workflow* and pick **PR-signoff** and **Signoff-Badges** (and **File-signoff** for repositories that declare files with aisignoff, and **REUSE**, **Citation** or **Links** as fits, see [Other checks](#other-checks)) from the "By Industrial Mathematics Group" section. Or copy them by hand into `.github/workflows/` and replace `$default-branch` with `main`.
2. **Merge settings** (*Settings → General → Pull Requests*):
   - allow **merge commits** only, so the full history of each PR is kept,
   - default merge commit message: **"Pull request title and description"**. This puts the ticked declaration questions into the merge commit on `main`, where the badges read them. Merge on GitHub, not locally: a local merge doesn't carry the description.
3. **Protect `main`** (*Settings → Rules → Rulesets*, or *Branches → Branch protection*):
   - require a pull request before merging,
   - require the status check **`pr-signoff / check`**,
   - optionally require **`pr-signoff / protection`** too, in a ruleset of its own (see [The two checks](#the-two-checks-and-who-may-bypass-protection)).

   You don't need to require approvals; as the only maintainer you couldn't approve your own PRs.
   A private repository needs GitHub Team for this (see [Private repositories](#private-repositories)).
4. **Badges in the README** (replace `<Package>`):

```markdown
[![AI policy](https://img.shields.io/badge/AI_policy-declared-9558B2.svg)](https://github.com/industrial-math/.github/blob/main/.github/CONTRIBUTING.md#ai-assisted-contributions)
[![AI generation](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/industrial-math/<Package>.jl/badges/ai-generation.json)](https://www.industrial-mathematics.org/aisignoff/levels/#generation-g0-to-g3)
[![Human review](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/industrial-math/<Package>.jl/badges/ai-human-review.json)](https://www.industrial-mathematics.org/aisignoff/levels/#human-review-h0-to-h3)
[![AI review](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/industrial-math/<Package>.jl/badges/ai-review.json)](https://www.industrial-mathematics.org/aisignoff/levels/#ai-review-a0-to-a3)
```

The three dynamic badges show "no declarations yet" until the first declared PR is merged. Run the *Signoff-Badges* workflow once by hand (*Actions → Signoff-Badges → Run workflow*) to create the `badges` branch.

## What PR-signoff checks

*PR-signoff* is aisignoff's check of a pull request before the merge (`aisignoff check-pr`, at the organisation's
version or the one in the input `aisignoff-version`; 0.60 or later): one parser and one set of rules for the PR
template, the merge commit and `SIGNOFF.toml`. It runs once per pull request and gives two results, each a check.

### The two checks, and who may bypass Protection

| Check | Asks | Red means |
|---|---|---|
| **`pr-signoff / check`** (Candidate) | Is what the pull request proposes valid: the declaration, the files and lines, the review records, the gate's rules? | Something has to be fixed in the pull request |
| **`pr-signoff / protection`** (Protection) | Does it leave the protected files alone? | A maintainer decides whether the change is wanted. It says nothing about the declaration |

With `[history]` before or after the change, the protected files are `SIGNOFF.toml` (all of it, also comments and
annotations), `.github/aisignoff-gate.toml`, `.git-blame-ignore-revs` (and the file `[history]` names instead),
`.github/workflows`, `.github/actions` and `CODEOWNERS`. Without `[history]` Protection doesn't apply and is green.
It is also red when it couldn't compare, for example while the pull request still has to take the base branch in.

A repository requires both checks, or only `pr-signoff / check`. Then Protection is a hint: **whoever can merge can
also change the protected files**, and lower gate rules count for the pull request that lowers them. The maintainer
first requires `pr-signoff / protection` on their own repositories only. The third job, `pr-signoff / evaluate`, only
computes the results: don't require it.

To let maintainers, and nobody else, merge protected changes, use **two rulesets** for `main` (*Settings → Rules →
Rulesets*), because a bypass always covers a whole ruleset:

1. the ruleset that requires a pull request and `pr-signoff / check`, as it is today;
2. a second one that has only *Require status checks to pass* with `pr-signoff / protection`, and in its *Bypass list*
   the role *Repository admin* (or *Maintain*, or a team) with **For pull requests only**.

A maintainer then merges a protected change with the bypass on the pull request page. Candidate still has to pass,
unless the first ruleset lets them bypass it too.
The input `allow-protected-change`, which did this by the PR author's permission, is ignored since aisignoff 0.61:
remove it from the caller.

### What Candidate checks

- **Every repository:** the ticked AI declaration must be complete on its own: generation and human review, the models
  (G1–G3) and the responsible human (the author, or `Responsible person: @login` for PRs opened by bots). It declares
  no AI review: that is a record file in the review folder, which Candidate checks with the files. In a repository
  without `SIGNOFF.toml`, the description is all it checks.
- **With `SIGNOFF.toml`:** also every file, and with `[history]` every line, of the merge preview, with the gate's
  rules as the pull request proposes them (Protection reports a change of the rules).
  With this, *File-signoff* on pull requests checks the same files again; keep it for pushes, merge queues and
  badges.
- **In every repository, the PR has to contain the base branch's current tip:** when the base moved, both checks fail
  and ask to merge or rebase it in (a review of a file that both changed is then recorded again; the other reviews
  stay). Turn on *Require branches to be up to date before merging* so the checks run again after each sync.
- **Labels:** when Candidate passes, the pull request gets the labels `ai:G*`, `human:H*` and `ai-review:A*`, whatever
  Protection says. Otherwise it has none of them.
- The repository callers don't change: the workflow is still triggered by `pull_request_target` (also on `edited`),
  and `pr-signoff / check` keeps its name.

## Optional: file-level declarations (aisignoff)

For repositories with results, data or papers, or with casual single-commit uploads:

1. **Once for the organisation:** every workflow installs aisignoff from PyPI through `actions/setup-aisignoff`, at the **organisation's version**: the organisation's Actions variable `AISIGNOFF_VERSION` (*Organisation settings → Secrets and variables → Actions → Variables*), which PR-signoff, File-signoff, Signoff-Badges, Zensical docs and Julia CI read. Where it isn't visible, and in a repository's own steps that don't pass it, the fallback counts: `ORG_VERSION` in [`actions/setup-aisignoff/action.yml`](actions/setup-aisignoff/action.yml), now 0.61.0. Raise both together to update every repository at once, after checking the aisignoff changelog for **Breaking** changes; a repository can set the input `aisignoff-version` itself to differ. aisignoff is back on 0.x versions: the order of releases is 0.14, 1.0.0rc1 to 1.0.0rc10, 0.15.0, so 0.15.0 has everything the release candidates had, and "1.0.0rcN or later" in these docs includes 0.15.0 ([Versions](https://www.industrial-mathematics.org/aisignoff/compatibility/#versions)). Pin an exact version; a range such as `>=1.0.0rc6` doesn't include 0.15.0. The action also keeps aisignoff's [blame cache](https://www.industrial-mathematics.org/aisignoff/cache/) between runs, so that a run only blames the commits since the last one on the default branch.
2. **Per repository:** add the **File-signoff** workflow (*Actions → New workflow*), and `SIGNOFF.toml`: write `@IMGAgent signoff` in an issue to have it set up, or run `aisignoff init …` and `aisignoff annotate …` yourself. It runs `aisignoff lint` on every push, PR and merge queue run, and on pushes to `main` it publishes the badges:

```markdown
[![AI generation (files)](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/industrial-math/<repo>/badges/aisignoff-generation.json)](https://github.com/industrial-math/aisignoff)
[![Human review (files)](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/industrial-math/<repo>/badges/aisignoff-human-review.json)](https://github.com/industrial-math/aisignoff)
[![AI review (files)](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/industrial-math/<repo>/badges/aisignoff-ai-review.json)](https://github.com/industrial-math/aisignoff)
[![AI review findings (files)](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/industrial-math/<repo>/badges/aisignoff-findings.json)](https://github.com/industrial-math/aisignoff)
```

   The findings badge shows what the last independent AI review of each file found
   (F0–F3, or F- where no review with findings has covered it since it last changed).

   **Without `SIGNOFF.toml`**, *File-signoff* skips the check with a warning that says how to set it up.

   **The report as a website.** *File-signoff* uploads the interactive folder report as the artifact
   `aisignoff-report` on every run. As a website, the report belongs in the repository's documentation:
   *Zensical docs* adds it at `https://www.industrial-mathematics.org/<repo>/signoff/` by itself
   ([below](#documentation-sites-zensical)), and a Julia package writes it into its Documenter docs
   ([below](#julia-packages-documenter)). A repository without documentation gets a site with
   `@IMGAgent docs make`. The report shows the text of every file, like a public repository.

   The inputs `setup`, `setup-recheck`, `setup-history`, `pages` and `pages-path` are gone: they are still
   accepted, do nothing and give a warning; remove them from the caller (and `pull-requests: write`,
   `pages: write` and `id-token: write`, which File-signoff no longer needs).
3. Optionally require the status check **`file-signoff / lint`** on `main`.
4. Optionally install the IMGAgent App on the repository for the signoff form and `@IMGAgent signoff`, see
   [below](#signoff-requests-the-form-and-imgagent).

Both systems can run side by side: the PR check and its badges describe changes, aisignoff describes files. They use different badge files on the same `badges` branch.

### Signoff requests: the form and @IMGAgent

Group members can declare or attest files without TOML or git: with the issue form **Signoff: declare or attest
files** (an organisation default, `.github/ISSUE_TEMPLATE/signoff-request.yml`), or by writing
`@IMGAgent signoff` and, in their own words, what to record. The organisation's bot **IMGAgent** (a GitHub App,
its own repository `IMGAgent/imgagent`) turns either into a pull request that changes `SIGNOFF.toml` with
`aisignoff annotate` / `attest`, checked by `aisignoff lint`; the requester reviews, ticks and merges it.

- **Per repository:** install the IMGAgent App on it (*Organisation settings → GitHub Apps → IMGAgent*); it needs
  a `SIGNOFF.toml`. No workflow file. Setup, permissions and settings: IMGAgent's README.
- The pull requests follow the PR template ("Responsible person: @requester", G0 for the form, G1 and the model for
  `@IMGAgent signoff`), so *PR-signoff* checks them; as an App's pull requests, they start the checks as usual.
- Repositories with their own `.github/ISSUE_TEMPLATE/` folder don't see the organisation's forms: copy
  `signoff-request.yml` into it. Optionally create a label `signoff-request`, which the form applies if it exists.
- IMGAgent also writes documentation: `@IMGAgent docs make`, `docs update` and `docs ask` (see
  [Documentation sites](#documentation-sites-zensical)).

## Documentation sites (Zensical)

Repositories with a documentation site in `docs/` and a `zensical.toml` ([Zensical](https://zensical.org)) build
and publish it with the reusable workflow *Zensical docs*:

1. **Per repository:** *Actions → New workflow* → **Zensical docs**, and *Settings → Pages → Source:*
   **GitHub Actions**.
2. Pull requests that touch `docs/` or `zensical.toml` build the site, so a broken page or config fails before the
   merge (require the check **`docs / build`** on `main` if you like). Pushes to `main` and manual runs build and
   deploy it to `https://www.industrial-mathematics.org/<repo>/`; set that as `site_url`.
3. **The signoff report:** in a repository with `SIGNOFF.toml`, the build adds aisignoff's folder report at
   `<site>/signoff/` (input `signoff-report-path`; `signoff-report: false` leaves it out). Link it from the
   navigation of `zensical.toml` if you like. On a pull request the report marks the lines it changes, and the
   built site is uploaded as the artifact `site`. The template builds on every push to `main`, so the report
   stays current; a caller that still has a `paths:` filter on `push` only updates it with the docs.
4. No site yet? `@IMGAgent docs make` in an issue writes `docs/` and a complete `zensical.toml` as a pull request.
5. Zensical is pinned by the input `zensical-version` (default `0.1.3`). Raise the default here to update every
   repository at once after a test build; a repository can set its own. `deploy: false` only builds.

## Julia packages (Documenter)

The report is a page of the Documenter docs, built by the package's CI. The reusable workflow **Julia CI**
(`julia-ci.yml`) is that whole CI: tests on every Julia version of the matrix, coverage to Codecov, and the docs
with the report at the organisation's version (the variable `AISIGNOFF_VERSION`), so raising the variable updates
every package's report and the package's `CI.yml` never changes. Pick **Julia CI** under
*Actions → New workflow*, or copy [`workflow-templates/julia-ci.yml`](workflow-templates/julia-ci.yml) over
`.github/workflows/CI.yml` and replace `$default-branch` with `main`. The essential part:

```yaml
jobs:
  ci:
    uses: industrial-math/.github/.github/workflows/julia-ci.yml@main
    secrets:
      CODECOV_TOKEN: ${{ secrets.CODECOV_TOKEN }}
    with:
      julia-versions: '["1.12", "1"]'   # the default; "1" is the latest release
      xvfb: true                        # tests and docs/make.jl under xvfb-run (GLMakie)
```

Its other inputs: `os` (runners as JSON, default `["ubuntu-latest"]`), `coverage`, `docs`, `docs-julia-version`
(default `"1"`), `aisignoff-report`, `aisignoff-version` (empty: the organisation's version) and `report-title`
(default: the repository's name). The caller grants `actions: write`, `contents: write`, `statuses: write` and
`pull-requests: read` for the docs job, as in the template. The check names become `ci / Julia 1.12 - ubuntu-latest`,
`ci / Documentation`, `ci / Tests` and so on; update the ruleset of `main` if it requires the old ones. Require
**`ci / Tests`**: it passes when every test job passed, so its name stays the same whatever the matrix is (the
versions of a pull request, the test groups). The job uses the caller's `actions: read` permission (or higher)
to verify each expected test leg. It retries API errors and missing or unfinished legs up to five times.
A partial rerun missing successful legs from the current attempt fails by design. Re-run all jobs.
Keep one `Tests` job per caller workflow.

**HyperCloud grouped CI rollout**

1. Merge HyperCloudCore.jl #125 and HyperCloud.jl #103 under the existing rules. The grouped callers fail
   with “is not a test group” until their corresponding test dispatcher is on main.
2. Land org CI patches 1–3. Obtain a successful ungrouped `ci / Tests` run with the existing caller in
   each package. Re-run all jobs on every remaining open PR. Partial reruns reuse the original reusable
   workflow SHA.
3. In each package's main ruleset, replace the two required Julia matrix checks with `ci / Tests` from
   GitHub Actions (integration ID `15368`). Keep all signoff requirements.
4. Land the grouped package callers (patches 4 and 5).

A long test suite can run as **one job per test group**: `test-groups` (a JSON list of names) is a matrix dimension,
and each job sets the environment variable named by `test-group-env` to its group, which the package's
`test/runtests.jl` reads to run only that group (HyperCloudCore.jl: `HYPERCLOUDCORE_TEST_GROUP`). The wall time is
then the longest group plus the setup of a job instead of the whole suite; the union of the groups must be the
whole suite (a group missing from the list doesn't run). The groups of a Julia version share one depot cache.
Only the first group can populate it after its tests pass, and the other groups only restore it. Put the group
that loads the most dependencies first. The exact cache key rotates each UTC ISO week and can restore the
latest archive with the same runner, architecture, Julia versions and dependency file hash. The weekly exact
miss lets the writer save the depot after dependency resolution and precompilation, even when project files
are unchanged. If no compatible archive is available, the jobs start cold. Ungrouped jobs retain the original
Julia cache. Grouped callers can also set `julia-num-threads` (`JULIA_NUM_THREADS` of the tests, e.g. `"auto"`), `julia-versions-pr` (fewer versions in
pull requests, all of them on pushes to `main` and tags), `coverage-version` (coverage, whose instrumentation slows
the tests, on one version only) and `coverage-pr: false` (no coverage in pull requests):

```yaml
    with:
      test-groups: '["schemes", "blocks", "blocks-2", "walls", "core", "pipeline", "backends-a", "backends-b"]'
      test-group-env: HYPERCLOUDCORE_TEST_GROUP
      julia-versions-pr: '["1.12"]'
      coverage-version: "1.12"
```

The test check names then end in the group (`ci / Julia 1.12 - ubuntu-latest - schemes`).

`tests-skip-paths` is a JSON array of git globs (for example `'["docs/**", "**/*.md"]'`). A PR to the default branch
may skip tests when its merge preview changes only those paths. The `ci / Tests` check verifies the explicit
skip and documentation still builds. Stacked PRs always run tests so a docs-only decision against a stack base
cannot be reused when retargeted to the default branch. Pushes and tags always run tests. Invalid globs, malformed
input and an unavailable diff all run tests. Each slash-separated segment uses ASCII letters, digits,
dots, underscores and hyphens, optionally with one leading or trailing `*`. Whole segments can be
`*` or `**`. Empty segments, `.` and `..` are rejected. Both paths of a rename must match.
Workflow-level `paths-ignore` can leave required checks pending.

Documentation waits for successful tests by default. Set `docs-parallel: true` to build independently
as `ci / Documentation (parallel)`. On pushes to main and tags, this allows docs to deploy when tests fail.

The docs themselves stay in the package: a page `docs/src/aisignoff.md` with an iframe on `assets/aisignoff.html`
(as in HyperCloudCore.jl), `"AI Signoff Report" => "aisignoff.md"` in `pages` of `docs/make.jl`, and
`docs/src/assets/aisignoff.html` in `.gitignore`. `deploydocs` publishes it.

A package with its own CI adds the report before `make.jl` in its docs job, after a checkout with `fetch-depth: 0`:

```yaml
- uses: industrial-math/.github/actions/setup-aisignoff@main   # ORG_VERSION, or the input version
  with:
    cache: restore
- name: AI signoff report
  continue-on-error: true
  env:
    SINCE: ${{ github.event_name == 'pull_request' && 'HEAD^1' || '' }}
  run: aisignoff report --html docs/src/assets/aisignoff.html --title "<Package>.jl" --with-source ${SINCE:+--since "$SINCE"}
```

## Python packages (PyPI)

Python packages are published to PyPI from a GitHub release, with
[Trusted Publishing](https://docs.pypi.org/trusted-publishers/): no API token is stored anywhere. PyPI trusts one
workflow file of one repository, and it can't be a reusable workflow
([pypi/warehouse#11096](https://github.com/pypi/warehouse/issues/11096)). So the template
[`workflow-templates/pypi-publish.yml`](workflow-templates/pypi-publish.yml) is the whole workflow, copied into the
package: a change here reaches a package only when it copies the template again (a `.github/dependabot.yml` with
`github-actions` keeps its pinned action versions current, see [Other checks](#other-checks)). It uses
`astral-sh/setup-uv` and `pypa/gh-action-pypi-publish`, which *Actions → General* of the organisation must allow.

1. **Add the workflow:** *Actions → New workflow* → **Publish to PyPI**, saved as `.github/workflows/publish.yml`
   (or copy the template there). PyPI checks the file name: a file with another name must be named so on PyPI too.
2. **PyPI side:** on pypi.org, *Your projects → the project → Publishing → Add a new publisher → GitHub*: owner
   `industrial-math`, the repository's name, workflow `publish.yml`, environment `pypi`. A package that isn't on
   PyPI yet gets a *pending publisher* (*Your account → Publishing*), which also names the PyPI project and creates
   it on the first upload.
3. **GitHub side:** *Settings → Environments → New environment* `pypi`. Optionally add required reviewers (every
   upload then waits for an approval) and limit its deployment tags to `v*`.
4. **Optional TestPyPI:** the same publisher on test.pypi.org with the environment `testpypi`, and a GitHub
   environment `testpypi`. *Actions → Publish to PyPI → Run workflow* with **testpypi** ticked uploads the build
   there; a manual run without it only builds and tests.

The package needs a **static version** (`version = "X.Y.Z"` in `[project]` of `pyproject.toml`; a dynamic one, from
hatch-vcs or setuptools-scm, needs the version step adapted), a committed **`uv.lock`** and **pytest** in its dev
dependencies (`uv add --dev pytest`); a package with other tests adapts the *Test* step.

**A release:** raise `version` in `pyproject.toml` in a pull request and merge it, then publish a GitHub release
with the tag `vX.Y.Z` of exactly that version (*Releases → Draft a new release*, or
`gh release create vX.Y.Z --generate-notes`). The workflow then

- checks that the tag is `v` + the version in `pyproject.toml`, and fails otherwise,
- runs `uv sync --locked` (a `uv.lock` that doesn't match `pyproject.toml` fails) and `uv run --locked pytest -q`,
- builds the sdist and the wheel with `uv build --no-sources`, checks them with `twine check --strict` and that
  every file carries the version,
- uploads them as the artifact `dist`, and a separate job `publish` in the environment `pypi` (with the TestPyPI job the
  only one with `id-token: write`) uploads that artifact to PyPI with `pypa/gh-action-pypi-publish`, which adds attestations.

**First release checklist:** publisher (or pending publisher) on PyPI with the right file name and environment;
environment `pypi` on GitHub; `uv.lock` committed and the tests green; `name`, `version`, `readme`, `license` and
`requires-python` in `pyproject.toml`; optionally a dry run to TestPyPI first. A version on PyPI can't be uploaded
again, even after deleting it: a failed or wrong release gets a new version.

## Other checks

Reusable workflows for any repository, each with a template under *Actions → New workflow*:

| Workflow | Check | What it does |
|---|---|---|
| **REUSE** | `reuse / lint` | `reuse lint` on pushes and pull requests: every file needs copyright and licence information (SPDX headers or `REUSE.toml`) and every licence its text in `LICENSES/` ([REUSE](https://reuse.software)). To start: `pipx run reuse download --all` and a `REUSE.toml`, as in this repository |
| **Citation** | `citation / validate` | Validates `CITATION.cff` with cffconvert when it changes, so that GitHub's *Cite this repository* and Zenodo can read it |
| **Links** | `links / check` | Dead links in the Markdown files (lychee), on pull requests that change them and weekly; inputs `paths` and `args` (e.g. `--exclude doi.org`) |

Dependabot keeps the action versions of this repository current (`.github/dependabot.yml`). In a repository with
its own workflows, the same file (`package-ecosystem: github-actions`) does it there; its pull requests skip
PR-signoff.

## Private repositories

Everything works in a private repository, with three differences:

- **No required checks on GitHub Free.** GitHub doesn't enforce branch protection or rulesets in a private
  repository of an organisation on GitHub Free, so the checks of *PR-signoff* and *File-signoff* still run and show red or green,
  but can't block a merge (section 2, step 3). That needs GitHub Team, which academic organisations get free
  through GitHub Education.
- **No GitHub Pages on GitHub Free**, so no *Zensical docs* site and no report on it; the report is still the
  artifact `aisignoff-report` of every *File-signoff* run.
- **Badges and links from outside don't work:** shields.io can't read the `badges` branch of a private
  repository, so the README badges show an error. The workflows still write them.

Actions minutes of private repositories are limited (public ones are free). A self-hosted runner saves them.

## Self-hosted runner

Every reusable workflow (PR-signoff, File-signoff, Signoff-Badges, Zensical docs, REUSE, Citation, Links) has
the input **`runs-on`**: the runner for its jobs, `ubuntu-latest` by default. The organisation's runner has the
label **`private-runner`**, because that is the only kind of repository it is for. Workflows ask for it through
the organisation variable **`PRIVATE_RUNNER`** (value `private-runner`), which is visible only to the private
repositories selected for it:

```yaml
jobs:
  file-signoff:
    uses: industrial-math/.github/.github/workflows/file-signoff.yml@main
    with:
      runs-on: ${{ vars.PRIVATE_RUNNER }}             # the organisation variable; unset: ubuntu-latest
      # runs-on: ${{ vars.PRIVATE_RUNNER_LARGE }}     # a large runner: '["private-runner", "large"]'
      # runs-on: private-runner                       # one label, without the fallback
      # runs-on: '{"group": "private-runner"}'        # any runner of a runner group
```

An empty value is `ubuntu-latest`, so with `${{ vars.PRIVATE_RUNNER }}` the same workflow runs on the
organisation's runner in the repositories selected for the variable and on GitHub's runners everywhere else,
public repositories included. Moving a repository on or off the runner is a settings change, not a commit, and
the check names don't change. A repository variable of the same name overrides the organisation's.

**The runner** is set up in
[industrial-math/private-runner](https://github.com/industrial-math/private-runner)
(a container for Podman quadlets or Docker Compose). It registers with the label `private-runner` only (no
`self-hosted` default label), so that no other job lands on it. What the jobs need from a runner:

- outbound HTTPS to GitHub (github.com, api.github.com, `*.actions.githubusercontent.com`,
  `*.blob.core.windows.net`) and PyPI;
- for `actions/setup-python` (REUSE, Citation, Zensical docs, and aisignoff when the runner doesn't have it): an
  Ubuntu release that GitHub builds Python for, x64 or arm64;
- no Docker: REUSE installs `reuse` from PyPI (input `reuse-version`) instead of the Docker action;
- `actions/setup-aisignoff` uses an `aisignoff` already on the runner's `PATH` if it is the version the job asks
  for (the input `aisignoff-version`, else the variable `AISIGNOFF_VERSION`, else `ORG_VERSION`), and skips Python
  and PyPI. On a mismatch the job installs its own, which is slower but gives the same result.

**Only for private repositories.** A runner runs whatever steps a job sends it, and `runs-on` is no access
control. In a public repository, anyone can open a pull request from a fork that changes the caller workflow to
`runs-on: private-runner` with steps of their own; and *PR-signoff* runs on `pull_request_target`, which starts
for fork pull requests without the "approve workflows from outside contributors" gate. In a private repository
only people with access can do either, which is why the runner can keep running between jobs (no new container
per job) and keep its caches. In the organisation's settings (*Actions → Runner groups*), allow the runner's
group only for the private repositories that use it, and leave *Allow public repositories* off.

## Minimum levels per repository

Minimum levels belong to the **gate**: a `[[review]]` rule by path in the repository's `.github/aisignoff-gate.toml`
(on top of the organisation's default, `aisignoff/gate.toml` in this repository), with `min-human` and `min-ai`:

```toml
version = 1
inherit = true

[[review]]
path = "src/**"
min-human = "H2"
min-ai = "A1"
```

The PR check applies the rules **as the pull request proposes them**. So that a pull request can't lower the bar for
itself unnoticed, a change of the gate file turns `pr-signoff / protection` red: require that check where it matters
([above](#the-two-checks-and-who-may-bypass-protection)). `lint` of `main` never applies the rules to what has landed. See "The gate" in the aisignoff documentation.

## Repositories on older formats

aisignoff reads only `SIGNOFF.toml` with `version = 4`, without the keys of earlier releases (`[policy]`,
`merge-method`, `[review] recheck`) and without AI reviews in it (they go into record files of the review folder).
A repository on an older format fails *PR-signoff* and *File-signoff* until it is converted: see
[Upgrading](https://www.industrial-mathematics.org/aisignoff/migrating/). Commit the conversion to `main` directly:
the check of a pull request reads `SIGNOFF.toml` of `main`, which it can't load until then.

## How it fits together

```
feature branch ──(anything goes)──► PR into main
                                     │  template asks for the declaration
                                     │  "pr-signoff / check" validates it with aisignoff, sets ai:G* / human:H* / ai-review:A* labels
                                     │  "pr-signoff / protection" reports changes of protected files
                                     ▼
                              merge commit ──► "title and description" on main, with the ticks
                                                 │
                                                 ▼
                              "Signoff-Badges" workflow ──► badges branch ──► README badges
```

- The declaration is only enforced for PRs into `main`. Commits on other branches are not checked. Draft PRs are checked too, so problems show up early, but only the state at merge counts.
- PRs opened by dependency update bots (Dependabot, and CompatHelper as `github-actions[bot]` from its branches `compathelper/*`) skip both checks, also when they change workflow files. Other bots, AI agents and other PRs of `github-actions[bot]` don't.
- Commits from before the policy have no declaration and are not counted in the badges. Commits declared with the trailer lines of earlier templates still count.

## Forgejo mirrors

The declarations are part of the merge commit messages, so they are mirrored as-is. The checks and badges run on GitHub only.
