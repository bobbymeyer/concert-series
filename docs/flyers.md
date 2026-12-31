# a flyer

One folder per flyer under `content/`, holding `flyer.yaml` and one image.

```yaml
performer: Ennio Morricone
openers:
  - Bruno Nicolai
  - Alessandro Alessandroni
venue: Roulette
address: 509 Atlantic Avenue, Brooklyn
date: 2026-10-03
time: "8:00 PM"
cost: $22 advance / $25 door
details: >-
  An evening of scores for Italian crime cinema, played live.
```

| Field | Takes |
| --- | --- |
| `performer` | string |
| `openers` | string, or a list of up to 4 |
| `venue` | string |
| `address` | string |
| `date` | a yaml date, formatted by `formats.date`; or a string, used as written |
| `time` | string. Quote it: bare `8:00` is a sexagesimal number in yaml |
| `cost` | string |
| `details` | string, or a list of lines |

Every field is optional. A missing one is skipped, and a stack whose fields are
all missing takes no grid cell.

| Key | Takes |
| --- | --- |
| `image` | filename, or a block with `file:`. Omit it when the folder holds one image |
| `source.*` | not a key: a file. The unscreened original, ignored when picking the image |
| `scheme` | a name from `palette.colors` |
| `color`, `background` | hex, overriding the scheme's ground |
| `seed` | any value; changes which slots are drawn |
| `page`, `grid`, `image`, `typography`, `palette`, `fonts`, `formats` | override that part of `design/design.yaml` for this flyer |
