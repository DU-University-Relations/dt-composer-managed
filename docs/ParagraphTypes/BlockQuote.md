# Block Quote

Lets authors add a pull quote with an optional attribution and headshot.

Component: [BlockQuote](../Components/BlockQuote/BlockQuote.md)

Machine name: `block_quote`

## Fields

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| Quote (`field_quote`) | Text (formatted, long) | Yes | [Inline HTML](../TextFilters/InlineHtml.md) only, so authors can't switch formats. Maps to the `quote` slot. |
| Name (`field_credit`) | Text (plain) | No | Maps to the `name` prop. |
| Title (`field_title`) | Text (plain) | No | Maps to the `title` prop. |
| Headshot (`field_image`) | Entity reference (Media) | No | Single value. Target bundle: [Image](../MediaTypes/Image.md) only. Renders with the [Block Quote view mode](../ViewModes/Media/BlockQuote.md) into the `media` slot. |

## Component mapping

| Source | Component |
| --- | --- |
| `field_quote` | `quote` slot |
| `field_image` | `media` slot |
| `field_credit` | `name` prop |
| `field_title` | `title` prop |
| Style Options (Background Color) | `background_color` prop; see [Background color](#background-color) |

## Background color

Authors choose the background color with the [Style Options](https://www.drupal.org/project/style_options) module rather than a paragraph field.

- Enable the "Style Options" paragraph behavior on the `block_quote` paragraph type.
- Define the options in the theme's `style_options.yml` with the three values the component accepts: `navy-tint`, `du-crimson`, and `gold-tint`. `navy-tint` is the default.
- The paragraph template passes the selected value into the component's `background_color` prop; it must not also be applied as a wrapper class.

## Nesting

- Not yet decided which parent paragraph types or content types can contain Block Quote.

## Open questions

- Style Options plugin and config: which plugin type (e.g. CSS Class) to use, and how the selected value is read in the paragraph template so it can be mapped to the prop.
- Install plan for `style_options` via Composer.
