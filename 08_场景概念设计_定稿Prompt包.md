# 场景概念设计定稿 · Prompt 包

> 说明：人物定稿完成后使用本文件。先锁 **环境底板**（空场景/弱主体），再出 **分镜首帧**（人物参考 + 场景合图），最后进入图生视频。  
> 适配工具：Midjourney V6 / 即梦 / 可灵文生图 / **Neowow 文生图**。  
> 色彩基准见 `04_视觉风格_色彩调色板_参考板.md`。  
> Neowow 日常卡见：`neowow-manju-pipeline/07_画布一镜一卡.md`。

---

## ★ 对照表（07 资产 ID ↔ 本文件 ↔ 镜号）

> **只认左边 `SCENE_xxx`。** 右边「旧字母」是本文件早期写法，**不要**拿旧字母去对 07。

| Neowow / 07 资产 ID | 本文件章节标题 | 旧字母（弃用对照） | 用途镜 | 定稿文件名建议 |
|:--------------------|:---------------|:-------------------|:-------|:---------------|
| `SCENE_高原_A` | 高原大远景 | 旧 A | 1, 12, 23 | scene_plateau_A.png |
| `SCENE_草坡_B` | 草甸横移坡 | （新增，旧版没有） | 2, 3 | scene_meadow_B.png |
| `SCENE_岩缝_C` | 陡峭岩缝 | **旧 B**（最易搞混） | 4, 5, 15, 16, 18 | scene_crevice_C.png |
| `SCENE_乱石_D` | 乱石岗埋伏 | **旧 E** | 7, 8 | scene_rubble_D.png |
| `SCENE_绝壁POV_E` | 绝壁垂直 POV | **旧 C** | 13 | scene_cliff_pov_E.png |
| `SCENE_奔逃_F` | 追逐廊道/奔逃全景 | 旧 F | 9, 10, 11, 14（12可兼用） | scene_flee_F.png |
| `SCENE_石径_G` | 巡山石径 | **旧 D** | 19–22 | scene_trail_G.png |
| `SCENE_空谷_H` | 烟尘散尽山谷 | 旧 G | 17（可选） | scene_valley_H.png |

**一眼看懂的错位：**

```
07 的 C（岩缝）  =  本文件里以前叫「场景 B」
07 的 E（POV）   =  本文件里以前叫「场景 C」
07 的 D（乱石）  =  本文件里以前叫「场景 E」
07 的 G（石径）  =  本文件里以前叫「场景 D」
07 的 F（奔逃）  =  本文件「场景 F」← 这个字母碰巧一致
```

生成后上传 Neowow：**文件名用上表，资产名填 `SCENE_xxx`。**

---

## ⚙️ 通用参数设置

```
横屏主片：  --ar 16:9
竖屏引流：  --ar 9:16   （镜13 POV、抖音版优先）
风格：      --style raw --v 6.1 --s 50
质感关键词（每镜可追加）：
  Ultra-realistic Tibetan plateau landscape, National Geographic documentary,
  harsh high-altitude sunlight, dramatic clouds, rough granite texture,
  desaturated natural color grading, 8K, photorealistic
```

### 三幕调色后缀（复制到 Prompt 末尾）

```
第一幕（悠闲）：
  warm desaturated earthy browns and muted greens, soft golden sunlight, slight teal shadows

第二幕（紧张）：
  cold high contrast, desaturated cool blues, deep indigo shadows, dust in harsh light

第三幕（希望）：
  warm golden hour rim light, soft amber highlights, gentle blue sky, hopeful atmosphere
```

---

## 一、场景底板（按 07 资产 ID 定稿）

> 原则：**先出几乎没有动物的空场景**，或只放远景极小剪影。定稿后作为后续分镜的 `--sref` / 垫图 / 环境参考。  
> 优先顺序：`SCENE_绝壁POV_E` → `SCENE_岩缝_C` → `SCENE_高原_A` → `SCENE_奔逃_F` → 其余。

### 🏔 `SCENE_高原_A` · 高原大远景（开场 / 群羊 / 结尾）

**07 ID：** `SCENE_高原_A`｜**旧称：** 场景 A  
**用途：** 镜 1、12、23  
**情绪：** 辽阔、史诗、地理建立

#### 空场景版（推荐先出）
```
Ultra-wide aerial view of Tibetan plateau, bare granite cliffs meeting alpine meadow,
dramatic sunlight breaking through thick clouds with god rays,
distant snow mountain range on horizon, sparse highland grass,
no animals, empty majestic landscape, National Geographic style,
warm desaturated earthy tones, 8K photorealistic --ar 16:9 --style raw --v 6.1 --s 50
```

