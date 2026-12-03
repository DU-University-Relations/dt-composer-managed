# Block Quote

Responsive image group for the headshot in the [Block Quote](../Components/BlockQuote/BlockQuote.md) component.

Machine name: `block_quote`

- **Status:** Planning. Group name, fixed ratio, and crop type are agreed; slot measurements and Drupal configuration are not yet captured or implemented.
- **Evidence:** Figma [desktop](https://www.figma.com/design/GHDheTfKguMo97zl2ACGJ4/-DEN--INT-Website?node-id=985-3308&m=dev) and [mobile](https://www.figma.com/design/GHDheTfKguMo97zl2ACGJ4/-DEN--INT-Website?node-id=985-3310&m=dev). Slot sizes still need to be measured from these frames.
- **Consumers:** Media `block_quote` view mode ([Media/BlockQuote](../ViewModes/Media/BlockQuote.md)) on the [Image](../MediaTypes/Image.md) bundle, referenced by `field_image` on the [Block Quote paragraph](../ParagraphTypes/BlockQuote.md).

## Required presentation behavior

| Layout/state | Image-slot width | Display ratio | Framing |
| --- | --- | --- | --- |
| Desktop | TBD from Figma | Fixed, ratio TBD from Figma | Cropped to the ratio by the editorial crop |
| Mobile | TBD from Figma (headshot is resized and repositioned) | Same fixed ratio | Same crop |

- **Composition selection:** Resolution switching only, since the headshot is resized (not recomposed) on mobile. Switch to art direction only if the Figma frames show a different crop or ratio on mobile.
- **Loading:** Lazy; the headshot is not expected to be LCP.
- **Layout reservation:** Reserve space with intrinsic dimensions and a CSS ratio to avoid layout shift.
- **Fallback:** Missing headshot renders no media wrapper (see the component's `media` slot).
- **Accessibility:** Alt text comes from the media image field.

## Proposed implementation mapping

| Item | Proposed value | Status |
| --- | --- | --- |
| Responsive image group | Block Quote (`block_quote`) | Agreed |
| Media view mode | Block Quote (`block_quote`) on the Image bundle | Agreed |
| Consuming field | `field_image` on the `block_quote` paragraph | Agreed |
| Formatter | Responsive image formatter using the group | Proposed |
| Breakpoint mapping | Unconditional `responsive_image.viewport_sizing` with width-descriptor `srcset` and `sizes` | Proposed |
| Crop type | Block Quote (`block_quote`) crop type at the fixed ratio, applied before scale-and-crop | Agreed (ratio TBD) |
| Image styles | Fixed-dimension `block_quote_<width>x<height>`; widths cover the slot width at 1x and 2x | Proposed (widths unresolved) |
| Fallback style | Smallest candidate that covers the largest slot | Unresolved |

All styles convert to WebP last (see the [WebP rule](./README.md)).

## Authoring

- Expose the crop type in the Image media edit form and Media Library through Image Widget Crop.
- Define the no-saved-crop behavior as a center crop at the target ratio.
- Saved crops are per file, shared across every use of that media, so a headshot cropped for a Block Quote also applies wherever else the media uses this crop type.

## Open questions

- Headshot ratio, shape (e.g. circle or square), and size at desktop and mobile.
- Whether the crop type is required for new media or optional (no-saved-crop falls back to center crop).
- Browser and density targets (assumed 2x).
