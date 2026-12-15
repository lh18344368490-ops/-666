# CAH-AILS-STYLE-DATASET-V1-PREPARATION-REPORT-001

## 1. 状态与摘要

- 最终状态：**PREPARATION_COMPLETED_WITH_NOTES**
- 数据集：`yslx-style-v1`（纯画风 LoRA，个人本地训练集）
- 生成时间：2026-12-15T17:23:59.007003+08:00
- 原始图库：`D:\Pixiv 画师「永世离香」（ID：30533471）`
- 数据集目录：`D:\AI-Development\Projects\CaptainAIHub\artifacts\ai-lora-studio\datasets\yslx-style-v1`
- 源图数量：20；处理后图片：20；Caption：20
- 核心处理：RGBA 展平到白底、保持宽高比的 contain-fit、居中白色 padding、统一输出为 SDXL 兼容的 1024×1024 PNG（RGB）；未裁切、未拉伸。
- **重要说明**：当前 Captain AI Hub 训练实现不支持逐图分桶（`bucket_mode` 在 UI 被强制设为 `false`，工作流使用 `LatentBatch`，不使用 `ResolutionBucket`）。因此本次没有伪造多宽高比分桶支持，只生成单一 1024×1024 桶；如需多宽高比逐图分桶，需要另行授权修改训练实现。

## 2. 原始素材匹配结果

| ID | 原始文件名 | 原始分辨率 | 格式/模式 | 原始文件大小 | 水印检查 |
|---:|---|---:|---|---:|---|
| 066 | `p02_151591761_by_永世离香.png` | 2911×4245 | PNG/RGBA | 20,943,274 B | NONE_VISIBLE |
| 058 | `p01_151591761_by_永世离香.png` | 4288×2898 | PNG/RGBA | 22,167,978 B | NONE_VISIBLE |
| 063 | `p01_152158438_by_永世离香.png` | 1664×2420 | PNG/RGBA | 6,898,760 B | NONE_VISIBLE |
| 073 | `p03_151591761_by_永世离香.png` | 2911×4270 | PNG/RGBA | 21,466,649 B | NONE_VISIBLE |
| 098 | `p06_151809312_by_永世离香.png` | 2911×4271 | PNG/RGBA | 16,825,330 B | NONE_VISIBLE |
| 081 | `p04_151591761_by_永世离香.png` | 4288×2897 | PNG/RGBA | 22,467,429 B | NONE_VISIBLE |
| 111 | `p08_151854809_by_永世离香.png` | 2911×4269 | PNG/RGBA | 18,709,802 B | NONE_VISIBLE |
| 100 | `p06_151891635_by_永世离香.png` | 2656×4652 | PNG/RGBA | 19,351,500 B | NONE_VISIBLE |
| 120 | `p10_151891635_by_永世离香.png` | 2911×4268 | PNG/RGBA | 19,964,872 B | NONE_VISIBLE |
| 083 | `p04_151809312_by_永世离香.png` | 2911×4270 | PNG/RGBA | 19,027,049 B | NONE_VISIBLE |
| 092 | `p05_151854809_by_永世离香.png` | 2911×4269 | PNG/RGBA | 16,479,374 B | NONE_VISIBLE |
| 094 | `p05_152158438_by_永世离香.png` | 1664×2421 | PNG/RGBA | 6,625,067 B | NONE_VISIBLE |
| 086 | `p04_152158438_by_永世离香.png` | 1664×2418 | PNG/RGBA | 7,431,183 B | NONE_VISIBLE |
| 062 | `p01_151891635_by_永世离香.png` | 2656×4649 | PNG/RGBA | 17,587,604 B | NONE_VISIBLE |
| 110 | `p08_151809312_by_永世离香.png` | 2911×4270 | PNG/RGBA | 20,237,214 B | NONE_VISIBLE |
| 085 | `p04_151891635_by_永世离香.png` | 2656×4659 | PNG/RGBA | 17,139,116 B | NONE_VISIBLE |
| 075 | `p03_151809312_by_永世离香.png` | 2911×4271 | PNG/RGBA | 18,175,795 B | NONE_VISIBLE |
| 069 | `p02_151891635_by_永世离香.png` | 2656×4656 | PNG/RGBA | 17,939,468 B | NONE_VISIBLE |
| 068 | `p02_151854809_by_永世离香.png` | 4287×2894 | PNG/RGBA | 18,663,628 B | NONE_VISIBLE |
| 059 | `p01_151769840_by_永世离香.png` | 2911×4276 | PNG/RGBA | 20,719,304 B | NONE_VISIBLE |

