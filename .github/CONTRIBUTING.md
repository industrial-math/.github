# Contributing

Thank you for contributing to a project of the **Industrial Mathematics Group**! These guidelines apply to every repository in the organisation unless a repository has its own `CONTRIBUTING.md`.

## Quick start

1. **Open an issue first** for anything larger than a small fix, so we can agree on the approach before you invest time.
2. **Fork and branch.** Work on a feature branch in your fork; never push to `main` directly.
3. **Make your change** with tests and, where it applies, documentation.
4. **Run the checks locally** (see below).
5. **Open a pull request into `main`** and fill in the template, including the [AI declaration](#ai-assisted-contributions).

## Development workflow (Julia packages)

```bash
git clone https://github.com/<your-user>/<Package>.jl.git
cd <Package>.jl
julia --project -e 'using Pkg; Pkg.instantiate()'
julia --project -e 'using Pkg; Pkg.test()'
```

- **Tests:** new functionality needs tests; bug fixes need a test that fails without the fix. For numerical methods, prefer convergence or exact-solution tests over golden numbers.
- **Documentation:** public functions need docstrings. If you change behaviour, update the docs in `docs/src`. Build them with
  `julia --project=docs -e 'using Pkg; Pkg.develop(path="."); Pkg.instantiate(); include("docs/make.jl")'`.
- **Formatting:** if the repository contains a `.JuliaFormatter.toml`, run JuliaFormatter before committing.
- **Compatibility:** don't raise minimum Julia or dependency versions without saying so in the PR.

## Pull requests

- Keep each pull request focused on one change. Large or unfocused PRs may be asked to be split.
- Describe *what* changes and *why*, and link the related issue.
- You must be able to explain your change and answer review questions in your own words.
- PRs are merged with a **merge commit**, so the full history of the branch is kept. The PR title and description become the merge commit's message on `main`, including the ticked AI declaration.

## AI-assisted contributions

We **welcome AI tools**: assistants, code generation and autonomous agents. What we ask is that every contribution to `main` **declares honestly how it was made and checked**, on three axes, and that a human takes responsibility for it:

| | Generation (G) | Human review (H) | AI review (A) |
|---|---|---|---|
| **0** | Human | Plausibility check | No independent AI review |
| **1** | AI-assisted | Tested | Context-free check: a new session |
| **2** | AI-generated | Reviewed line by line | Check by a different, capable model, with a report |
| **3** | AI-autonomous | Independently validated | Validated by a different model, with new evidence |

A declaration reads like **G2 · H2 · A1**. The levels, what each requires, and the findings a review records (F0–F3) are defined by [aisignoff](https://www.industrial-mathematics.org/aisignoff/levels/), which checks them on every pull request. This section only adds what is particular to this organisation. The declaration is required for pull requests into `main`; work on your own branches as you like.

### How to declare

Fill in the **AI declaration** of the pull request template for generation, the models that wrote parts of it and their effort, and human review. Keep the questions as they are: the check reads the ticks. The description declares generation and human review only; an independent AI review and its findings belong in a record file in the review folder. `aisignoff pr-body` prints the template, and `aisignoff guide --role dev` is the brief for an AI agent.

- **The responsible human** is the person who opens the pull request: by ticking a human review level they take responsibility for the change, however it was made. A pull request opened by a bot or app account names a human on a line `Responsible person: @login`. Dependency update bots (Dependabot, CompatHelper) skip the check.

### Reviews

- **The gate.** Which models may write a path and which reviews it needs are the organisation's rules (`aisignoff/gate.toml` in this repository: the ranking of models by tier and effort), plus a repository's own `.github/aisignoff-gate.toml` on top (minimum levels by path). The pull request check applies the rules as the pull request proposes them, and reports a change of the rules separately (`pr-signoff / protection`). Without a rule, the minimum is H0, and no AI review is required. See [the gate](https://www.industrial-mathematics.org/aisignoff/gate/).
- **Reports** of A2 and A3 follow the [report template](https://github.com/industrial-math/aisignoff/blob/main/examples/review-report.md) and go into the review folder (`reviews/`), named after the pull request (`pull12.md`) or commit; A3's evidence goes into a folder of the same name. A reviewer only reviews and changes nothing; the fixes are the author's. A **major or critical finding** in the change should be fixed and reviewed again in a new session before the merge (the check records findings, it doesn't block on them).
- **Recording a review.** Before the merge, an independent reviewer uses `aisignoff attest --self` to record the review on the pull request branch. After the merge, the reviewer uses `aisignoff attest` and opens a separate pull request containing only review-folder additions. See `aisignoff guide --role review` for the reviewer’s instructions.

See [Reviews](https://www.industrial-mathematics.org/aisignoff/reviews/) for how reviews count and how findings are cleared.

### The checks

**PR-signoff** runs [aisignoff](https://github.com/industrial-math/aisignoff) on every pull request into `main` (`aisignoff check-pr`) and reports two checks. **`pr-signoff / check`** says whether the pull request is valid: it reads the description exactly as the merge commit will carry it, checks it against the levels' rules and the gate, adds the labels `ai:G*`, `human:H*` and `ai-review:A*`, and shows the result in the run's summary. The branch has to contain the current `main`: merge or rebase it in when the check asks for it. **`pr-signoff / protection`** is red when the pull request changes protected files (`SIGNOFF.toml`, the gate, the workflows): that is not an error in your pull request, a maintainer decides about it. See [the check before the merge](https://www.industrial-mathematics.org/aisignoff/pull-requests/).

Repositories with a `SIGNOFF.toml` also check every line of `main` (**File-signoff**), and may publish badges. With `[history]`, each line takes the declaration of the pull request that last changed it; `SIGNOFF.toml` holds the settings, the declaration of older lines, and a person's corrections and reviews, so **update it in the same pull request** when your change needs that (a correction is a person's word, never an agent's). With `[history]`, any change to it turns `pr-signoff / protection` red, so a maintainer looks at it. See [the quick start](https://www.industrial-mathematics.org/aisignoff/getting-started/). Prefer not to use the command line? The issue form **Signoff: declare or attest files** opens the pull request for you.

### Responsibility

- **You are responsible for what you submit**, whoever or whatever wrote it. AI cannot take responsibility for a contribution; the human who opens the PR (or is named as the responsible person) does.
- Make sure AI output doesn't reproduce code under an incompatible licence. Enable licence or duplication filters where your tool offers them.
- Answer review questions yourself; don't paste AI-generated replies without reading them.
- Never put secrets, unpublished data or personal data into third-party AI tools.

## Reporting bugs and security issues

- **Bugs and feature requests:** open an issue using the templates.
- **Security issues:** please don't open a public issue; see [SECURITY.md](SECURITY.md).

## Code of conduct

Everyone taking part in our projects is expected to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Licence

By contributing, you agree that your contribution is licensed under the licence of the repository you contribute to (see its `LICENSE` file).
