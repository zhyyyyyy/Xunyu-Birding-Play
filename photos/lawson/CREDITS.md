# Lawson photographic print assets — credits & licences

This directory holds **composed print textures** for Lawson's shop windows, the
three banners above the windows/doors, and the magazine rack. They are derived
works: real, licensed photographs (mostly Wikimedia Commons) cropped, colour
graded, resized and combined with new Japanese copy in an offline Pillow build.
Nothing here is scraped from Lawson's website or from unlicensed stock sites.

- Runtime code: `phase3/src/fuji/lawson-photo-assets.ts` (async texture swap;
  the procedural canvas artwork remains only as an immediate fallback).
- Wiring: `phase3/src/fuji/lawson-details.ts` (window posters + magazine rack)
  and `phase3/src/fuji/shopfronts.ts` (door banner + two window banners).
- A machine-readable source map is in `manifest.json`.
- Photos were accessed on 2026-12-24 via the Wikimedia Commons API. The
  artwork is a fan-made, non-commercial prototype; **Lawson, MACHI café,
  Karaage-kun and the Lawson logo are trademarks of Lawson, Inc.** Nothing here
  implies endorsement by Lawson or by any photographer.

## Attribution, licences, modifications

Every JPEG below is a **modified** work: the source photograph was cropped to
the sign aspect, colour graded, resized to 1024–2560 px wide, and recomposed
with typographic overlays, price bursts, borders, shadows and fine grain.
The table lists the original photograph(s) used in each file.