原始文件全部匹配成功；文件名、尺寸、格式与筛选元数据一致，20 张原图 SHA-256 均与筛选结果 JSON 一致。无可见水印（依据原始视觉筛选记录及原图复核）。

## 3. 每张图片的 SHA-256（原始与处理后）

| ID | 原始 SHA-256 | 处理后 SHA-256 |
|---:|---|---|
| 066 | `F57C8EEAD3ED5A7EDE2271131FF9FCF4C2E4AFDA61F0701EAB000937C898C1DD` | `2559C07FFE4BCF64B580CC0FCC765CEF596FA52010EFA4D8F249872A240F2DDD` |
| 058 | `6D5DD3EE5702A5377A140C2D00B9FF22949A42CAD11894A3F76E0CCCD203DB87` | `3672013AA8FA7164C14786894DB2696B87144DE0EA6858818C6F52D3ABE7688F` |
| 063 | `8E890585A1DD97C7A7EDEFFF20FC56983CE00A2AE00780EBE4FB26D26646B6AF` | `453545A74D57F6DDDFD28B97A64609FF22861A0A67038ED811565C5DDD4EA9F8` |
| 073 | `AFD53913DC5F2F5920E769892A4C38CF9A1A9B69B3EC009D34F945B8D981D222` | `54B1C88BE46404BEB9B2AE4B44C8613E047CDCEA5EE76DB2102360D1AFB225F6` |
| 098 | `45C72004B759A16A4E27DFD86DFB8FD9F8832A4E587BF752BB2A1347FE92CE81` | `806D00BB66CCF631818E48712C4ED42EAD3825943560D3E0B52F23D0145D2A55` |
| 081 | `CC16975A3A2B54E8F3FB06D868133CF3119CDA08B69AB210751AAD48A2909D81` | `C7086365741C94188D4E5B8A2BC3FC454294FB4A2FEE918B61A2525537A92AD4` |
| 111 | `75DEF96135A64649ED36DD55988EC3AB2F2FF500339BC96DFEB904624364793E` | `49128A2765CDEEAE01197373B9F0A53A0C754D1ABD4FCDA9F80B54F9BF0D396D` |
| 100 | `D9E97BF5F917FC58A97AD9E367FF40927B53E23403D216B4D67225E8B30806E9` | `9DEDCBCF081271970E0D8451CB379E2FDC54A91E16D9BD02D1A4A3CF452483A8` |
| 120 | `F17BF2052DD02AA5132E82FA1855F4D55F0CCFB9EB1BD103C825FDFDD29BED0F` | `1F7186BBD0450F9B7F0E1287A52565363BEC96D095DEB06D057CB461FAB47D61` |
| 083 | `768DC9A9C6F06122C8077621BC25701B50E22BF0B0676D6B73C570393E07383F` | `3C17084CFF0B42E556177DEF32DE88CEB7CDBFCA416D7297004F29BFFF7DBDF7` |
| 092 | `AFF8DBBE74DCC4A941044E1F8D76D7D3576B6E040BF49726FB794B88360434E5` | `9A21AE0CDC428A973AE4241B86581EECA4C1A789097FAA786E8A1A3540BF8EB0` |
| 094 | `3B260A0D8B117A57C941C92BC0CC26E014DA79C6715A08FBA6365B62C0C10458` | `63B3E9E01434B6A4D913F52D1E897CAC12B82A9FEDAA6480E83364EB8762780A` |
| 086 | `0D03A0BFF40014D863E01A197336AB3A88D01D76CC584249FA4D490A2F0471AC` | `9A42F816DC05A47ED8C05BC3963C2F1A75A3C3B16AB4DC108E680FA06BE42EC2` |
| 062 | `D798D2DC2F4187E85ED140C281C1BBC0BE37FFA822DDD8E57D446CC7F17448A9` | `A9B26C4AAF6586853BF876DEDF2CCDD6C22C5C303097CD0E7DF784BF3668763D` |
| 110 | `4088B63DB9C26390D06FBF7EB6C48F2B9DD6A459A6B11C6A3980EB2A1418AB51` | `A62BD8D8949032E5CD72DFDF4C90381CC8885D46A40B639D7A14A2A9ACB1639E` |
| 085 | `FBAEFEF0163C544C0872510AA9BDFE2E288C6EFD28FB92672E11ED25882E77FA` | `502F8766270062419D2039000B85E7A14EA82C66AB19C8FC3198D1E522918119` |
| 075 | `497D31AE0A7472E571865AEBA809C61F7362976596FB8D39D789ADF6D7ED2126` | `877EA1E1E9C9061F728F534967EA3811CC2B4083468258D092D8A1050F74018F` |
| 069 | `46B893D38D68D8684918B3B9F8CA124362C02F5A5E99837528DFCA46DCFD8CF1` | `8604F2738CDC448BD9D26C669A943E734B24A3D8ACA91A5ED2AD5FAF43847EA2` |
| 068 | `4B9ECDFDFFBE80EC166550E5828D3E9806647A1517F913422C0323E6C1730A68` | `4523654B6294E2C9EB3910F4F9F9184D5F3AD3D0D4D257806B6ACA174972A695` |
| 059 | `1305B5EF916D370713E1B32E12FC1CEE651D67E89FC41D2269E87C94BE5ACA3A` | `016BC3F56896571046BB7281303B4847248A928A30EA4670741F24732C7E389F` |

