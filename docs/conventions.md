# Conventions

Naming and format rules for branches, commit messages, pull request titles and tests.

## Types

| Type | Use for |
| --- | --- |
| `feat` | A new feature or behavior |
| `fix` | A bug fix |
| `refactor` | Restructuring without changing behavior |
| `test` | Adding or changing tests |
| `docs` | Documentation changes |
| `ci` | CI/CD workflows and pipeline configuration |
| `chore` | Repository setup, configuration and maintenance |

## Branches

Pattern: `<type>/<issue-id>-<short-description>`, in kebab-case.
`<type>` is one of the types listed in Types.

Examples:

- `feat/12-add-search-endpoint`
- `fix/27-handle-empty-response`
- `ci/31-add-build-workflow`

## Commit messages and PR titles

Format: `<type>: <short description>`, where `<type>` is one of the types listed in Types.
Use the imperative mood and no trailing period.
The same format applies to commit messages and to the pull request title.

Examples:

- `feat: add search endpoint`
- `fix: handle empty response`
- `ci: add build workflow`

## Tests

Test classes: one per class under test, named `<ClassName>Tests`.
Test methods: `<Method>_<Scenario>_<ExpectedResult>`, for example `GetById_UnknownId_ReturnsNull`.
Test bodies: structure each test as Arrange, Act, Assert, marking each phase with a `// Arrange`, `// Act` or `// Assert` comment.
