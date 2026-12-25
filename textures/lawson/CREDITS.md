# Lawson photographic sky strips — credits & licences

Two CC0 HDRI skies are tone-mapped to sRGB upper-hemisphere equirect strips for
`phase3/src/fuji/sky.ts` (photographic sky base; the painted procedural sky is
kept as the instant fallback and for night / heavy weather).

Both sources come from the CC0 texture collection already bundled with the
Tokyo Platform repo (`D:\tmp\tokyo-platform\texture-sources\`), originally
published by [Poly Haven](https://polyhaven.com) under **CC0 1.0 Universal**
(https://creativecommons.org/publicdomain/zero/1.0/ — no attribution required;
credited here for provenance):

| Local file | Source HDRI | Authors | Licence | Use in the game |
| --- | --- | --- | --- | --- |
| `sky-kloofendal.webp` (4096×1024, 137 KB) | [`kloofendal_48d_partly_cloudy_puresky_4k.hdr`](https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky) | Greg Zaal & Jarod Guest | CC0 1.0 | Clear/partly-cloudy afternoon sky: real blue gradient, cumulus clouds and sun glow; preferred when the palette's horizon is cool/blue. |
| `sky-qwantani.webp` (2048×512, 9 KB) | [`qwantani_sunrise_puresky.hdr`](https://polyhaven.com/a/qwantani_sunrise_puresky) | Greg Zaal & Jarod Guest | CC0 1.0 | Low-sun dawn/dusk/golden-hour haze; preferred when the horizon palette is warm. |

## Modifications

1. Decoded the Radiance RGBE float data (`three/examples/jsm/loaders/HDRLoader`)
   at 4096×2048 / 2048×1024.
2. Took the upper hemisphere rows only (zenith row first, horizon row last) —
   the lower half of each "puresky" HDRI is a blurred ground, never sampled by
   the sky shader.
3. Tone-mapped with a filmic shoulder `1 − exp(−x · exposure)` (0.72 for
   Kloofendal, 0.66 for Qwantani), encoded to sRGB, gentle +4 % contrast and
   saturation, then WebP q88.
4. `sky.ts` rotates each strip about Y so its baked sun matches the current sun
   azimuth, rescales elevation to the current sun elevation, applies a mild
   day-palette white balance/exposure, and mixes the strip under the existing
   sun disc/corona, stars/moon, cirrus, volumetric cloud deck, weather and mist.

`sky.ts` was edited; the source HDRIs and the generator script live outside the
build (in the session temp workspace).

---

# Fuji photographic surface plate — credit & licence

| Local file | Source photograph | Author | Licence | Use |
| --- | --- | --- | --- | --- |
| `fuji-plate.webp` (1280×354, 67 KB) | **Fujisan.JPG** — https://commons.wikimedia.org/wiki/File:Fujisan.JPG | neotarou | **Public domain** (as marked on Wikimedia Commons) | Real north-face snow gullies, rock ribs and forest belt of Mt. Fuji, photographed from Lake Kawaguchi. |

Modifications: cropped the mountain body only (full-mountain rows, excluding
the sky and the lake/town foreground), gentle +6 % contrast and +10 %
saturation, resized to 1280×354, WebP q90. `landscape.ts` projects it onto the
existing surveyed GSI Fuji mesh by world X/Y and uses it only for surface
luminance/snow-rock pattern; the day/night palette, slope lighting, cloud
shadow, mist, weather and haze remain dynamic. The procedural snow shading is
kept as fallback when the plate has not loaded or fails.
