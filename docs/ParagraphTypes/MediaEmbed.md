# Media Embed

Lets authors place an Image or Remote Video with an optional caption.

Component: [MediaEmbed](../Components/MediaEmbed/MediaEmbed.md)

Machine name: `media_embed`.

## Fields

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| Media (`field_primary_media`) | Entity reference (Media) | Yes | Single value. Target bundles: [Image](../MediaTypes/Image.md) and [Remote Video](../MediaTypes/RemoteVideo.md). |
| Caption (`field_caption`) | Text (formatted, long) | Conditionally | Same settings as `field_caption` on the media types: [Inline HTML](../TextFilters/InlineHtml.md) only. Hidden unless Caption Override is `override`; then shown and required. |
| Caption Override (`field_caption_override`) | List (text) | Yes | Default value `default`. Options: `default` (Default), `override` (Override), `hidden` (Hidden). Should be a select or radios widget. |

Use Drupal's Conditional Fields module to show and require `field_caption` only when `field_caption_override` is `override`.

## Caption logic

Caption Override only controls what is passed into the component's `caption` slot:

| Caption Override | Caption passed to component |
| --- | --- |
| `default` | The caption on the referenced media (`field_caption`), if filled in. Otherwise none. |
| `override` | The required paragraph `field_caption`. |
| `hidden` | None. |

The component renders a caption only when the slot has content.

### Getting the media caption into the paragraph template

Use [EEF — Duplicate Fields](https://www.drupal.org/project/eef_duplicate_fields) (built on Entity Extra Field). Its Referenced Entity Field plugin adds an extra field on the paragraph's display that renders a chosen field from the referenced media. Configure it on the paragraph's view display as the media caption (e.g. "Media caption") so the template can place it like any other paragraph-level field.

- The paragraph template then picks between the media caption extra field, the paragraph's `field_caption`, or nothing, based on `field_caption_override`.
- The media itself renders with the [Embed view mode](../ViewModes/Media/Embed.md).

## Nesting

- Not yet decided which parent paragraph types or content types can contain Media Embed.

## Open questions

- Actual source field machine names on the Image and Remote Video media types (Drupal generates them on creation).
- Install and config plan for `entity_extra_field`, `eef_duplicate_fields`, and Conditional Fields via Composer.
