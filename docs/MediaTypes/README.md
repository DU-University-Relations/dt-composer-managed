# Media types

Proposed Drupal media types. Each doc describes a media type before it is created in Drupal configuration.

## Structure

One markdown file per media type, named in PascalCase:

```text
MediaTypes/
  Image.md
  RemoteVideo.md
```

## What to include

- **Purpose** — what kind of media this is and where it is used.
- **Source** — the media source (e.g. image, file, remote video) and allowed file types or providers.
- **Fields** — name, field type, required/optional, and notes (alt text, caption, credit, etc.).
- **Display** — view modes and image styles needed, and which components consume them.
- **Open questions** — anything still undecided.

## Template

```markdown
# Media Type Name

Short description and purpose.

## Source

- ...

## Fields

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| Name | Text | Yes | |

## Display

- ...
```
