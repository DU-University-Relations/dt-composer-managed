# Text filters

Proposed Drupal text formats and their filters. Each doc describes a text format before it is created in Drupal configuration.

## Structure

One markdown file per text format, named in PascalCase:

```text
TextFilters/
  InlineHtml.md
```

## What to include

- **Purpose** — what the format is for and which fields use it.
- **Machine name** — the text format ID.
- **Allowed HTML** — tags and attributes permitted.
- **Filters** — enabled filters and notable settings.
- **Editor** — editor toolbar buttons, if CKEditor 5 is used.
- **Used by** — fields that use the format.
- **Open questions** — anything still undecided.

## Template

```markdown
# Format Name

Short description and purpose.

Machine name: `format_name`

## Allowed HTML

- ...

## Used by

- ...
```
