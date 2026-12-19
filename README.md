# Organisation templates

The contents of an organisation's `.github` repository: the default issue templates and pull
request template for every repo in the organisation that has none of its own. They are also what
the harness falls back on.

GitHub's rules, which the harness follows:

- The `.github` repository must be public, so these files are public too.
- A repo with anything in its own `.github/ISSUE_TEMPLATE` gets none of these. It is the whole
  folder or nothing, never template by template.
- A repo's own `.github/pull_request_template.md` replaces the one here.

## Sections

A template is markdown, so it offers its sections and enforces nothing. An issue can start as one
line.

- A `##` heading is a section. The harness finds a section by its heading: do not rename one
  without checking what reads it.
- `<!-- ready -->` under a heading means the section must be filled in before the issue is Ready.
  Every other section is optional.
- Put guidance in comments, never as visible text: an untouched template must read as empty.
- The `type` in the front matter is the issue type the template is for.

In `pull_request_template.md`, `<!-- ready: implementation -->` marks a section needed for that
kind of PR only. The harness gives the template to its workers and refuses a finished piece of
work whose PR description leaves a needed section empty.
