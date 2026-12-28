# Agent Instructions

These instructions apply to all AI agents working in the Folium repository.

## Git Workflow

- Never commit directly to `main`.
- Always create a dedicated branch before making changes.
- Keep each branch focused on one logical task.
- Do not combine unrelated changes into a single commit.
- Each commit must represent one logical unit of work.
- A commit may modify multiple files when they belong to the same logical change.
- Do not create one commit per file as a general rule.
- Never rewrite shared history or force-push without explicit authorization.
- Do not discard existing user changes.

## Branch Naming

Use the following format:

`<type>/<description>`

Types must be lowercase.

Examples:
- `feat/private-vaults`
- `fix/markdown-parser`
- `docs/development-guide`
- `i18n/brazilian-portuguese`
- `chore/contribution-conventions`

Descriptions must use lowercase words separated by hyphens.

## Commit Naming

Use the following format:

`<type>: <description>`

Both type and description must be lowercase.

Allowed types:
- `feat`
- `fix`
- `docs`
- `refactor`
- `test`
- `i18n`
- `build`
- `ci`
- `chore`
- `perf`
- `style`

Examples:
- `feat: add private vault support`
- `fix: resolve markdown parsing issue`
- `docs: document technical architecture`
- `i18n: add brazilian portuguese translation`

Each commit must describe its actual changes.

## Pull Request Naming

Use the following format:

`<TYPE>: <Description>`

The type must be uppercase.
The description must use Title Case.

Examples:
- `FEAT: Add Private Vault Support`
- `FIX: Resolve Markdown Parsing Issue`
- `DOCS: Document Technical Architecture`
- `I18N: Add Brazilian Portuguese Translation`

## Pull Request Description

Every pull request must follow this structure:

## Summary

- Item 1
- Item 2
- Item 3

## Notes

Text

The Summary section must contain at least one bullet point.
The Notes section must contain meaningful text.

## Pull Request Workflow

- Target `main` unless explicitly instructed otherwise.
- Review all changes before opening a pull request.
- Use the repository pull request template.
- Ensure all commits follow the naming convention.
- Ensure GitHub Actions checks pass.
- Prefer Squash and Merge.
- Use the commit naming convention for the final squash commit message.
- Never merge a pull request without authorization.

## Before Finishing a Task

- Inspect `git status`.
- Review the diff.
- Verify commit messages.
- Verify branch naming.
- Report the branch and commits created.
- Do not claim that changes were pushed, reviewed, or merged unless confirmed.
