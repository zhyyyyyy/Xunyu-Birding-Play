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

---

# Photographic surface maps — trees, neighbouring houses, Honcho shopfronts

All six are **CC0 1.0 Universal** (no attribution required; credited for
provenance). They are derived from [Poly Haven](https://polyhaven.com/license)
CC0 photo textures that were already part of this project's own CC0 texture
set (the retired `demo25/src/textures/*.webp` derivatives in git history and
`D:\tmp\tokyo-platform\texture-sources\`), then re-toned/re-packed for the
existing vertex-colour PBR slots. Assets are swapped into the existing
procedural textures at runtime; the painted versions stay as fallback.

| Local file | Source (Poly Haven, CC0 1.0) | Modifications | Used by |
| --- | --- | --- | --- |
| `surface-leaf-atlas.webp` (512², RGBA) | **Island Tree 02** leaves — https://polyhaven.com/a/island_tree_02 — via legacy `demo25/src/textures/spray.webp` | Leaf-spray cut-outs re-packed into the existing 2×2 atlas; alpha cleaned, luminance normalised to a pale neutral-green so the tree species vertex tint still colours the crown. | `street-props.ts` → `leafAtlas()` (broadleaf tree crowns; zelkova / camphor / maple) |
| `surface-bark.webp` (512²) | **Bark Brown 02** — https://polyhaven.com/a/bark_brown_02 — via legacy `bark.webp` | Real bark resized; luminance normalised (mean ≈0.62) and chroma reduced so the existing per-tree bark tint multiplies it naturally. | `street-props.ts` → `barkAtlas()` (trunks, limbs, roots) |
| `surface-siding.webp` (512²) | **Wood Table 001** — https://polyhaven.com/a/wood_table_001 — via legacy `wood.webp` | Real wood grain re-toned to weathered pale beige; baked 18 horizontal clapboard laps, staggered butt joints, damp bands, rain runs, eave shade and foot splash to match the previous 4.8 m × 3.6 m facade UV layout. | `neighbors-detail.ts` → `sidingTexture()` (stepped house podium weatherboards) |
| `surface-plaster.webp` (512²) | **Concrete Floor Worn 001** — https://polyhaven.com/a/concrete_floor_worn_001 — via `texture-sources/surfaces/concrete_floor_worn_001_diff_2k.jpg` | Centre crop resized to 512², warmed/normalised to a pale lime-cement render, light rain runs and head/foot grime re-baked. | `neighbors-detail.ts` → `plasterTexture()` (upper house walls) |
| `surface-honcho-wood.webp` (512²) | **Wood Table 001** — https://polyhaven.com/a/wood_table_001 — via legacy `wood.webp` | Real timber grain normalised to a pale warm board (mean ≈0.83, low chroma) so Honcho shop vertex colours tint each facade; replaces the painted 256² wood map. | `honcho-art.ts` → `makeMaps().wood` (Honcho timber frames, lattices, doors, boards) |
| `surface-honcho-stone.webp` (512²) | **Rock Boulder Cracked** — https://polyhaven.com/a/rock_boulder_cracked — via legacy `stone.webp` | Real cracked stone/plaster surface lightened to pale grey (mean ≈0.86, low chroma) for vertex-coloured stone bases, sills, plinths and posts. | `honcho-art.ts` → `makeMaps().stone` (Honcho stone plinths/plinths/posts) |

Reference context: the Honcho 2-chome dressing (`honcho-art.ts` /
`honcho-dress.ts`) models the real street's mixed weathered timber, pale lime
render and stone plinth details; these photographic maps are generic CC0
materials, not copies of any specific shop's signage or brand.