## 4. 原始及处理后分辨率与处理参数

| ID | 原始分辨率 | 处理后分辨率 | 缩放比例 | 有效内容尺寸 | Padding (L,T,R,B) | 格式/模式 |
|---:|---|---:|---:|---:|---|---|
| 066 | 2911×4245 | 1024×1024 | 0.241225 | 702×1024 | 161,0,161,0 | PNG/RGB |
| 058 | 4288×2898 | 1024×1024 | 0.238806 | 1024×692 | 0,166,0,166 | PNG/RGB |
| 063 | 1664×2420 | 1024×1024 | 0.423140 | 704×1024 | 160,0,160,0 | PNG/RGB |
| 073 | 2911×4270 | 1024×1024 | 0.239813 | 698×1024 | 163,0,163,0 | PNG/RGB |
| 098 | 2911×4271 | 1024×1024 | 0.239757 | 698×1024 | 163,0,163,0 | PNG/RGB |
| 081 | 4288×2897 | 1024×1024 | 0.238806 | 1024×692 | 0,166,0,166 | PNG/RGB |
| 111 | 2911×4269 | 1024×1024 | 0.239869 | 698×1024 | 163,0,163,0 | PNG/RGB |
| 100 | 2656×4652 | 1024×1024 | 0.220120 | 585×1024 | 219,0,220,0 | PNG/RGB |
| 120 | 2911×4268 | 1024×1024 | 0.239925 | 698×1024 | 163,0,163,0 | PNG/RGB |
| 083 | 2911×4270 | 1024×1024 | 0.239813 | 698×1024 | 163,0,163,0 | PNG/RGB |
| 092 | 2911×4269 | 1024×1024 | 0.239869 | 698×1024 | 163,0,163,0 | PNG/RGB |
| 094 | 1664×2421 | 1024×1024 | 0.422966 | 704×1024 | 160,0,160,0 | PNG/RGB |
| 086 | 1664×2418 | 1024×1024 | 0.423490 | 705×1024 | 159,0,160,0 | PNG/RGB |
| 062 | 2656×4649 | 1024×1024 | 0.220262 | 585×1024 | 219,0,220,0 | PNG/RGB |
| 110 | 2911×4270 | 1024×1024 | 0.239813 | 698×1024 | 163,0,163,0 | PNG/RGB |
| 085 | 2656×4659 | 1024×1024 | 0.219790 | 584×1024 | 220,0,220,0 | PNG/RGB |
| 075 | 2911×4271 | 1024×1024 | 0.239757 | 698×1024 | 163,0,163,0 | PNG/RGB |
| 069 | 2656×4656 | 1024×1024 | 0.219931 | 584×1024 | 220,0,220,0 | PNG/RGB |
| 068 | 4287×2894 | 1024×1024 | 0.238862 | 1024×691 | 0,166,0,167 | PNG/RGB |
| 059 | 2911×4276 | 1024×1024 | 0.239476 | 697×1024 | 163,0,164,0 | PNG/RGB |