#### 弱主体版（可选，验证羊群尺度）
```
Same Tibetan plateau wide landscape, tiny silhouettes of blue sheep herd
scattered like dots on distant slope, scale emphasizing vastness,
aerial documentary photography, warm desaturated natural grading --ar 16:9 --style raw --v 6.1 --s 50
```

#### 环境特征锁定
```
- 地貌：裸岩峭壁 + 高山草甸衔接，远景雪山
- 光：云缝光柱（god rays），高原强对比
- 色：裸岩灰褐 #8B7D6B + 高原土黄 #C4A882 + 雪山灰蓝 #A3B5C7
- 禁止：过度青绿、糖果色天空、城市/电线杆等现代物
```

---

### 🌿 `SCENE_草坡_B` · 草甸横移坡（日常 / 幼羊）

**07 ID：** `SCENE_草坡_B`｜**旧称：** （本文件原先缺失，现补）  
**用途：** 镜 2、3  
**情绪：** 悠闲、生活感、第一幕暖调

#### 空场景版（推荐先出）
```
Gentle alpine meadow slope on Tibetan plateau, sparse highland grass and pale granite outcrops,
snow mountains soft in distant background, warm desaturated natural daylight,
empty grazing ground no clear animals, documentary still,
soft golden sun slight teal shadows, 8K photorealistic --ar 16:9 --style raw --v 6.1 --s 50
```

#### 弱主体版（可选）
```
Same Tibetan meadow slope, tiny distant blue sheep silhouettes like dots only,
side-tracking composition space in foreground for herd later,
warm Act1 grading, National Geographic --ar 16:9 --style raw --v 6.1 --s 50
```

#### 环境特征锁定
```
- 地貌：缓坡草甸 + 碎岩，远景雪山，勿做成绝壁
- 光：第一幕暖金软光
- 色：高原土黄 #C4A882 + 苔藓灰绿 #6B7D5C
- 禁止：垂直悬崖感、冷蓝第二幕调、城市物
```

---

### 🪨 `SCENE_岩缝_C` · 陡峭岩缝（分娩 / 遗落 / 寂静）

**07 ID：** `SCENE_岩缝_C`｜**旧称：** 场景 B（易混！）  
**用途：** 镜 4–5、15–18  
**情绪：** 狭窄、脆弱、压迫

#### 空场景版
```
Narrow rocky crevice on Tibetan cliff face, coarse pale granite texture,
patches of lichen and moss, harsh high-altitude sunlight with deep shadows,
tight enclosed space, no animals, documentary still,
cold-leaning desaturated rock tones, ultra detailed stone surface, 8K --ar 16:9 --style raw --v 6.1 --s 50
```

#### 小羊角落版（给镜15垫底，可不放羊先锁构图）
```
Low angle into a shadowed rock corner on Tibetan cliff,
narrow mossy crevice floor with gravel, claustrophobic framing,
cold blue shadows, one soft rim of daylight from above,
empty space reserved for a newborn lamb, National Geographic --ar 16:9 --style raw --v 6.1 --s 50
```

#### 环境特征锁定
```
- 空间：窄岩缝 / 岩角，前景碎石，背景虚化岩壁
- 光：硬光 + 大面积冷阴影（第二幕偏冷）
- 色：花岗岩浅灰 + 阴影冷蓝 #4A5B6F
- 禁止：开阔大草原感、干净光滑假石头
```

---

### 📉 `SCENE_绝壁POV_E` · 绝壁垂直面（POV 下山 · 镜13 核心）

**07 ID：** `SCENE_绝壁POV_E`｜**旧称：** 场景 C（易混！）  
**用途：** 镜 13（及引流短视频）  
**情绪：** 眩晕、极限、贴壁

#### 空场景版（垂直岩壁 + 深谷）
```
Near-vertical pale granite cliff face looking straight DOWN,
dizzying drop into deep valley far below, patches of snow on rock,
clear blue sky at top edge of frame, GoPro wide-angle distortion,
empty cliff, vertigo-inducing height, ultra realistic, 8K --ar 9:16 --style raw --v 6.1 --s 50
```

#### POV 构图占位版（预留后脑/角的前景区）
```
First-person over-the-shoulder composition on near-vertical Tibetan cliff,
upper third of frame kept as soft blurred foreground space for animal head/horns,
lower two-thirds show steep descending rock and abyss,
snow patches, harsh sunlight, GoPro helmet-cam look, 9:16 --ar 9:16 --style raw --v 6.1 --s 50
```

