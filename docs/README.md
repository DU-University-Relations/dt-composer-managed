# Project docs

Technical planning and backlog building for the University of Denver Drupal theme and site builds. Nothing here is deployed; these docs describe what we intend to build.

| Folder | Contents |
| --- | --- |
| [Backlog/](./Backlog) | Work items and backlog planning. |
| [Components/](./Components) | Planned theme Single Directory Components (SDC). |
| [ContentTypes/](./ContentTypes) | Proposed Drupal node types. |
| [MediaTypes/](./MediaTypes) | Proposed Drupal media types. |
| [ParagraphTypes/](./ParagraphTypes) | Proposed Drupal paragraph types. |
| [ResponsiveImageGroups/](./ResponsiveImageGroups) | Proposed Drupal responsive image groups and their image contracts. |
| [TextFilters/](./TextFilters) | Proposed Drupal text formats and filters. |
| [ViewModes/](./ViewModes) | Proposed Drupal view modes, grouped by entity type. |

Each folder has its own README with details on how to document things there.

## General guidance

- Use PascalCase names for files and folders (e.g. `PageHeader`) so a planned item can be matched to its eventual SDC, entity type, or bundle.
- Keep docs focused on decisions and requirements. Conventions are still evolving, so adjust them when something isn't working.
- Store images next to the doc that uses them, in an `images/` folder.
