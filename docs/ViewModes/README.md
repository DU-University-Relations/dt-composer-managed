# View modes

Proposed Drupal view modes and how each entity bundle displays in them. Each doc describes a view mode before it is created in Drupal configuration.

## Structure

Folders are named after the entity type (PascalCase), with one markdown file per view mode:

```text
ViewModes/
  Media/
    Embed.md
```

## What to include

- **Purpose** — where the view mode is used and which component consumes it.
- **Machine name** — the view mode ID.
- **Bundles** — which bundles enable it.
- **Display** — fields shown, formatters, and image styles per bundle.
- **Open questions** — anything still undecided.
