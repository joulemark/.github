<!--
Repository CONTRIBUTING.md template.

Rules:
- Same writing rules as the README template: facts only, US English, short sentences, sentence case headings.
- Describe only what exists. Keep the section order. Add no other sections.
- Replace <name>. Keep "Benchmark programs" only in `language-<name>` repositories.
Remove this comment and all others in the repository file.
-->
# Contributing to <name>

<!-- Purpose: one sentence. What kind of contribution this repository takes. -->

## Before you start

- Open or pick an issue, and say that you work on it.
- Contributions are licensed under the license of this repository.

## Set up and check

<!-- Only commands that work today. Language repositories use `just install` in place of `just setup`. -->

| Command | Purpose |
|---|---|
| `just setup` | Install what is needed |
| `just ci` | Run all checks |

## Benchmark programs

- Follow the task definition in [`samples`](https://github.com/joulemark/samples): same algorithm, same output.
- `standard` programs use the usual allocation of the language and only the permitted libraries.
- `just validate <task> <variant>` passes before you open a pull request.

## Pull requests

- Commits and pull request titles follow [Conventional Commits](https://www.conventionalcommits.org/).
- Link the issue in the description.
- Pull requests are squash merged.

## Data and security

- Never commit secrets, personal data, or customer data.
- Code from a pull request does not run on the measurement machine.
