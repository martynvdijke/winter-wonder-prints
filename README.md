# Winter Wonder Prints

A print portfolio: a place to show and document winter-themed prints, the
images behind them, and notes on how they were made.

## Status

Scaffolding only. No prints or images have been added yet; this README and the
docs site describe the intended structure.

## Structure

| Path | Purpose |
| --- | --- |
| `docs/` | Portfolio site content, rendered with Zensical and deployed to GitHub Pages |
| `docs/index.md` | Landing page |
| `docs/prints/` | One page per print or series (placeholder until prints are added) |
| `zensical.toml` | Site configuration and navigation |
| `.github/workflows/docs.yml` | Builds and deploys the site |

Images are expected to live alongside the pages that use them (for example
`docs/prints/<print-name>/`) so each print keeps its own files and notes
together. Large image sets can be added as they are prepared.

## Local preview

```bash
pip install zensical
zensical serve
```

## Contributing

- Add each print as its own Markdown page under `docs/prints/`.
- Put the image files in the same folder as the page and link them relatively.
- Add the page to the `nav` list in `zensical.toml`.
- Run `prek run --all-files` (or `pre-commit run --all-files`) before pushing.
- Only publish images you have the right to share, and credit collaborators.

## Licence and usage

The repository's code and documentation are licensed under the MIT License; see
[`LICENSE`](LICENSE). That licence covers the software and text, not the
artwork: copyright in any photographs or prints remains with their respective
owners, and they may not be reused without permission.