#### 环境特征锁定
```
- 角度：近乎 90° 垂直向下看，脚下必须是「深」
- 比例：竖屏 9:16 优先；横屏版另出一张 16:9
- 细节：雪斑、碎石棱角、轻微广角畸变（GoPro感）
- 禁止：平缓山坡、平视远山、城市天际线
```

---

### 🛤 `SCENE_石径_G` · 巡山石径（牧民 / 抱崽下山）

**07 ID：** `SCENE_石径_G`｜**旧称：** 场景 D（易混！）  
**用途：** 镜 19–22  
**情绪：** 温暖、命运转折、人间感

#### 空场景版
```
Rocky mountain footpath on Tibetan plateau, weathered stone trail between boulders,
soft warm afternoon light, distant snow peaks softly lit,
gentle atmosphere after danger, empty path, documentary photography,
warm golden hour grading, hopeful mood, 8K --ar 16:9 --style raw --v 6.1 --s 50
```

#### 牧民入画占位版
```
Same Tibetan rocky trail in warm afternoon light,
medium shot framing with space in center for a herder figure,
soft amber rim light, desaturated warm earth tones,
National Geographic human interest landscape --ar 16:9 --style raw --v 6.1 --s 50
```

#### 环境特征锁定
```
- 光：第三幕暖金 #D4A55A，阴影柔和
- 道具暗示：碎石小径、远处草甸/雪山，可有极淡炊烟远景（可选）
- 禁止：现代公路、水泥、鲜艳广告色
```

---

## 二、补充场景（按需出）

### `SCENE_乱石_D` · 乱石岗埋伏点（狼群）

**07 ID：** `SCENE_乱石_D`｜**旧称：** 场景 E  
**用途：** 镜 7–8  
```
Rocky rubble field on Tibetan steppe, low hiding angle behind jagged stones,
tall dry grass and gravel foreground, harsh side light, cold tense atmosphere,
empty ambush position, camouflage-friendly grey-brown rocks, documentary --ar 16:9 --style raw --v 6.1 --s 50
```

### `SCENE_奔逃_F` · 追逐廊道 / 奔逃绝壁全景

**07 ID：** `SCENE_奔逃_F`｜**旧称：** 场景 F（字母碰巧一致）  
**用途：** 镜 9、10、11、14；镜 12 可与 `SCENE_高原_A` 兼用  
**情绪：** 冷、窄、尘土、被追着跑的「路」

#### 空场景版（推荐 · 给 9/10/11/14 垫图）
```
Steep cliff corridor on Tibetan plateau, narrow rocky chase ledge along granite and scree,
dust clouds rising from empty rocky slopes suggesting stampede paths,
no animals or only tiny distant dots, cold high contrast,
desaturated cool blues and indigo shadows, harsh high-altitude sunlight,
side-tracking composition space, epic documentary scale,
narrow cliff ledge corridor not wide open meadow --ar 16:9 --style raw --v 6.1 --s 50
```

#### 航拍全景版（可选 · 给镜12）
```
Aerial view of steep cliff corridors on Tibetan plateau,
dust clouds rising from empty rocky slopes suggesting stampede paths,
cold high contrast grading, chaotic energy without clear animals yet,
epic documentary scale --ar 16:9 --style raw --v 6.1 --s 50
```

#### 环境特征锁定
```
- 比 SCENE_高原_A：更窄、更碎、更冷、更像廊道/岩脊
- 禁止：开阔暖调草甸、清晰大群羊（羊留给视频节点）
```

### `SCENE_空谷_H` · 烟尘散尽山谷

**07 ID：** `SCENE_空谷_H`（可选）｜**旧称：** 场景 G  
**用途：** 镜 17–18（也可用 `SCENE_高原_A` 冷调版代替）  
```
Wide valley after chaos, settling dust in cold air, sparse silence,
rocky slopes and empty trail of disturbed gravel,
desaturated cool tones, lonely wind-swept atmosphere, documentary still --ar 16:9 --style raw --v 6.1 --s 50
```

---

## 三、优先分镜首帧（人物 + 场景合图）

> 底板定稿后，用 **场景定稿图做垫图/sref**，再叠 **人物定稿 --cref**。  
> 下列 4 镜优先，够你开第一轮图生视频。

### 首帧 · 镜1 开场大景
```
Aerial drone push-in over Tibetan plateau, bare cliffs and alpine meadow,
thousands of tiny Himalayan blue sheep scattered on slope like stars,
sunlight through clouds, epic establishing shot,
keep environment consistent with SCENE_高原_A reference,
National Geographic, 8K --ar 16:9 --style raw --v 6.1 --s 50
```

