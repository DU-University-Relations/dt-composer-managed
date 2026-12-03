# Responsive image groups

Proposed Drupal responsive image groups. Each doc describes the image contract for a group (required presentation behavior, proposed Drupal mapping, and open questions) before it is created in Drupal configuration.

## Structure

One markdown file per group, named in PascalCase after the group label:

```text
ResponsiveImageGroups/
  BlockQuote.md
  ImageEmbed.md
```

Per-component details (layout, Figma, CSS) stay in [Components/](../Components); the group doc records the image contract and links back.

## What to include

- **Identity** — label, machine name, status, and evidence (Figma or CSS).
- **Consumers** — the media view mode(s), bundles, and components that use the group.
- **Required presentation behavior** — image-slot widths, display ratio, framing, loading, and layout reservation.
- **Proposed implementation mapping** — view mode, formatter, breakpoint mapping, crop types, and image styles. Mark as proposed until agreed.
- **Authoring** — crop widgets and behavior for images without a saved crop.
- **Open questions** — anything still undecided.

Group, media view mode, and image style names are derived from the group's base name (e.g. `block_quote`, `block_quote_600w`, `block_quote_600x600`).

**WebP rule:** every image style in every group converts to WebP as its final effect, after any crop, scale, or scale-and-crop effect.

## Template

```markdown
# Group Name

Short description of the image and where it is used.

Machine name: `group_name`

- **Status:** Planning
- **Evidence:** ...
- **Consumers:** ...

## Required presentation behavior

| Layout/state | Image-slot width | Display ratio | Framing |
| --- | --- | --- | --- |
| ... | ... | ... | ... |

## Proposed implementation mapping

| Item | Proposed value |
| --- | --- |
| ... | ... |

## Open questions

- ...
```
