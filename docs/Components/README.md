# Components

Planning for the Single Directory Components (SDC) in the upcoming Drupal theme. Each component documents what the design calls for before it is built.

## Structure

Each component gets its own folder, named in PascalCase, containing a markdown file of the same name:

```text
Components/
  PageHeader/
    PageHeader.md
    images/
      desktop.png
      mobile.png
```

Variants of a component are named with the base component first (e.g. `Accordion`, `AccordionCourse`, `AccordionProgram`) so they sort together.

Put screenshots and other reference images in an `images/` folder inside the component folder.

## What to include

- **Title** — the human-readable component name.
- **Figma link** — a link to the component's frame in Figma. This is the source of truth for design.
- **Description** — a sentence or two on what the component is for and where it's used.
- **Notes** — anything the Figma file doesn't make clear, such as responsive behavior, props vs. slots, variants, and open questions.
- **Images** — screenshots of key states or breakpoints, when helpful.

## Template

```markdown
# Component Name

Short description of what the component is for.

Figma link: <url>

## Notes

- ...
```
