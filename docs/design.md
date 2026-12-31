# the design

`design/design.yaml`. Lengths take `in`, `mm`, `cm`, `pt`; a bare number is
points.

| `page` | Default |
| --- | --- |
| `width`, `height` | `8.5in`, `11in` |
| `margin` | `0.5in`, trim edge to text |
| `gutter` | `0.5in`, photo edge to text |

| `grid` | Takes | Default |
| --- | --- | --- |
| `split` | `auto`, `vertical`, `horizontal` | `auto`: vertical unless the photo is landscape |
| `flow` | `auto`, `column`, `row` | `auto`: column on a vertical split |
| `columns.column`, `columns.row` | integer | `1`, `5` |
| `column_gap` | length | `16` |
| `row_gap.column`, `row_gap.row` | length, a floor between grid rows | `0`, `12` |
| `row_align` | `top`, `center`, `bottom` | `bottom`: cells in a row share a last baseline |

| `image` | Takes | Default |
| --- | --- | --- |
| `cell` | `start`, `end`, `random` | `random` |
| `h_align`, `v_align` | `start`, `middle`, `end`, `random` | `random` |
| `embed` | bool, inline the photo as a data URI | `true` |
| `treatment.desaturate` | `0`–`1`, `1` being fully grey | `1.0` |
| `treatment.blend` | `auto`, `multiply`, `screen` | `auto`: multiply on a light ground, screen on a dark one |
| `treatment.shadow`, `treatment.highlight` | `auto`, a role, or hex | `auto`, following the blend |

Alignments accept `start`/`middle`/`end`, or `top`, `bottom`, `left`, `right`,
`center` interchangeably.

| `palette` | Takes | Default |
| --- | --- | --- |
| `colors` | named grounds, one per flyer | six |
| `ink.dark`, `ink.light` | the only two type colours | `#000000`, `#FFFFFF` |
| `switch_at` | `auto`, or a luminance `0`–`1` | `auto`: whichever ink contrasts more |
| `tint` | `0`–`1`, ink held back toward the ground | `0.72` |
| `assign` | `series` rotates grounds by position, `independent` hashes each flyer | `series` |

| `typography` | Takes | Default |
| --- | --- | --- |
| `family`, `fallback` | font names | `Rethink Sans` |
| `align` | where the block sits on its free axis | `random` |
| `text_length` | bool, pin each line to its measured width | `true` |
| `order` | one entry per grid cell; a list stacks those fields in one cell | |
| `defaults` | merged under every field | |
| `fields` | per-field overrides | |

| Field style | Takes |
| --- | --- |
| `size` | points |
| `weight` | `400`, `500`, `700`, `800` |
| `leading` | multiple of the size |
| `tracking` | em |
| `case` | `upper`, `lower`, `title`, `none` |
| `color` | `ink`, `ground`, `tint`, or hex |
| `space_after` | points below the descenders, before the next cap line |
| `span` | grid columns, or `all` |
| `join` | joins a list into one run instead of a line per item |
| `max_items` | caps a list; more is an error |
| `bind_max` | a word this short binds to the next; `0` turns it off |
| `fit` | bool, may shrink alone to fit the measure |

`formats.date` and `formats.time` take one strftime pattern or a list of them,
longest first. A field takes the longest that sets on one line in its column.
