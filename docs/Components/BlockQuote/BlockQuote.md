# Block Quote

A pull quote with an optional attribution (name, title) and headshot, on a selectable tinted or solid background. Rendered from the [Block Quote paragraph type](../../ParagraphTypes/BlockQuote.md).

Machine name: `block-quote`

Figma links:

- Desktop: https://www.figma.com/design/GHDheTfKguMo97zl2ACGJ4/-DEN--INT-Website?node-id=985-3308&m=dev
- Mobile: https://www.figma.com/design/GHDheTfKguMo97zl2ACGJ4/-DEN--INT-Website?node-id=985-3310&m=dev

## API

### Slots

| Slot | Content |
| --- | --- |
| `quote` | The quote markup, restricted by the [Inline HTML](../../TextFilters/InlineHtml.md) text filter (`p` elements plus bold, italic, and links). |
| `media` | The rendered headshot media entity (Block Quote view mode, see [Media/BlockQuote](../../ViewModes/Media/BlockQuote.md)). Optional; when empty, no media wrapper is rendered. |

### Props

| Prop | Type | Default | Notes |
| --- | --- | --- | --- |
| `name` | string | none | Person being quoted. Optional; plain text. |
| `title` | string | none | The person's title or affiliation. Optional; plain text. |
| `background_color` | string enum | `navy-tint` | `navy-tint`, `du-crimson`, `gold-tint`. |

## Notes

- `name` and `title` are string props rather than slots because they are plain text only; the Drupal template passes the field values straight through.
- `background_color` controls the component background and is chosen by authors on the paragraph (see [Block Quote paragraph](../../ParagraphTypes/BlockQuote.md#background-color)). Text and link colors need to be checked for contrast on each option (especially `du-crimson`); record any per-option color decisions here once the design is implemented.
- The component renders the attribution block only when `name` or `title` is set, and the media wrapper only when the `media` slot has content.
- The [responsive image contract](../../ResponsiveImageGroups/BlockQuote.md) describes the planned headshot pipeline.
- On mobile the headshot is repositioned and resized relative to desktop. Capture the exact positions, sizes, spacing, and type sizes from the Figma frames above when the component is built.

## Open questions

- Exact headshot display size and shape at desktop and mobile (needed for the [responsive image group](../../ResponsiveImageGroups/BlockQuote.md)).
