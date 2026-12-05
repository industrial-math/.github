# Maintainer setup

This repository (`industrial-math/.github`) holds everything that applies to the whole organisation.

| Path | Purpose |
|---|---|
| `profile/README.md` | Organisation front page on GitHub |
| `.github/CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md` | Default community files for every repository without its own |
| `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/` | Default PR and issue templates |
| `.github/workflows/pr-signoff.yml` | Reusable workflow *PR-signoff*: checks the AI declaration of a PR with aisignoff, sets labels |
| `.github/workflows/signoff-badges.yml` | Reusable workflow *Signoff-Badges*: publishes the README badges of the PR declarations |
| `.github/workflows/file-signoff.yml` | Reusable workflow *File-signoff*: file-level declarations with aisignoff (lint + badges) |
| `.github/workflows/julia-signoff.yml` | Reusable workflow *Julia signoff*: PR-signoff, File-signoff and Signoff-Badges from one caller file (see [below](#julia-packages)) |
| `.github/ISSUE_TEMPLATE/signoff-request.yml` | The issue form *Signoff: declare or attest files*, which IMGAgent turns into a `SIGNOFF.toml` pull request |
| `.github/workflows/zensical-docs.yml` | Reusable workflow *Zensical docs*: builds `docs/` with Zensical, adds the signoff report, and publishes it on GitHub Pages (see [below](#documentation-sites-zensical)) |
| `.github/workflows/reuse.yml`, `citation.yml`, `links.yml` | Reusable workflows *REUSE*, *Citation* and *Links* (see [Other checks](#other-checks)) |
| `actions/setup-aisignoff/` | Installs aisignoff at the **organisation's version** (set there, in one place) and keeps its blame cache; used by every workflow above, and by a repository's own steps |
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

1. **Add the workflows.** Go to *Actions → New workflow* and pick **PR-signoff** and **Signoff-Badges** (and **File-signoff** for repositories that declare files with aisignoff, and **REUSE**, **Citation** or **Links** as fits, see [Other checks](#other-checks)) from the "By Industrial Mathematics Group" section. Or copy them by hand into `.github/workflows/` and replace `$default-branch` with `main`. A Julia package takes **Julia signoff** instead, one file for all three ([Julia packages](#julia-packages)).
2. **Merge settings** (*Settings → General → Pull Requests*):
   - allow **merge commits** only, so the full history of each PR is kept,
   - default merge commit message: **"Pull request title and description"**. This puts the ticked declaration questions into the merge commit on `main`, where the badges read them. Merge on GitHub, not locally: a local merge doesn't carry the description.
3. **Protect `main`** (*Settings → Rules → Rulesets*, or *Branches → Branch protection*):
   - require a pull request before merging,
   - require the status check **`pr-signoff / check`**.

   You don't need to require approvals; as the only maintainer you couldn't approve your own PRs.
   A private repository needs GitHub Team for this (see [Private repositories](#private-repositories)).
4. **Badges in the README** (replace `<Package>`):

```markdown
[![AI policy](https://img.shields.io/badge/AI_policy-declared-9558B2.svg)](https://github.com/industrial-math/.github/blob/main/.github/CONTRIBUTING.md#ai-assisted-contributions)
[![AI generation](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/industrial-math/<Package>.jl/badges/ai-generation.json)](https://github.com/industrial-math/.github/blob/main/.github/CONTRIBUTING.md#g-generation)
[![Human review](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/industrial-math/<Package>.jl/badges/ai-human-review.json)](https://github.com/industrial-math/.github/blob/main/.github/CONTRIBUTING.md#h-human-review)
[![AI review](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/industrial-math/<Package>.jl/badges/ai-review.json)](https://github.com/industrial-math/.github/blob/main/.github/CONTRIBUTING.md#a-ai-review)
```

The three dynamic badges show "no declarations yet" until the first declared PR is merged. Run the *Signoff-Badges* workflow once by hand (*Actions → Signoff-Badges → Run workflow*) to create the `badges` branch.

## What PR-signoff checks

*PR-signoff* is aisignoff's check of a pull request before the merge (`aisignoff lint --declare-from`, pinned by
the input `aisignoff-version`): one parser and one set of rules for the PR template, the merge commit and
`SIGNOFF.toml`.

- **Every repository:** the ticked AI declaration must be complete on its own: the levels, the models (G1–G3),
  the reviewing model (A1–A3), the line `AI-Review-Findings:` (A1–A3;
  any severity passes), the review report (A2, A3) and the responsible human (the author, or
  `Responsible person: @login` for PRs opened by bots). In a repository without `SIGNOFF.toml`, that's all it checks.
- **With `SIGNOFF.toml`:** also every file, and with `[history]` every line, of GitHub's merge preview, with the
  gate's rules of the base branch, so a PR can't lower the bar for itself. A PR that changes `exclude`, `[history]` or
  `[review] dir`, the entries of `.git-blame-ignore-revs` (or removes `SIGNOFF.toml`) fails, also for maintainers: they
  commit such changes to `main` directly (with `undeclared = "error"`, give the commit message "Key: value" lines, such
  as `AI-Generation: G0`). A repository can instead let PR authors with some permissions make them, with the input
  `allow-protected-change` (for example `admin,maintain`; aisignoff 0.30 or later): the job summary then says that the
  PR changes them. The permission is the PR author's, so anyone who can push to that PR's branch can add such a change.
  With this, *File-signoff* on pull requests checks the same files again; keep it for pushes, merge queues and
  badges.
- The repository callers don't change: the check is still `pr-signoff / check`, triggered by
  `pull_request_target` (also on `edited`), and still sets the `ai:G*`, `human:H*` and `ai-review:A*` labels.

## Optional: file-level declarations (aisignoff)

For repositories with results, data or papers, or with casual single-commit uploads:

1. **Once for the organisation:** every workflow installs aisignoff from PyPI through `actions/setup-aisignoff`, at the **organisation's version**, `ORG_VERSION` in [`actions/setup-aisignoff/action.yml`](actions/setup-aisignoff/action.yml). Raise it there to update every repository at once (PR-signoff, File-signoff, Signoff-Badges and the report in the docs alike), after checking the aisignoff changelog for **Breaking** changes; a repository can set the input `aisignoff-version` itself to differ. aisignoff is back on 0.x versions: the order of releases is 0.14, 1.0.0rc1 to 1.0.0rc10, 0.15.0, so 0.15.0 has everything the release candidates had, and "1.0.0rcN or later" in these docs includes 0.15.0 ([Versions](https://www.industrial-mathematics.org/aisignoff/compatibility/#versions)). Pin an exact version; a range such as `>=1.0.0rc6` doesn't include 0.15.0. The action also keeps aisignoff's [blame cache](https://www.industrial-mathematics.org/aisignoff/cache/) between runs, so that a run only blames the commits since the last one on the default branch.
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
   ([below](#the-signoff-report-in-the-documenter-docs)). A repository without documentation gets a site with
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

## Julia packages

### One workflow file: Julia signoff

A Julia package needs a single caller for all its signoff checks: pick **Julia signoff** under *Actions → New
workflow* (or copy [`workflow-templates/julia-signoff.yml`](workflow-templates/julia-signoff.yml) and replace
`$default-branch` with `main`). It calls the reusable workflow `julia-signoff.yml`, which runs PR-signoff on
pull requests, File-signoff on pushes, pull requests and merge queues, and Signoff-Badges on pushes to `main`, all
at the organisation's aisignoff version. Raising `ORG_VERSION` or changing a check here updates every package;
the caller itself never changes. The whole file:

```yaml
name: Signoff
on:
  pull_request_target:
    branches: [main]
    types: [opened, edited, synchronize, reopened, ready_for_review]
  pull_request:
  push:
    branches: [main]
  merge_group:
  workflow_dispatch:
permissions:
  contents: write
  pull-requests: write
  issues: write
jobs:
  signoff:
    uses: industrial-math/.github/.github/workflows/julia-signoff.yml@main
```

Moving a package over:

1. Add the caller, and delete `pr-signoff.yml`, `file-signoff.yml` and `signoff-badges.yml` from
   `.github/workflows/`, in the same pull request. Leave out `aisignoff-version`, so the organisation's version
   applies; its inputs `weight`, `allow-protected-change` and `runs-on` are those of the workflows it replaces.
2. The required status check changes its name: replace **`pr-signoff / check`** with
   **`signoff / pr-signoff / check`** in the ruleset of `main` (and `file-signoff / lint` with
   `signoff / file-signoff / lint`, if required) once the pull request is merged. The old name would otherwise
   wait forever on the next pull request. The pull request that adds the caller is still checked by the old
   `pr-signoff.yml` of `main`, because `pull_request_target` runs the workflow of the base branch.
3. In the docs job (below), remove `version:` from `setup-aisignoff`, so the report uses the organisation's
   version too.

A skipped job shows up only under its short name (`signoff / pr-signoff` on a `pull_request` run), never under the
name of the required check inside it, so it can't stand in for that check. The badges branch, labels and badge
URLs stay as they are.

### The signoff report in the Documenter docs

The report is a page of the Documenter docs. In the docs job of `CI.yml`, check out with `fetch-depth: 0`, and
before `make.jl`:

```yaml
- uses: industrial-math/.github/actions/setup-aisignoff@main   # the organisation's version
  with:
    cache: restore
- name: AI signoff report
  continue-on-error: true
  env:
    SINCE: ${{ github.event_name == 'pull_request' && 'HEAD^1' || '' }}
  run: aisignoff report --html docs/src/assets/aisignoff.html --title "<Package>.jl" --with-source ${SINCE:+--since "$SINCE"}
```

Then a page `docs/src/aisignoff.md` with an iframe on `assets/aisignoff.html` (as in HyperCloudCore.jl),
`"AI Signoff Report" => "aisignoff.md"` in `pages` of `docs/make.jl`, and `docs/src/assets/aisignoff.html` in
`.gitignore`. `deploydocs` publishes it.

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
  repository of an organisation on GitHub Free, so `pr-signoff / check` and `file-signoff / lint` still run and show red or green,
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
label **`private-runner`**, because that is the only kind of repository it is for:

```yaml
jobs:
  file-signoff:
    uses: industrial-math/.github/.github/workflows/file-signoff.yml@main
    with:
      runs-on: private-runner                         # one label
      # runs-on: '["self-hosted", "linux"]'           # several labels, all of which the runner must have
      # runs-on: '{"group": "private-runner"}'        # any runner of a runner group
      # runs-on: ${{ vars.SIGNOFF_RUNNER }}           # a repository or organisation variable; unset: ubuntu-latest
```

An empty value is `ubuntu-latest`, so `${{ vars.SIGNOFF_RUNNER }}` lets one variable move all of a
repository's checks (or, as an organisation variable for selected repositories, many repositories') without
touching the workflows. The check names don't change.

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
  for (the organisation's `ORG_VERSION`, or the input `aisignoff-version`), and skips Python and PyPI. On a
  mismatch the job installs its own, which is slower but gives the same result.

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

The PR check reads the gate's rules from the **base branch**, so a pull request can't lower the bar for itself; `lint`
of `main` never applies them to what has landed. See "The gate" in the aisignoff documentation.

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
                                     ▼
                              merge commit ──► "title and description" on main, with the ticks
                                                 │
                                                 ▼
                              "Signoff-Badges" workflow ──► badges branch ──► README badges
```

- The declaration is only enforced for PRs into `main`. Commits on other branches are not checked. Draft PRs are checked too, so problems show up early, but only the state at merge counts.
- PRs opened by dependency update bots (Dependabot, and CompatHelper as `github-actions[bot]` from its branches `compathelper/*`) skip the check. Other bots, AI agents and other PRs of `github-actions[bot]` don't.
- Commits from before the policy have no declaration and are not counted in the badges. Commits declared with the trailer lines of earlier templates still count.

## Forgejo mirrors

The declarations are part of the merge commit messages, so they are mirrored as-is. The checks and badges run on GitHub only.
