# tech

Python 3.11 and PyYAML. No other dependencies; the type is measured by reading
the font's own tables. The tools in `tools/` ask for more, and nothing in
`flyer/` needs them.

```sh
make test
```

134 tests. The fourteen covering `tools/halftone.py` want Pillow and skip
without it; the rest are standard library only. Default branch is `main`.

Type is [Rethink Sans](https://github.com/hans-thiessen/Rethink-Sans) by Hans
Thiessen under the SIL Open Font License 1.1, vendored in `design/fonts/` as
four static instances.

The example photographs are archival, from Wikimedia Commons, screened at
45 lpi and credited in `content/PHOTO-CREDITS.md`. None of them depicts the
composer named on the flyer.