- 处理顺序：保留原始 RGBA 信息检查 → 根据实际 alpha 展平到白底 → 等比缩放（LANCZOS）到 1024×1024 内最大尺寸 → 居中白色 padding。
- 原始 alpha 实测：所有 20 张均为 RGBA，alpha 最小值 238–252、最大值 255，非不透明像素占比约 0.115%–0.390%，无全透明像素；因此执行展平，展平背景为 `#FFFFFF`。
- **未裁切、未拉伸**；处理后每张均为 1024×1024、RGB、PNG。
- 当前训练实现限制：`src/pages/Train.tsx:445-446` 强制 `bucketMode:false`；`src-tauri/src/train.rs:2227-2266` 通过 `LoadImage → VAEEncode → LatentBatch` 串联输入；`train.rs:2292` 传递 `bucket_mode`；ComfyUI `nodes_train.py:1077` 说明 bucket_mode 需要 `ResolutionBucket` 预分桶，但当前 App 未接入该节点。
- 因此本数据集的 1024×1024 是**单一统一桶**，不是逐图宽高比分桶。当前 App 若直接用不同尺寸图片会由 `LatentBatch` 对齐到第一张图的 latent 形状；本数据集通过统一尺寸避免该隐式缩放。多宽高比逐图分桶待后续单独授权和实现。

## 5. Caption 内容及检查结果

统一触发词：`yslx_style`。每张图片对应一个同名 `.txt` 文件。Caption 仅包含人物数量、可见外观、服装、姿势/视角、道具、场景和客观光照；不含目标画风描述词、水印或作者签名。

| ID | Caption 文件 | Caption 内容 |
|---:|---|---|
| 066 | `captions/p02_151591761_by_永世离香.txt` | yslx_style, 1girl, solo, long black hair, red eyes, dark red satin dress, lace trim, bat-shaped hair ornaments, holding wine glass, standing on balcony, night, full moon, red roses, cool moonlight |
| 058 | `captions/p01_151591761_by_永世离香.txt` | yslx_style, 1girl, solo, long black hair, red eyes, black and red kimono, wide sleeves, gold hair ornaments, holding folding fan, arm raised, Japanese garden, wooden veranda, autumn, red maple leaves, warm sunlight |
| 063 | `captions/p01_152158438_by_永世离香.txt` | yslx_style, 1girl, solo, long white hair, cat ears, golden eyes, black coat, red turtleneck, black pantyhose, black heeled boots, sitting on carousel horse, holding pole, carousel, blue night sky, warm lights |
| 073 | `captions/p03_151591761_by_永世离香.txt` | yslx_style, 1girl, solo, long pink hair, purple eyes, hair ornaments, white sleeveless cropped top, light blue denim shorts, sheer pink cardigan, bracelets, holding ice cream cone, holding smartphone, selfie, bright street, storefront, summer daylight |
| 098 | `captions/p06_151809312_by_永世离香.txt` | yslx_style, 1girl, solo, red hair, cat ears, red eyes, white blouse, blue apron dress, holding white mug, sitting at desk, papers, pen, window, rain, indoor, warm light |
| 081 | `captions/p04_151591761_by_永世离香.txt` | yslx_style, 2girls, 1boy, black hair, cat ears, red and white kimono, white military uniform, small girl in red and white dress, sitting, running, cherry blossom park, spring, sunlight |
| 111 | `captions/p08_151854809_by_永世离香.txt` | yslx_style, 1girl, solo, long red hair, red eyes, pointed ears, dark red evening dress, black lace sleeves, black pantyhose, sitting on bar stool, holding wine glass, bar interior, warm lamps, window, dusk |
| 100 | `captions/p06_151891635_by_永世离香.txt` | yslx_style, 1girl, solo, long green hair, yellow eyes, cream knit sweater, green skirt, kneeling on picnic blanket, picnic basket, grapes, bread, terrace, white balustrade, grapevine canopy, leaves, sea, warm dappled sunlight |
| 120 | `captions/p10_151891635_by_永世离香.txt` | yslx_style, 1girl, solo, long pink hair, purple eyes, beige jacket, lace trim, black top, burgundy pleated skirt, black thigh-high stockings, holding camera, peace sign, autumn walkway, trees, golden sunlight |
| 083 | `captions/p04_151809312_by_永世离香.txt` | yslx_style, 1girl, solo, brown hair, cat ears, red eyes, white frilled dress, red accents, holding red knit scarf, riverside park, boats, autumn leaves, warm sunlight |
| 092 | `captions/p05_151854809_by_永世离香.txt` | yslx_style, 1girl, 1boy, short green hair, cat ears, golden eyes, dark navy coat, lace blouse, man in dark coat and military cap, holding scarf, waterfront promenade, winter, cool daylight |
| 094 | `captions/p05_152158438_by_永世离香.txt` | yslx_style, 1girl, solo, long brown hair, rabbit ears, yellow eyes, red coat, cream knit scarf, dark pleated skirt, black tights, crouching, holding ginkgo leaf, seaside promenade, autumn, warm sunlight |
| 086 | `captions/p04_152158438_by_永世离香.txt` | yslx_style, 1girl, solo, long purple hair, light blue coat, cream knit scarf, white tights, sitting on bench, holding plush rabbit, seaside promenade, autumn leaves, daylight |
| 062 | `captions/p01_151891635_by_永世离香.txt` | yslx_style, 1girl, solo, long brown hair, pink eyes, cream lace top, knit cardigan, white shorts, knee-high socks, kneeling on fluffy rug, pointing forward, fireplace, lamp, window, indoor, warm light |
| 110 | `captions/p08_151809312_by_永世离香.txt` | yslx_style, 1girl, solo, long white hair, white animal ears, lavender eyes, white off-shoulder dress, lace veil, white lace gloves, standing, cherry blossoms, spring, pale pink light |
| 085 | `captions/p04_151891635_by_永世离香.txt` | yslx_style, 1girl, solo, long white hair, pointed ears, profile, cream fur coat, grey lace top, pale blue scarf, leaning on railing, sea, overcast sky, cool daylight |
| 075 | `captions/p03_151809312_by_永世离香.txt` | yslx_style, 1girl, solo, white hair, twin tails, braids, blue eyes, black glossy top, purple and black jacket, hair ornaments, blue circular ornament, hand on zipper, outdoor, railing, sea, bright daylight |
| 069 | `captions/p02_151891635_by_永世离香.txt` | yslx_style, 1girl, solo, long white hair, closed eyes, dark red velvet kimono, gold embroidery, hair ornament, kneeling, playing bamboo flute, round window, wooden interior, warm light |
| 068 | `captions/p02_151854809_by_永世离香.txt` | yslx_style, 1girl, solo, long blonde hair, high ponytail, golden eyes, black turtleneck, burgundy coat, brown pleated skirt, holding plush toy, shop interior, wooden shelves, gift boxes, glass globe, warm light |
| 059 | `captions/p01_151769840_by_永世离香.txt` | yslx_style, 1girl, solo, long white hair, purple eyes, cream puff-sleeve dress, white rose hair ornament, holding brass watering can, sunflower garden, flowers, warm golden backlight |