### 首帧 · 镜13 POV 下山（最优先）
```
Over-the-shoulder POV from behind a Himalayan blue sheep on near-vertical cliff,
back of head and thick curved horns filling upper foreground,
hooves on pale granite edge, snow patches, dizzying valley below,
GoPro helmet-cam, match SCENE_绝壁POV_E environment,
ultra realistic wildlife, harsh sunlight, 8K --ar 9:16 --style raw --v 6.1 --s 50
```
合图参数建议：
```
--cref [岩羊定稿URL] --cw 60
--sref [SCENE_绝壁POV_E 定稿URL] --sw 40
```

### 首帧 · 镜15 岩缝小羊
```
Newborn Himalayan blue sheep lamb curled in mossy rock crevice,
wet fragile fur, huge dark eyes, cold blue shadows,
environment locked to SCENE_岩缝_C, shallow depth of field,
vulnerable mood, National Geographic macro, 8K --ar 16:9 --style raw --v 6.1 --s 50
```
```
--cref [小羊定稿URL] --cw 80
--sref [SCENE_岩缝_C 定稿URL] --sw 50
```

### 首帧 · 镜21 牧民抱起
```
Tibetan herder in maroon chuba gently holding newborn blue sheep lamb,
warm afternoon light on rocky trail, soft golden rim light,
environment locked to SCENE_石径_G, compassionate documentary portrait,
8K --ar 16:9 --style raw --v 6.1 --s 50
```
```
--cref [牧民定稿URL] --cw 70
--cref [小羊定稿URL] --cw 50
--sref [SCENE_石径_G 定稿URL] --sw 40
```

---

## 四、场景定稿流程

```
Step 1  优先出空场景各 3–5 张并定稿（按 07 ID 命名）：
        SCENE_绝壁POV_E → SCENE_岩缝_C → SCENE_高原_A → SCENE_奔逃_F
Step 2  补 SCENE_草坡_B / SCENE_乱石_D / SCENE_石径_G / SCENE_空谷_H
Step 3  用定稿做 --sref / 垫图，出优先首帧：镜13 → 镜15 → 镜1 → 镜21
Step 4  首帧满意后再进 Neowow/可灵/即梦「图生视频」
Step 5  建文件夹归档（与 07 资产 ID 一致）：
        /scenes/SCENE_高原_A/
        /scenes/SCENE_草坡_B/
        /scenes/SCENE_岩缝_C/
        /scenes/SCENE_乱石_D/
        /scenes/SCENE_绝壁POV_E/
        /scenes/SCENE_奔逃_F/
        /scenes/SCENE_石径_G/
        /keyframes/shot_01|13|15|21/
```

### 一致性口诀

```
同一幕 = 同一套 SCENE_xxx 底板 + 同一调色后缀
有动物的镜头 = 场景 sref（环境稳）+ 人物 cref（长相稳）
镜13 = 先竖屏 9:16 出爽感，再补横屏 16:9 进主片
查 Prompt：打开 08 文首对照表 → 找 SCENE_xxx → 复制该节空场景版
```

### 验收标准（定稿才算过）

| 资产 ID | 过关条件 |
|:--------|:---------|
| `SCENE_高原_A` | 一眼认出青藏高原；有云缝光；无现代物 |
| `SCENE_草坡_B` | 缓坡草甸+远山；暖调；不是绝壁 |
| `SCENE_岩缝_C` | 岩缝狭窄、石材质感粗；阴影够冷 |
| `SCENE_乱石_D` | 低机位乱石；适合狼埋伏 |
| `SCENE_绝壁POV_E` | 垂直向下眩晕；脚下是深谷；适合贴后脑构图 |
| `SCENE_奔逃_F` | 窄廊道/碎石坡+尘土；冷调；几乎无羊 |
| `SCENE_石径_G` | 暖光石径；适合牧民中景站位 |

---

## 五、与人物定稿的衔接

| 顺序 | 产出 | 文件 |
|:----:|:-----|:-----|
| 1 | 角色定稿图 | `05_角色概念设计_定稿Prompt包.md` |
| 2 | 场景底板定稿 | **本文件** |
| 3 | 分镜首帧 | 本文件 · 第三节 |
| 4 | 运镜/图生视频词 | `06_镜头运动参数_转场设计_技术规格.md` |
| 5 | 文字分镜 | `分镜脚本_人物Prompt_补充清单.md` |

---

*对应项目：《羊王者之路-高原岩》· 场景定稿包*
