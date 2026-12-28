# Contributing to Folium

Thank you for contributing to Folium!

To keep the project history consistent and easy to maintain, all contributions must follow the conventions below.

## Branch Naming

Format:

`<type>/<description>`

Use lowercase types and hyphen-separated descriptions.

Examples:
- `feat/private-vaults`
- `fix/markdown-parser`
- `docs/development-guide`
- `i18n/brazilian-portuguese`

## Commit Messages

Format:

`<type>: <description>`

Both the type and description must be lowercase.

Allowed types:

- `feat`: New features.
- `fix`: Bug fixes.
- `docs`: Documentation changes.
- `refactor`: Code restructuring without behavior changes.
- `test`: Test additions or modifications.
- `i18n`: Internationalization and localization.
- `build`: Build system and dependency changes.
- `ci`: Continuous integration changes.
- `chore`: Maintenance tasks.
- `perf`: Performance improvements.
- `style`: Formatting and code style changes.

Examples:

- `feat: add private vault support`
- `fix: resolve markdown parsing issue`
- `docs: document technical architecture`

Each commit should represent one logical unit of work. A commit may include multiple related files.

Avoid combining unrelated changes into a single commit.

## Pull Request Titles

Format:

`<TYPE>: <Description>`

The type must be uppercase and the description must use Title Case.

Examples:

- `FEAT: Add Private Vault Support`
- `FIX: Resolve Markdown Parsing Issue`
- `DOCS: Document Technical Architecture`
- `I18N: Add Brazilian Portuguese Translation`

## Pull Request Description

All pull requests must use the following structure:

## Summary

- Item 1
- Item 2

## Notes

Text

The Summary section must contain at least one bullet point.
The Notes section must contain meaningful text.

## Pull Request Guidelines

- Target the `main` branch.
- Keep each pull request focused on one logical task.
- Review changes before requesting integration.
- Ensure all commits follow the naming convention.
- Ensure all automated checks pass.
- Prefer Squash and Merge.
- Use a correctly formatted commit message when squashing.
- Delete the source branch after merging when appropriate.

## Integration

Pull requests are integrated using Squash and Merge by default.

The final squash commit must follow the commit message convention.

GitHub Actions automatically validates branch names, commit messages, pull request titles, and descriptions.
