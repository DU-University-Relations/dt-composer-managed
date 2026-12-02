# Remote Video

Videos hosted on an external provider, used in [Media Embed](../Components/MediaEmbed/MediaEmbed.md).

## Source

- Media source: Remote video (oEmbed).
- Machine name: `remote_video`.
- Allowed providers: YouTube and Vimeo.

## Fields

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| Video URL | Link/text | Yes | Source field. Machine name is created by Drupal with the media type (usually `field_media_oembed_video`); record the actual name here once created. |
| Caption (`field_caption`) | Text (formatted, long) | No | Uses the [Inline HTML](../TextFilters/InlineHtml.md) text format only. Acts as the default caption for every embed of this media. |

## Display

- `Embed` view mode, consumed by Media Embed. See [Media/Embed](../ViewModes/Media/Embed.md).
- Render the provider iframe at a 16:9 aspect ratio. Show the iframe directly, with no thumbnail or click-to-load placeholder.
- No transcript field is currently needed.
