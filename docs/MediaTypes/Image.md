# Image

Still images used across the site, including in [Media Embed](../Components/MediaEmbed/MediaEmbed.md) and as the headshot in [Block Quote](../Components/BlockQuote/BlockQuote.md).

## Source

- Media source: Image.
- Machine name: `image`.
- Allowed file types: `png`, `jpg`, `jpeg`, `webp`.

## Fields

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| Image | Image | Yes | Source field. Machine name is created by Drupal with the media type (usually `field_media_image`); record the actual name here once created. Alt text required. |
| Caption (`field_caption`) | Text (formatted, long) | No | Uses the [Inline HTML](../TextFilters/InlineHtml.md) text format only. Acts as the default caption for every embed of this media. |

## Display

- `Embed` view mode, consumed by Media Embed. See [Media/Embed](../ViewModes/Media/Embed.md).
- The Embed view mode uses a responsive image group that scales images down without cropping or changing their original composition or aspect ratio. See the [responsive image contract](../Components/MediaEmbed/MediaEmbed.md#responsive-image-contract).
- `Block Quote` view mode, consumed by Block Quote. See [Media/BlockQuote](../ViewModes/Media/BlockQuote.md) and the [Block Quote responsive image group](../ResponsiveImageGroups/BlockQuote.md).
- No credit or copyright field is currently needed.
