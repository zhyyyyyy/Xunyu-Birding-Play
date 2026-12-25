# 地面 PBR 扫描贴图来源与授权

本目录的六张地面贴图来自 [Poly Haven](https://polyhaven.com)，全部以 **CC0 1.0 Universal**（公有领域贡献）发布，可商用、可修改、无需署名；这里仍保留来源、作者与处理方式，便于追溯。

| 本地文件 | 原始文件 | 用途 | 处理 |
| --- | --- | --- | --- |
| `concrete_floor_diff.webp` | `concrete_floor_diff_2k.jpg`（2048²） | 人行道 / 站前广场混凝土板反照率 | 有损 WebP，质量 88 |
| `concrete_floor_nor.webp` | `concrete_floor_nor_gl_2k.jpg`（2048²，OpenGL +Y） | 混凝土板法线 | 有损 WebP，质量 93，未改名通道 |
| `concrete_floor_rough.webp` | `concrete_floor_rough_2k.jpg`（2048²） | 混凝土板粗糙度 | 有损 WebP，质量 88 |
| `asphalt_02_diff.webp` | `asphalt_02_diff_1k.jpg`（1024²） | 站前车场与车行道沥青反照率 | 有损 WebP，质量 90 |
| `asphalt_02_nor.jpg` | `asphalt_02_nor_gl_1k.jpg`（1024²，OpenGL +Y） | 沥青法线 | **原样保留 JPEG**；1K 法线 R/G 信号幅度小，WebP 4:2:0 会明显损伤细粒法线 |
| `asphalt_02_rough.webp` | `asphalt_02_rough_1k.jpg`（1024²） | 沥青粗糙度 | 有损 WebP，质量 90 |

## 来源与作者

- **Concrete Floor** — https://polyhaven.com/a/concrete_floor — by eye-candy.xyz
- **Asphalt 02** — https://polyhaven.com/a/asphalt_02 — by Rob Tuytel
- 授权：https://polyhaven.com/license — CC0 1.0 Universal，https://creativecommons.org/publicdomain/zero/1.0/

原始 JPG 取自 Tokyo Platform 仓库 `texture-sources/surfaces/`（Poly Haven 原始下载，未改动），详见那边 `CREDITS.md`。SHA-256（原始）：

- `concrete_floor_diff_2k.jpg` — `72249ce8ba5cedd518ebb60840e882a3506a4b2a24958055d1b36752dbcfda36`
- `concrete_floor_nor_gl_2k.jpg` — `b540b5d2ecb3d9eae96dbfda158b488abae243fe5d77b3ea37cc5453015419bf`
- `concrete_floor_rough_2k.jpg` — `03db782c91585efd510282792338b54a89742c416ede34c8a2a65ada6fbab778`
- `asphalt_02_diff_1k.jpg` — `1aa5ce99f58a625c71d48cfc3e68b65ca85ccb00f39e045c0a928608a0ea25ed`
- `asphalt_02_nor_gl_1k.jpg` — `42a1c381b53204e83a982db2864479a30bc127bbdeebb1006f8ee51bff099df3`
- `asphalt_02_rough_1k.jpg` — `70ba3edc65525eb4dc366cf010ca7ae0bd34e0251ff0225c2dad627a873d0712`

运行时的色调/对比度调整（把暖赭色混凝土收成站前暖灰混凝土、压低沥青扫描自带裂缝的对比度，避免盖过手绘裂缝）在 `phase3/src/rendering/ground-scan.ts` 的 `GRADED` 中完成，不写回贴图。

## 使用方式

- `ground-scan.ts` 用 Three 的 `ImageLoader` 从同源 `./textures/ground/*` 异步载入（相对页面 `document.baseURI`，因此部署在根路径或子路径都能解析）；场景先以同尺寸的混凝土色占位图编译材质，图片到达后原地替换像素与 mipmap，不重建材质、不改变管线布局。
- 物理尺度：混凝土扫描每 3.6 m 重复一次（2048² → 约 1.76 mm/纹素；3.6 m 故意不是 0.96 m 板缝网格的倍数，避免扫描斑块每 4 块板与板缝锁步重复），沥青每 5.4 m 重复一次（1024² → 约 5.3 mm/纹素）。人行道 UV 每单位 4.8 m、沥青 UV 每单位 6 m，由 `PAVER_TILE_M` / `ASPHALT_TILE_M` 统一给出。
- 扫描贴图之外的所有「历史层」都是运行时生成的 DataTexture，不新增下载资源：`ground-wear.ts` 生成 2048×256 的 Lawson 人行道一次性磨损图（补丁/工具沟/裂缝/油渍/口香糖/落叶/墙脚与路缘泥、门到斑马线的踩踏光泽）和 256² 世界空间宏观噪声，`forecourt.ts` 生成 512² 盲道釉面 patina（细裂、划痕、针孔、污渍）。它们只在现有地面/盲道材质里多采样 1–3 次，不增加渲染 pass 或 draw call；地面仍然禁用不了雨/雪/积水原有节点。
- 页面根元素的 `data-ground-scan` 属性只为加载自检（`loading` / `loaded` / `fallback:…`），不参与渲染。
