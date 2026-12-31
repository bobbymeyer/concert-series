# commands

`python3 -m flyer [--design PATH] [--content DIR] COMMAND`

| Command | Does |
| --- | --- |
| `build [slug ...]` | Render to `out/`. The default command. Omit slugs for all. |
| `list` | Content folders, their photo, its pixel size and orientation. |
| `inspect [slug ...]` | Print the resolved slots, grid rows and every baseline. Writes nothing. |
| `sheet [slug ...]` | Write `out/index.html`, a contact sheet of the built SVGs. |

| Option | Applies to | Default |
| --- | --- | --- |
| `--design PATH` | all | `design/design.yaml` |
| `--content DIR` | all | `content` |
| `--out DIR` | `build`, `sheet` | `out` |
| `--no-embed` | `build` | off; references the photo and fonts instead of inlining them |

| Make target | Runs |
| --- | --- |
| `make` / `make all` | `build`, then `sheet` |
| `make build` | render every content folder |
| `make sheet` | build, then write `out/index.html` |
| `make web` | rescreen the photos at `WEB_DPI` (150) and build to `out/web` |
| `make list` | list content folders |
| `make test` | `python3 -m unittest discover -s tests` |
| `make clean` | `rm -rf out` |

## output

One SVG per flyer in `out/`, 8.5 × 11in, `viewBox` in points. The photo is
inlined as a data URI and the font weights in use are embedded as `@font-face`.
Each line of type carries its measured width as `textLength`. The photo's tone
is an SVG filter, not a CSS blend mode.

About 3.2MB a flyer at the committed 300 dpi screen, 1.4MB from `make web`.
