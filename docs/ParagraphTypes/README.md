# Paragraph types

Proposed Drupal paragraph types. Each doc describes a paragraph type before it is created in Drupal configuration.

## Structure

One markdown file per paragraph type, named in PascalCase:

```text
ParagraphTypes/
  Accordion.md
  FeaturePanel.md
```

Where a paragraph type is rendered by a theme component, use the same name as the component in [Components/](../Components) so the two are easy to match up.

## What to include

- **Purpose** — what the paragraph is for and where it can be used.
- **Fields** — name, field type, required/optional, cardinality, and notes.
- **Component** — the SDC that renders it, and how fields map to its props and slots.
- **Nesting** — which paragraph types can be placed inside it, and which parents it can be added to.
- **Open questions** — anything still undecided.

## Template

```markdown
# Paragraph Type Name

Short description and purpose.

Component: [ComponentName](../Components/ComponentName/ComponentName.md)

## Fields

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| Heading | Text | Yes | |

## Nesting

- ...
```