- Caption 数量：20；图片数量：20；一一对应：**True**。
- 禁用词检查（cinematic / detailed eyes / beautiful rendering / semi-impasto / delicate lineart / masterpiece / impasto / lineart / watermark / signature）：**全部通过，未出现**。
- 所有 Caption 以 `yslx_style,` 开头；每个 Caption 均与对应图片视觉内容核对，无虚构内容。

## 6. 数据集完整性检查

| 检查项 | 结果 |
|---|---|
| 图片数量 | 20 / 20 → PASS |
| Caption 数量 | 20 / 20 → PASS |
| 每张图片有且仅有一个对应 Caption | PASS |
| 所有处理后图片可正常解码 | PASS |
| 所有图片为 1024×1024 RGB PNG | PASS |
| 源文件 SHA-256 与筛选元数据一致 | PASS |
| 处理前后文件名冲突 | 0（20 个唯一文件名） |
| 源文件完全重复 | NO |
| 源文件 dHash 最近邻距离（64-bit） | 17（最近邻 ['066', '120']） |
| 所有原图可见水印 | NONE_VISIBLE (20/20) |
| 原始文件处理后未修改 | PASS（SHA、大小、mtime 三者一致） |
| 处理后图片 sha256 唯一性 | PASS |

说明：dHash 为灰度 8×8 感知哈希，64 位；距离越低越相似，本次未发现 ≤10 的近重复配对。

## 7. 异常与未解决问题

1. **逐图多宽高比分桶未实现**：当前 App 强制 `bucketMode:false`，未接入 ComfyUI `ResolutionBucket`。本次采用单一 1024×1024 统一桶作为兼容策略，保留了完整画面（无裁切/拉伸），但 portrait/landscape 图片包含白色 padding；这是已知限制，不是多桶支持。
2. 原始图片均为 RGBA，alpha 接近不透明但存在少量非不透明像素；已展平到白底，背景透明异常不会进入训练副本。
3. 未发现重复图片、解码异常、尺寸异常、文件名冲突或可见水印。
4. 未启动训练/推理，因此没有验证 1024×1024 在 8GB GPU 上的训练显存；训练授权与参数由下一阶段单独确认。
5. 所有 20 张图片的授权依据是本次用户明确授权的**个人本地纯画风训练、预处理、Caption、本地保存和本地 ComfyUI 推理**；不包含公开发布、转售、素材再分发和商业使用。原始筛选元数据的 `permission_status=UNVERIFIED` 仍保留为历史字段，不被改写。

