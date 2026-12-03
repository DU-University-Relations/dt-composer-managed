# Inline HTML

A restricted text format for short text such as captions and quotes: one paragraph with basic inline formatting.

Machine name: `inline_html`

## Allowed HTML

- Block level: `<p>` only. Multiple paragraphs are permitted as a tradeoff for inline formatting; no headings, lists, blockquotes, tables, or `<br>`.
- Inline: bold (`<strong>`), italic (`<em>`), and links (`<a href>`). External links may use `target` and `rel` attributes.

## Filters

- Limit allowed HTML tags to the list above (managed through the CKEditor 5 configuration).
- Correct faulty and chopped off HTML.

## Editor

CKEditor 5 toolbar: Bold, Italic, Link. Nothing else.

## Used by

- `field_caption` on the [Image](../MediaTypes/Image.md) and [Remote Video](../MediaTypes/RemoteVideo.md) media types.
- `field_caption` on the [Media Embed](../ParagraphTypes/MediaEmbed.md) paragraph type.
- `field_quote` on the [Block Quote](../ParagraphTypes/BlockQuote.md) paragraph type.

Each field should allow only this format so authors can't switch formats.

## Open questions

- Confirm whether links to internal entities are needed.
