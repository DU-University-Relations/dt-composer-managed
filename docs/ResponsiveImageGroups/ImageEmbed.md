# Image Embed

Responsive image group for images in the [Media Embed](../Components/MediaEmbed/MediaEmbed.md) component.

Machine name: `image_embed`

- **Status:** Planning. Presentation behavior is agreed; Drupal configuration is not implemented.
- **Evidence:** Figma [image frame](https://www.figma.com/design/GHDheTfKguMo97zl2ACGJ4/-DEN--INT-Website?node-id=1928-69927&m=dev) and the [Media Embed component notes](../Components/MediaEmbed/MediaEmbed.md).
- **Consumers:** Media `embed` view mode ([Media/Embed](../ViewModes/Media/Embed.md)) on the [Image](../MediaTypes/Image.md) bundle, rendered into the Media Embed `media` slot.

## Required presentation behavior

- Preserve the full image and its native ratio. Scale the rendered image down to fit its available width; do not crop or upscale.
- **Composition selection:** Resolution switching only; no art direction or editorial crops.
- **Crop type:** None; preserve the original composition.
- **Layout reservation:** Preserve the source image's intrinsic dimensions and aspect ratio to avoid layout shift.
- **Loading:** Lazy by default.
- **Accessibility:** Alt text comes from the media image field.

## Proposed implementation mapping

| Item | Proposed value | Status |
| --- | --- | --- |
| Responsive image group | Image Embed (`image_embed`) | Proposed |
| Media view mode | Embed (`embed`) on the Image bundle | Agreed |
| Formatter | Responsive image formatter using the group | Proposed |
| Breakpoint mapping | Unconditional `responsive_image.viewport_sizing` with width-descriptor `srcset` and `sizes` | Proposed |
| Image styles | Proportional `image_embed_<width>w`: constrain width, leave height unset, no upscaling, then convert to WebP (see the [WebP rule](./README.md)) | Proposed |
| Candidate widths and `sizes` | Derived from the image-slot width at each layout size | Unresolved |
| Fallback style | Unresolved | Unresolved |

## Open questions

- Actual available image-slot width at each layout size, and the browser and density targets.
- Candidate widths and `sizes`, fallback derivative, and loading priority.
