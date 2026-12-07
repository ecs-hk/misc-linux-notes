# Utilities for photo magic

## Resize photo to 4" x 6"

```bash
#!/bin/bash

# Requires package 'imagemagick'

set -ue

_input="${1}"
_output="resized-${_input}"
_orientation="${2:-portrait}"

case "$_orientation" in
  landscape)
    geometry=1800x1200
    ;;
  portrait)
    geometry=1200x1800
    ;;
  *)
    printf 'Usage: %s INPUT [portrait|landscape]\n' "$0" >&2
    exit 2
    ;;
esac

magick "$_input" -auto-orient -resize "${geometry}^" \
-gravity center -extent "$geometry" \
-units PixelsPerInch -density 300 "$_output"
```

## Print photo dimensions in inches

```bash
#!/bin/bash

# Requires package 'imagemagick'

set -ue

_input="${1}"

identify \
-format '%w × %h pixels; %x × %y %U\n' "${_input}"

identify \
-format '%[fx:w/resolution.x] × %[fx:h/resolution.y] inches\n' "$_input"
```
