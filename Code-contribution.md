## Commit messsage format

The format of the commit message consists of three main parts: the type, the scope (optional), and the description. Here is an example of a commit message following the format:

type(scope): description
<br>

Here's the explanation of each part of the format:

- **Type**: Represents the purpose of the change made in the commit. The most commonly used types are:
  - feat: New feature added.
  - fix: Bug fix.
  - docs: Documentation changes.
  - style: Code style changes (no changes in logic).
  - refactor: Code changes that do not add new features or fix bugs.
  - perf: Performance improvements.
  - test: Adding or modifying tests.
  - chore: Maintenance tasks, configuration tweaks, etc.
  - revert: Reverting a previous commit.
  - Scope (optional): Specifies the part or component of the project affected by the commit. It is not mandatory but can provide more context about the changes made.
  - Description: Provides a brief description of the change made in the commit. It should start with an uppercase letter and should not exceed 72 columns in width.

Here are some examples of commit messages following the Angular format:

- feat(auth): Add user authentication
- fix(api): Fix null pointer exception
- docs(readme): Update installation instructions

## Javascript

## Python

**Code style** <br>
We follow the [Google's Python style](https://google.github.io/styleguide/pyguide.html)

## Code and architecture diagrams

The tool to create diagrams is [Mermaid](https://mermaid.js.org)

