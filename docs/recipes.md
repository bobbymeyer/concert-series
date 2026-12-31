# recipes

Add a flyer:

```sh
mkdir content/piero-piccioni
cp ~/photo.jpg content/piero-piccioni/
$EDITOR content/piero-piccioni/flyer.yaml
make
```

See what a flyer resolved to without writing:

```sh
python3 -m flyer inspect piero-piccioni
```

Keep the SVGs small while iterating, then inline everything for the printer:

```sh
python3 -m flyer build --no-embed
python3 -m flyer build
```

Generate a stand-in photo for a flyer that has none:

```sh
python3 tools/make_placeholder.py content/piero-piccioni/photo.png 900x1200
```

Screen the photos for a one-ink press. `tools/halftone.py` crops each one to
its cell at the alignment the flyer resolved, then halftones it at the cell's
printed size, so the dots land 1:1 on the page, turned off the page axes so
the screen reads as a screen rather than as a grid. Needs Pillow and
[halftoner](https://github.com/bobbymeyer/halftoner):

```sh
python3 tools/halftone.py                       # report, write nothing
python3 tools/halftone.py --write
```

| `halftone.py` | Does |
| --- | --- |
| `[slug ...]` | report each flyer's cell and photo; omit for all |
| `--write` | replace the photo; without it nothing is written |
| `--profile NAME` | halftoner press profile; `newsprint_nominal` |
| `--ruling N` | screen, in lines per inch; `45` |
| `--angle DEG` | screen angle off the page axes; `22.5`. At `45` the dots land back on a straight grid |
| `--dpi N` | device resolution; `300` |
| `--ink HEX` | the one ink, before the flyer's ramp; `#141414` |
| `--force` | screen a photo that is already screened |

Screening reads `content/<slug>/source.*`, the unscreened original, when the
folder keeps one; the flyer never treats that file as its image. Without a
source it reads the photo itself, once: the crop is baked in, so a screened
photo ignores `image.h_align` and `image.v_align`, and re-screening it is
refused.

The committed photos are screened at 300 dpi, for the printer. For the web,
rescreen from the sources at half that and build beside them:

```sh
make web                    # out/web, about 1.4MB a flyer
make web WEB_DPI=200
```

Make the same flyers the other way, to compare. `tools/diffuse.py` hands the
same fields, the same ground and the same house brief to an image model in one
prompt and keeps what comes back -- no layout engine, no second pass. Needs an
OpenAI key in `OPENAI_API_KEY`:

```sh
python3 tools/diffuse.py --dry-run          # print the prompts, spend nothing
python3 tools/diffuse.py ennio-morricone
```

| `diffuse.py` | Does |
| --- | --- |
| `[slug ...]` | generate each flyer; omit for all |
| `--dry-run` | print the prompts and call nothing |
| `--model NAME` | `gpt-image-1` |
| `--size WxH` | `1024x1536`, the nearest portrait size the model offers |
| `--quality` | `low`, `medium`, `high`; `high` |
| `--out DIR` | `content/diffusion` |

The page is 8.5 by 11in, which the model cannot be asked for: 1024x1536 is
2:3. The six it returned are kept in `content/diffusion/`, as they came back.

Take photos from Wikimedia Commons. `tools/fetch_commons.py` keeps only CC0,
CC BY, CC BY-SA and public domain, and writes `content/PHOTO-CREDITS.md`:

```sh
python3 tools/fetch_commons.py --search "Alfa Romeo Polizia di Stato"
python3 tools/fetch_commons.py piero-piccioni --file "File:Example.jpg" --write
```

| `fetch_commons.py` | Does |
| --- | --- |
| `[slug ...]` | report free candidates for each flyer's performer |
| `--write` | download; without it nothing is written |
| `--search TERMS` | list free files matching the terms and stop |
| `--file FILE` | fetch one named Commons file into the one named slug |
| `--index N` | take the Nth candidate, 1-based |
| `--query TERMS` | search for this instead of the performer |
| `--credits-only` | re-record attributions without downloading again |
| `--content DIR` | content folder |
