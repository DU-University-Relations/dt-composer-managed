# Media Embed

Places a single piece of media (image or remote video) with an optional caption. Rendered from the [Media Embed paragraph type](../../ParagraphTypes/MediaEmbed.md).

Figma links:

- Image: https://www.figma.com/design/GHDheTfKguMo97zl2ACGJ4/-DEN--INT-Website?node-id=1928-69927&m=dev
- Video: https://www.figma.com/design/GHDheTfKguMo97zl2ACGJ4/-DEN--INT-Website?node-id=1010-9988&m=dev

## Notes

- The component has two slots and no caption logic:
  - `media` — the rendered media entity (Embed view mode, see [Media/Embed](../../ViewModes/Media/Embed.md)).
  - `caption` — the caption markup. If the slot is empty, no caption (or caption wrapper) is rendered.
- The component only cares whether a caption exists. Choosing between the media's default caption, the paragraph's override, or no caption is handled in the Drupal template layer; see [Caption logic](../../ParagraphTypes/MediaEmbed.md#caption-logic).
- Caption content is restricted by the [Inline HTML](../../TextFilters/InlineHtml.md) text filter (`p` elements plus bold, italic, and links), so the component styling only needs to handle that markup.
- The same optional caption is used with either image or video.
- Images preserve their original composition and aspect ratio while scaling down to fit the available screen width; they are not cropped. The [responsive image contract](#responsive-image-contract) describes the planned image pipeline.
- Remote video uses a 16:9 iframe. Show the provider iframe directly, without a thumbnail or click-to-load placeholder.
- There are no alignment options currently.

## Responsive image contract

The full contract lives in [Image Embed](../../ResponsiveImageGroups/ImageEmbed.md); the summary below is kept for context.

- **Status:** Planning; presentation behavior is agreed, Drupal configuration is not implemented.
- **Scope:** Image media in the Embed view mode, consumed by the Media Embed component.
- **Required presentation behavior:** Preserve the full image and its native ratio. Scale the rendered image down to fit its available width; do not crop or upscale.
- **Composition selection:** Resolution switching only; no art direction or editorial crops.
- **Proposed mapping:** An `Image Embed` responsive image group (`image_embed`) associated with the Media `embed` view mode. Use width-descriptor `srcset` candidates with appropriate `sizes`; derivative IDs, widths, and breakpoints remain to be determined from the implemented layout and supported browser requirements.
- **Layout reservation:** Preserve the source image's intrinsic dimensions/aspect ratio to avoid layout shift.
- **Open implementation details:** Exact candidate widths and `sizes`, breakpoint mapping, loading priority, browser/density targets, and fallback derivative. All derivatives convert to WebP (see the [WebP rule](../../ResponsiveImageGroups/README.md)).

## Open questions

- What is the actual available image-slot width at each layout size, and what browser/density targets should the responsive image mapping support?
