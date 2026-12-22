# Intelligence

The [table of contents](navigation.md) lists the pages in reading order.
Each page in [content](content/) has a single H1 title and, where useful,
a short YAML description. [Topic metadata](topic.yaml) identifies Intelligence
within Economy2.

## Editing

- Edit Markdown on a branch from `main`. Link to neighbouring pages by
  relative path including the `.md` extension.
- List each page once in `navigation.md` with its H1 as the label.
- Put images in `assets/images/` and reference them using relative Markdown
  image links. Include alternative text for informative images.
- Separate paragraphs and headings with an empty line. The exporter adds
  GitBook spacers and maps `overview.md` to the GitBook `README.md`.
- Keep redirects, branding and site settings in `publishing/`. Mintlify
  navigation is generated from the table of contents.

## Checking both sites

This draft stays local. From this directory, run the shared exporter with Python 3.11 and a fresh output directory.

```sh
python3.11 ../../docs-tooling/build_sites.py build
```
