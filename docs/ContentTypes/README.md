# Content types

Proposed Drupal content types (node bundles). Each doc describes a content type before it is created in Drupal configuration.

## Structure

One markdown file per content type, named in PascalCase:

```text
ContentTypes/
  Event.md
  Person.md
```

If a content type needs supporting images or diagrams, use a folder of the same name with the doc and an `images/` folder inside it.

## What to include

- **Purpose** — what the content is and who manages it.
- **Fields** — name, field type, required/optional, cardinality, and notes.
- **Display** — view modes needed and which components render them.
- **Related types** — media types, paragraph types, or taxonomies it uses.
- **Open questions** — anything still undecided.

## Template

```markdown
# Content Type Name

Short description and purpose.

## Fields

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| Title | Text | Yes | |

## Display

- ...

## Related

- ...
```
