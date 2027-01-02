<!--
Repository CONTRIBUTING.md template.

Rules:
- Same writing rules as the README template: facts only, US English, short sentences, sentence case headings.
- Describe only what exists: remove commands and paths the repository does not have yet.
- Keep the section order. Add no other sections.
- Replace <name> and <team>. Keep "Benchmark programs" only in `language-<name>` repositories.
Remove this comment and all others in the repository file.
-->
# Contributing to <name>

<!-- Purpose: one sentence. What kind of contribution this repository takes. -->

All contributions follow the rules below, so that every Joulemark repository works the same way.

## Expectations

- Write code, comments, documentation, commit messages, issues, and pull requests in US English.
- Open or pick an issue before you start, and say that you work on it.
- Keep pull requests small and about one thing. Do not reformat unrelated code.
- Update the documentation when behavior or a public interface changes.
- Do not change repository settings, workflows, or shared configuration files unless the issue asks for it.
- Contributions are licensed under the license of this repository.

## Repository layout

<!-- At most 6 rows. Only paths that exist. Language repositories: `src/<task>/<variant>/`, `docker/`, `joulemark.yaml`, `justfile`. -->

| Path | Content |
|---|---|
| | |

## Development workflow

1. Fork the repository, or create a branch if you have write access.
2. Branch from `main`. Keep the branch short-lived.
3. Install what is needed, then make your change.
4. Run all checks before you open a pull request.

<!-- Only commands that work today. Language repositories use `just install` and `just uninstall` in place of `just setup`. -->

| Command | Purpose |
|---|---|
| `just setup` | Install what is needed |
| `just lint` | Check formatting and static rules |
| `just test` | Run the tests |
| `just ci` | Run everything CI runs |

<!-- Name the prerequisites with versions, or link the file that pins them. -->

Pin every version you add: toolchains, packages, actions, and container base images (by digest).

## Commit messages

Commit messages and pull request titles follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):

```text
<type>[optional scope]: <description>
```

| Type | Use for |
|---|---|
| `feat` | New behavior |
| `fix` | Bug fix |
| `perf` | Faster or leaner, with measurements |
| `refactor` | Restructuring without a change in behavior |
| `test` | Tests only |
| `docs` | Documentation only |
| `style` | Formatting only |
| `build` | Build system and dependencies |
| `ci` | Workflows and CI configuration |
| `chore` | Maintenance that fits no other type |
| `revert` | Reverts an earlier commit |

Mark a breaking change with `!` after the type or scope, or with a `BREAKING CHANGE:` footer.

## Pull requests

The description contains:

- What changes and why
- The issue: `Closes #<number>`, or `Refs #<number>` if the issue stays open
- The checks you ran and their results
- Tests for new behavior
- For performance changes: runtime and memory before and after, the environment, and the command to reproduce

## Review and merge

- `main` accepts changes through pull requests only.
- A pull request needs 1 approval from the code owners, `<team>`.
- New commits dismiss an earlier approval.
- All review threads are resolved before the merge.
- Pull requests are squash merged. The pull request title becomes the commit title.

## Benchmark programs

- Follow the task definition in [`samples`](https://github.com/joulemark/samples): same algorithm, same output.
- `standard` programs use the usual allocation of the language and only the permitted libraries.
- No own measurement logic. Measurement is the same for every language.
- `just validate <task> <variant>` passes before you open a pull request.

## Data and security

- Never commit secrets, personal data, or customer data. Test data is synthetic.
- Code from a pull request does not run on the measurement machine.
- Do not report vulnerabilities in a public issue. Use "Report a vulnerability" under the "Security" tab of the repository.