| Local file (size) | Source photograph(s) — author — licence |
| --- | --- |
| `poster-karaage.jpg` (1280×1869) | **Japanese Karaage.jpg** — ノボホショコロトソ — [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — https://commons.wikimedia.org/wiki/File:Japanese_Karaage.jpg |
| `poster-onigiri.jpg` (1280×1575) | **Japanese rice balls (onigiri).jpg** — tednmiki — [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) — https://commons.wikimedia.org/wiki/File:Japanese_rice_balls_(onigiri).jpg |
| `poster-coffee.jpg` (1280×1723) | **17cinnamonkava24.jpg** — Niks Vm — [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) — https://commons.wikimedia.org/wiki/File:17cinnamonkava24.jpg |
| `poster-sweets.jpg` (1280×1713) | **プレミアムロールケーキ.jpg** (Lawson Premium Roll Cake) — Popbeans — [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) — https://commons.wikimedia.org/wiki/File:%E3%83%97%E3%83%AC%E3%83%9F%E3%82%A2%E3%83%A0%E3%83%AD%E3%83%BC%E3%83%AB%E3%82%B1%E3%83%BC%E3%82%AD.jpg |
| `banner-chicken.jpg` (2560×324) | **Karaagekun Red.jpg** (Lawson Karaage-kun) — Corpse Reviver — [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) — https://commons.wikimedia.org/wiki/File:Karaagekun_Red.jpg |
| `banner-rice.jpg` (2560×375) | **Onigiri in Kyoto for sale March 16 2020 01-54PM.jpeg** — Nesnad — [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — https://commons.wikimedia.org/wiki/File:Onigiri_in_Kyoto_for_sale_March_16_2020_01-54PM.jpeg |
| `banner-cafe.jpg` (2560×380) | **A cup of coffee.jpg** — Arisepeter — [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) — https://commons.wikimedia.org/wiki/File:A_cup_of_coffee.jpg |
| `print-magazines.jpg` (2560×1225) | **21 photographic magazine covers** — see the next table. Covers are cropped to 420×460, given new Japanese mastheads/cover lines, then placed on a shelving rack with new price tags and lighting. |

### The 21 covers inside `print-magazines.jpg`

| # | Cover | Source photograph — author — licence |
| --- | --- | --- |
| 1 | 旅 / TRAVEL | **Enoshima tram 2024 08.jpg** — Smiley.toerist — [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) — https://commons.wikimedia.org/wiki/File:Enoshima_tram_2024_08.jpg |
| 2 | カメラ / CAMERA | **1950’s West German Rangefinders** — Bill McMannis — [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) — https://commons.wikimedia.org/wiki/File:1950%E2%80%99s_West_German_Rangefinders_-_Flickr_-_BillMcMannis.jpg |
| 3 | 富士山 / FUJI | **Kawaguchiko, Part I - Kawaguchiko6814.jpg** — lumoplank — [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) — https://commons.wikimedia.org/wiki/File:Kawaguchiko,_Part_I_-_Kawaguchiko6814.jpg |
| 4 | ラーメン / RAMEN | **Shoyu-ramen of Lawson.jpg** (a real Lawson product) — 毒島みるく — [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) — https://commons.wikimedia.org/wiki/File:Shoyu-ramen_of_Lawson.jpg |
| 5 | 鉄道 / RAIL | **0 fuji.JPG** (Shinkansen in front of Mt. Fuji) — Shellparakeet — [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) — https://commons.wikimedia.org/wiki/File:0_fuji.JPG — via Tokyo Platform `public/station/train.webp` |
| 6 | 自然 / NATURE | **Japanese alps forest (51831653906).jpg** — Raita Futo — [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) — https://commons.wikimedia.org/wiki/File:Japanese_alps_forest_(51831653906).jpg |
| 7 | 写真 / PHOTOGRAPHY | **Fuji Through the Pines - Mount Fuji from Fuji Five Lakes** — Ed Stuurman — [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — https://commons.wikimedia.org/wiki/File:Fuji_Through_the_Pines_-_Mount_Fuji_from_Fuji_Five_Lakes_-_Ed_Stuurman.jpg |
| 8 | 車 / CAR | **2018-11-17 SUZUKI JIMNY (30983263487).jpg** — MIKI Yoshihito — [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) — https://commons.wikimedia.org/wiki/File:2018-11-17_SUZUKI_JIMNY_(30983263487).jpg |
| 9 | 音楽 / MUSIC | **A&M Records 12″ LP (Side 1).jpg** — DiscoA340 — [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) — https://commons.wikimedia.org/wiki/File:A%26M_Records_12%22_LP_(Side_1).jpg |
| 10 | アウトドア / OUTDOOR | **Mt.Kinposan (Kinpohsan) 20130707-P7070039** — Ken H / @chippyho — [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) — https://commons.wikimedia.org/wiki/File:Mt.Kinposan_(Kinpohsan)_20130707-P7070039_(9256223644).jpg |
| 11 | ライフ / LIFE | **Afternoon Coffee.jpg** — tritra tralala — Public domain (as marked on Commons) — https://commons.wikimedia.org/wiki/File:Afternoon_Coffee.jpg |
| 12 | 珈琲 / COFFEE | **Ahoy! (7832576116).jpg** — Christopher Michel — [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) — https://commons.wikimedia.org/wiki/File:Ahoy!_(7832576116).jpg |
| 13 | 山歩き / HIKING | **Autumn in Japan alps (52460317999).jpg** — Raita Futo — [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) — https://commons.wikimedia.org/wiki/File:Autumn_in_Japan_alps_(52460317999).jpg |
| 14 | 夜景 / NIGHT VIEW | **Fujiyoshida - Fujiyoshida6758.jpg** — lumoplank — [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) — https://commons.wikimedia.org/wiki/File:Fujiyoshida_-_Fujiyoshida6758.jpg |
| 15 | 街歩き / CITY WALK | **Around Shinjuku.jpg** — Syced — [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) — https://commons.wikimedia.org/wiki/File:Around_Shinjuku.jpg |
| 16 | おにぎり / ONIGIRI | **四国おにぎりセット (29292433797).jpg** (a real Lawson onigiri pack) — Hajime NAKANO — [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) — https://commons.wikimedia.org/wiki/File:%E5%9B%9B%E5%9B%BD%E3%81%8A%E3%81%AB%E3%81%8E%E3%82%8A%E3%82%BB%E3%83%83%E3%83%88_(29292433797).jpg |
| 17 | スイーツ / SWEETS | **Japanese Christmas Cake 2011.jpg** — nubobo — [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) — https://commons.wikimedia.org/wiki/File:Japanese_Christmas_Cake_2011.jpg |
| 18 | グルメ / GOURMET | **Fast foods of Lawson convenience store.jpg** (real Lawson hot-snack case) — Corpse Reviver — [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) — https://commons.wikimedia.org/wiki/File:Fast_foods_of_Lawson_convenience_store.jpg |
| 19 | ドライブ / DRIVE | **Daihatsu Thor front.jpg** — Ominae — [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) — https://commons.wikimedia.org/wiki/File:Daihatsu_Thor_front.jpg |
| 20 | 散歩 / WALK | **Around Shinjuku 2.jpg** — Syced — [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) — https://commons.wikimedia.org/wiki/File:Around_Shinjuku_2.jpg |
| 21 | 森林浴 / FOREST | **Hiking in Aokigahara Sea of Trees (50295849761).jpg** — Big Ben in Japan — [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) — https://commons.wikimedia.org/wiki/File:Hiking_in_Aokigahara_Sea_of_Trees_(50295849761).jpg |

The magazine titles, cover lines, prices and issue numbers (including
"2026 WINTER", "定価 780円", "No.122–142") are fictional copy created for this
project; the covers are not reproductions of any real magazine.

## Share-alike notes

Several sources are CC BY-SA. As required by that licence, the derived prints
that incorporate them are made available under the same licence version as the
source (CC BY-SA 2.0 / 3.0 / 4.0 as listed above); where a print combines
several sources, it is additionally offered under CC BY-SA 4.0. You must credit
the photographer(s), link the licence(s), indicate that changes were made, and
share adaptations under the same terms. CC BY 4.0 sources require attribution
only. CC0 and public-domain sources require no attribution but are credited here
for provenance.

## Not included / fallbacks

The "LAWSON アプリ" poster (`drawAppPoster` in `lawson-art.ts`) is intentionally
kept as original vector-style promo artwork rather than a photo, so it has no
entry here. If a photo fails to load, the original procedural canvas art stays
on screen; no broken or blank textures.
