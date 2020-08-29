# SJSU-TT-v3 Git Development Standards
This page defines the git standards that must be followed when developing in this repository.

## Table of Contents
- [Commit Messages](#commit-messages)
  - [Length](#length)
  - [Grammar](#grammar)
  - [Format](#format)
    - [`<type>`](#type)
    - [`<scope>`](#scope)
    - [`<description>`](#description)
    - [`<body>`](#body)
    - [`<footer>`](#footer)

## Commit Messages
These commit message standards are inspired but adapted from the following sources:
- [https://www.conventionalcommits.org/](https://www.conventionalcommits.org/)
- [https://github.com/bluejava/git-commit-guide](https://github.com/bluejava/git-commit-guide)
- [http://karma-runner.github.io/3.0/dev/git-commit-msg.html](http://karma-runner.github.io/3.0/dev/git-commit-msg.html)
### Length
Lines in the commit message must not exceed 72 characters. More specifically, that means:
- commit title (type + scope + description) must be 72 character or less
- commit body + footer must be wrapped at 72 characters
### Grammar
The imperative mood must be used throughout the commit description, e.g. "Add README" instead of "Adds README". A good test for this is to complete the sentence: "Applying this commit will..."
### Format
All commit messages must be structured as follows:
```
<type>(<scope>): <description>

<body>

<footer>
```
- [`<type>`](#type) is required
- [`<scope>`](#scope) is optional, but recommended as a project grows larger
- [`<description>`](#description) is required
- [`<body>`](#body) is optional, but recommended
- [`<footer>`](#footer) is optional

For example:
```
feat(ui): Add dynamic family tree component

Before this change, the family tree was hard coded and had to be manually updated every pledge season

After this change, the family tree is now dynamic and will update according to database relations

Closes #11
```
#### `<type>`
The commit title `<type>` is required. For full-stack projects like this, `<type>` must be one of the options in this list:
<table>
  <tbody>
    <tr>
      <th>Type</th>
      <th>Description</th>
    </tr>
    <tr>
      <td>feat</td>
      <td>
        <ul>
          <li>new feature/functionality</li>
          <li>major restyling</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>fix</td>
      <td>
        <ul>
          <li>bug fix</li>
          <li>visual fix that affects usability of functionality</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>tweak</td>
      <td>small change (usually visual) that doesn't affect usability of functionality, e.g., label change</td>
    </tr>
    <tr>
      <td>refactor</td>
      <td>code refactor</td>
    </tr>
    <tr>
      <td>docs</td>
      <td>documentation changes</td>
    </tr>
    <tr>
      <td>misc</td>
      <td>anything that doesn't fall easily into the above types</td>
    </tr>
  </tbody>
</table>

If a lot of `misc` types beging showing up in a project, it's a sign that a new `<type>` should be added to this list.
#### `<scope>`
The commit title `<scope>` is optional, but recommended as a project grows larger. Scopes are determined per project. Before being included in a commit, a scope _must_ be defined in the list of project scopes. This list should live in the project's _README.md_.
For full-stack projects like this one, this is a good starting point:
- ui
- server
- db

This list is subject to change over time as a project grows. For example, at some point in a project it might be worth splitting `ui` into sub-scopes like `login`, `homepage`, and `settings`.

#### `<description>`
The commit `<description>` is required, and must summarize what the commit does without the word "and". Needing to use "and" indicates that the commit should be two separate commits. Keep it short and sweet (remember the line limit of 72 characters). The first character of the description should be capitalized as if it were the beginning of a sentence.
#### `<body>`
The commit `<body>` is optional but recommended, and must be preceded by a blank line. Multiple paragraphs can be used (separated by blank lines).
#### `<footer>`
The commit footer is optional. It should be used in correspondence to assigned issue numbers. The footer section must be preceded by a blank line. Often times the `<body>` of the commit is not needed because the issue should clearly explain the task at hand, but using the footer to map the commit to the associated issue would be extremely helpful.

E.g., you were assigned Issue #30:
```
Closes #30
```
or
```
Addresses #30
```