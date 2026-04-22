# CHANGELOG.md Instructions
This file contains instructions for maintaining the `CHANGELOG.md` file in this repository. Please follow these guidelines when updating the changelog.

## Purpose of CHANGELOG.md
The `CHANGELOG.md` file serves as a record of all notable changes made to the project. It helps keep contributors and users informed about the evolution of the project, including new features, bug fixes, and other improvements.
## Format
The changelog should be formatted in Markdown and follow the [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) conventions. Each entry should include the version number, release date, and a categorized list of changes.

Always try to include git hash for identification when possible.

### Version Header
Each version entry should start with a header in the following format:
```markdown
## [1.0.0] - 2024-01-01 12:08 UTC
```
If the release date is not known at the time of writing, use `UNRELEASED` instead:
```markdown
## [Unreleased]
```
if the version is a pre-release, append the pre-release identifier:
```markdown
## [1.0.0-alpha] - 2024-01-01 12:08 UTC
```
if git tags are used for versioning, link the version header to the corresponding tag:
```markdown
## [1.0.0](https://github.com/your/repo/tags/1.0.0) - 2024-01-01 12:08 UTC
```
Include git hash for identification when available:
```markdown
## [1.0.0](https://github.com/your/repo/tags/1.0.0) - 2024-01-01 12:08 UTC
- Commit: abcdef1234567890  
```

NEVER INCREASE THE VERSION NUMBER WITH NO EXPLICIT COMMAND TO DO SO.

Try to keep the versions in descending order (newest at the top).
Try to keep the dates in descending order as well.
If CHANGELOG.md is not found, create it with an analysis of git history named "Initial changelog from git history" (always include a current-repo analysis matching the git history).
ALWAYS include the git branch for each paragraph when possible.
NEVER INCREASE THE VERSION NUMBER UNLESS EXPLICITLY INSTRUCTED TO DO SO: use "Unreleased" for ongoing changes (include always the git branch and commit hash).
ALWAYS follow best practices for markdown formatting, including using bullet points for lists and ensuring proper spacing between sections.