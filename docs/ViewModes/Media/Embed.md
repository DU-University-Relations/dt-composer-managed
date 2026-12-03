# Media: Embed

Display of a media entity inside the [Media Embed](../../Components/MediaEmbed/MediaEmbed.md) component's `media` slot.

Machine name: `embed` (entity type: Media)

## Bundles

- [Image](../../MediaTypes/Image.md)
- [Remote Video](../../MediaTypes/RemoteVideo.md)

## Display

| Bundle | Fields shown | Notes |
| --- | --- | --- |
| Image | Source image field | Responsive image formatter using a group that scales down to fit available width, preserves the original composition and aspect ratio, and does not crop. Uses the [Image Embed](../../ResponsiveImageGroups/ImageEmbed.md) responsive image group (`image_embed`). See also the [responsive image contract](../../Components/MediaEmbed/MediaEmbed.md#responsive-image-contract). |
| Remote Video | Source video field | oEmbed formatter rendering a 16:9 provider iframe directly, without a thumbnail or click-to-load placeholder. |

- The caption is **not** displayed in this view mode. Caption output is controlled by the paragraph (see [Caption logic](../../ParagraphTypes/MediaEmbed.md#caption-logic)), so `field_caption` stays hidden here.
- Hide the media name and any other fields.

## Open questions

- Responsive image candidate widths, `sizes`, and breakpoint mapping based on the implemented layout and supported browser requirements.