## 8. 原始文件未修改证据

- 处理前：20 张原图 SHA-256 与筛选结果 JSON 逐项比较，全部一致；处理后：再次计算 SHA-256、文件大小、mtime，与处理前完全相同。
- 未对原始图库执行写入、移动、重命名、删除或复制目标覆盖；只读取原图，并将处理结果写入独立数据集目录。
- 原始图库路径：`D:\Pixiv 画师「永世离香」（ID：30533471）`
- 独立的处理后目录：`D:\AI-Development\Projects\CaptainAIHub\artifacts\ai-lora-studio\datasets\yslx-style-v1`

## 9. 实际写入文件清单

- 图片目录 `images/`：20 个 PNG（见下表）。
- Caption 目录 `captions/`：20 个 `.txt`（与图片同名）。
- `manifest.json`：D:\AI-Development\Projects\CaptainAIHub\artifacts\ai-lora-studio\datasets\yslx-style-v1\manifest.json（SHA-256 `00BDCBA6F951CC2F98A57598D9A3477625FE9762CF078A62C940907F0F7AAFE3`，42,845 B）
- `dataset-report.md`：本报告的数据集目录副本
- 审计报告：`C:\Users\LH183\OneDrive\文档\deepseek-harness\default-workspace\CAH-AILS-STYLE-DATASET-V1-PREPARATION-REPORT-001.md`

图片文件名清单：
- `images/p02_151591761_by_永世离香.png`
- `images/p01_151591761_by_永世离香.png`
- `images/p01_152158438_by_永世离香.png`
- `images/p03_151591761_by_永世离香.png`
- `images/p06_151809312_by_永世离香.png`
- `images/p04_151591761_by_永世离香.png`
- `images/p08_151854809_by_永世离香.png`
- `images/p06_151891635_by_永世离香.png`
- `images/p10_151891635_by_永世离香.png`
- `images/p04_151809312_by_永世离香.png`
- `images/p05_151854809_by_永世离香.png`
- `images/p05_152158438_by_永世离香.png`
- `images/p04_152158438_by_永世离香.png`
- `images/p01_151891635_by_永世离香.png`
- `images/p08_151809312_by_永世离香.png`
- `images/p04_151891635_by_永世离香.png`
- `images/p03_151809312_by_永世离香.png`
- `images/p02_151891635_by_永世离香.png`
- `images/p02_151854809_by_永世离香.png`
- `images/p01_151769840_by_永世离香.png`

Caption 文件名清单：
- `captions/p02_151591761_by_永世离香.txt`
- `captions/p01_151591761_by_永世离香.txt`
- `captions/p01_152158438_by_永世离香.txt`
- `captions/p03_151591761_by_永世离香.txt`
- `captions/p06_151809312_by_永世离香.txt`
- `captions/p04_151591761_by_永世离香.txt`
- `captions/p08_151854809_by_永世离香.txt`
- `captions/p06_151891635_by_永世离香.txt`
- `captions/p10_151891635_by_永世离香.txt`
- `captions/p04_151809312_by_永世离香.txt`
- `captions/p05_151854809_by_永世离香.txt`
- `captions/p05_152158438_by_永世离香.txt`
- `captions/p04_152158438_by_永世离香.txt`
- `captions/p01_151891635_by_永世离香.txt`
- `captions/p08_151809312_by_永世离香.txt`
- `captions/p04_151891635_by_永世离香.txt`
- `captions/p03_151809312_by_永世离香.txt`
- `captions/p02_151891635_by_永世离香.txt`
- `captions/p02_151854809_by_永世离香.txt`
- `captions/p01_151769840_by_永世离香.txt`

## 10. 声明

- 本次未启动 LoRA 训练，未启动 ComfyUI 推理，未生成或登记 LoRA 权重。
- 未修改 Captain AI Hub 源代码、训练配置、SQLite 数据库、用户设置、Git 分支/提交/标签，未安装或升级依赖。
- 未修改、删除或覆盖原始图库；未覆盖任何既有数据集。
- 预处理和 Caption 仅为个人本地纯画风 LoRA 训练准备，不构成公开或商业使用许可。
- 最终状态：**PREPARATION_COMPLETED_WITH_NOTES**；等待用户审阅及下一阶段单独授权。
