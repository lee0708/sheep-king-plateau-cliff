# 音频设计完整方案

---

## 一、背景音乐（BGM）分段设计

### 三段式配乐结构

```
┌─────────────┬─────────────────┬──────────────────┬─────────────────┐
│   段落       │   第一幕         │   第二幕          │   第三幕          │
│             │   (0-30s)        │   (31-90s)       │   (91-120s)      │
├─────────────┼─────────────────┼──────────────────┼─────────────────┤
│   情绪       │ 悠闲·暗涌        │ 紧张·激烈·悲情    │ 温柔·希望·辽阔    │
│   节奏       │ 慢板 ♩=60       │ 快板 ♩=140-160   │ 中板 ♩=80→渐慢   │
│   调式       │ G大调            │ D小调             │ A大调            │
│   乐器       │ 弦乐群+木管       │ 铜管+打击乐+弦乐   │ 弦乐+钢琴+人声    │
│   藏族元素   │ 鹰笛（远端点缀）  │ 藏鼓（低频节奏）   │ 扎念琴（温暖拨弦） │
└─────────────┴─────────────────┴──────────────────┴─────────────────┘
```

### 详细编曲方向

#### 第一幕 BGM（0-30秒）—— 「高原晨光」

```
风格：      氛围铺底 + 点缀旋律
乐器：      大提琴/中提琴群（长音铺底）+ 木管（短促点缀）
节奏：      无明显节拍，自由流动
音色：      温暖但略疏离
藏族元素：   远端鹰笛若隐若现（1-2个长音）
动态：      pp（很弱）→ mp（中弱）→ 第25秒起渐强暗示危机
AI工具生成关键词：
  "Ambient orchestral, slow string pads, distant Tibetan flute, 
   peaceful alpine meadow atmosphere, subtle tension building underneath,
   gentle but with underlying unease, cinematic quality, 60 BPM"
```

#### 第二幕 BGM（31-90秒）—— 「狼袭·奔逃」

```
风格：      紧张激烈 + 惊险追逐
乐器：      铜管群（刺耳短促）+ 低音提琴拨奏（心跳感）+ 小军鼓滚奏
节奏：      急促，♩=140-160，不规则重音
音色：      冷厉、有攻击性
藏族元素：   藏鼓（大尺寸，低频敲击，如同心跳）
分段情绪：
  31-38s：  爆发段——铜管强奏（sfz）+ 鼓击
  38-58s：  追逐段——弦乐急速弓奏 + 持续鼓点
  58-70s：  小羊段落——音乐突然抽空，只剩弦乐高把位单音，孤单感
  70-82s：  母羊回望——弦乐揉弦悲鸣，一段哀婉旋律
  82-90s：  过渡段——音乐渐弱，过渡到静谧
AI工具生成关键词：
  "Epic chase orchestral music, dramatic sudden爆发, fast strings staccato, 
   pounding timpani heartbeat, brass stabs, danger and urgency, 
   then sudden emotional shift to sad lonely strings, Tibetan drum percussion,
   cinematic film score, 150 BPM"
```

#### 第三幕 BGM（91-120秒）—— 「命运之手」

```
风格：      温暖感人 + 辽阔希望
乐器：      钢琴（简单和弦）+ 弦乐群（温暖铺底）+ 人声哼唱（远方感）
节奏：      缓缓流动，♩=80 → 渐慢
音色：      温暖、包容、有空间感
藏族元素：   扎念琴（ Tibetan lute）轻轻拨奏，增加地域色彩
动态：      mp（中弱）→ 渐强 → 结尾收在p（弱），余韵悠长
AI工具生成关键词：
  "Emotional uplifting orchestral, gentle piano arpeggios, 
   warm sweeping strings, soft female humming choir,
   Tibetan folk instrument plucking, hopeful and touching,
   sense of destiny and new beginning, cinematic, 80 BPM,
   slow fade out with reverb tail"
```

---

## 二、音效设计完整清单（SFX List）

| 编号 | 音效 | 时间点 | 描述 | 获取建议 |
|:----:|:----|:------|:-----|:---------|
| SFX-01 | 高原风声 | 贯穿全片 | 持续的高原风，低频中有呼啸感，作为底噪 | Freesound搜索"wind plateau" |
| SFX-02 | 鹰啸 | 0-3s | 远端一声鹰啸，建立高空感 | Freesound"eagle call distant" |
| SFX-03 | 羊咀嚼声 | 5-8s | 啃食嫩草的细微声，ASMR感 | 可自行录制 |
| SFX-04 | 羊蹄踏石 | 7-11s | 岩羊蹄子在岩石上踩踏的清脆声 | Freesound"hooves on rock" |
| SFX-05 | 小羊嬉戏声 | 8-11s | 幼羊顶角打闹，轻快的叫声 | Freesound"lamb playing" |
| SFX-06 | 母羊沉重喘息 | 11-16s | 分娩中的剧烈呼吸声，痛苦 | Freesound"heavy breathing animal" |
| SFX-07 | 公羊低吼 | 16-22s | 警告性的低沉吼声，喉音 | 可用自己声音处理后变调 |
| SFX-08 | 蹄子刨地声 | 18-20s | 公羊焦躁地刨地 | Freesound"hoof scraping" |
| SFX-09 | 狼低声喉音 | 22-26s | 狼群埋伏的低沉交流音 | Freesound"wolf growl low" |
| SFX-10 | 狼啸（爆发） | 31s | **一声尖锐长嚎，全片转折点** | Freesound"wolf howl loud" |
| SFX-11 | 狼群冲锋声 | 33-38s | 多只狼奔跑的急促脚步声 | Freesound"wolf pack running" |
| SFX-12 | 头羊嘶吼 | 38-42s | 响亮急迫的羊叫声，指挥性 | 可用羊叫声加速+提调 |
| SFX-13 | 万羊奔腾 | 42-50s | 大量蹄声混合，震动感 | 多层蹄声叠加+低频增强 |
| SFX-14 | 碎石滚落 | 45-55s | 岩羊攀爬时踩落的碎石声 | Freesound"rocks falling" |
| SFX-15 | 羊跳跃落地 | 50-55s | 岩羊纵跃后四蹄落地的闷响 | 录制跳落声+混响 |
| SFX-16 | 年轻羊叫骂声 | 58-63s | 边跑边叫，又怂又凶的羊叫 | 羊叫声+变速处理 |
| SFX-17 | 新生小羊啼叫 | 63-70s | 微弱、颤抖的幼羊叫声（关键声） | Freesound"newborn lamb cry" |
| SFX-18 | 母羊悲鸣 | 70-76s | 被裹挟撤离时的回头悲鸣，**需要慢放处理** | 羊叫声+慢放+混响 |
| SFX-19 | 风沙声 | 76-82s | 狼群远去后的漫天尘土风声 | 风声+颗粒感噪音 |
| SFX-20 | 寂静 | 82-90s | 短暂的全静音/极弱环境音，情绪留白 | - |
| SFX-21 | 小羊颤抖啼叫 | 91-98s | 微弱的、断断续续的啼叫 | 同SFX-17变调 |
| SFX-22 | 牧民脚步声 | 91-98s | 在碎石上的脚步声，由远及近 | Freesound"footsteps on gravel" |
| SFX-23 | 牧民抱羊声 | 104-109s | 衣服摩擦声+轻轻抱起声 | 自行录制 |
| SFX-24 | 小羊蹭掌心声 | 106-109s | 细微的蹭动声 | 自行模拟 |
| SFX-25 | 脚步声下山 | 109-115s | 渐行渐远的脚步声 | SFX-22变调 |
| SFX-26 | 风声收尾 | 115-120s | 高原风声回归，首尾呼应 | 同SFX-01 |

### 音效处理总则

```
1. 所有音效添加高原空间混响（Convolution Reverb，选择"Large Hall"或"Mountain"预设）
2. 底噪层：高原风声全程 -18dB 作为背景
3. 关键音效（狼啸、小羊啼叫、母羊悲鸣）做突出处理
4. 音效与BGM的频段错开：BGM占中低频，音效占中高频
```

---

## 三、对白配音方案

### 角色声音分配表

| 角色 | 台词 | 音色要求 | 推荐AI音色 | 情绪标注 |
|:----:|:-----|:---------|:-----------|:---------|
| **守护公羊** | "都给我盯紧点！谁敢靠近半步，老子直接顶碎它的嘴！" | 粗犷、暴躁、低沉的成年雄性声音 | ElevenLabs: "Adam"或"Brian"，调整Stability=30%，Clarity=80% | 暴躁→威胁，语气粗粝 |
| **头羊** | "全员极速撤离！攀岩逃生，分散跑酷，别扎堆送命！" | 有领导力的中年雄性声音，中低音，果断有力 | ElevenLabs: "Domi"或"Patrick"，Stability=40% | 紧急→命令式，每个词重读 |
| **狼首领** | "时机绝佳！羊群扎堆松懈，还有待产弱羊，全员待命，等幼崽落地，直接突袭收割！" | 沙哑、缓慢、狡猾，像老谋深算的阴谋家 | ElevenLabs: "Antoni"降调，加入气声，Stability=80% | 阴狠→低声→突然上扬"收割"二字 |
| **年轻岩羊** | "这群饿鬼没完了！有本事正面硬刚，偷袭算什么能耐！" | 年轻急躁，略带喘息（边跑边说） | ElevenLabs: "Oliver"或"Josh"，加速10%+加喘息效果 | 气喘吁吁→又怂又凶 |
| **牧民** | "可怜的小家伙，乱世遗孤，我先护你长大。" | 中年男性，温暖、沧桑、从容 | ElevenLabs: "Charlie"或"Thomas"，Stability=70% | 温柔→感慨→坚定 |

### 配音制作流程

```
Step 1: 用ElevenLabs生成每个角色的干声（dry vocal）
Step 2: 在DAW中调整EQ
  - 公羊/狼首领：削减5kHz以上高频，增加80-200Hz低频，更厚重
  - 年轻羊：增加3-5kHz高频，更尖锐
  - 牧民：平坦曲线，温暖自然
Step 3: 添加环境混响（与场景匹配）
  - 野外场景：Large Hall混响，decay 2.5s
  - 近景：Small Room混响，decay 0.8s
Step 4: 对白音量 -6dB（相对于BGM和音效）
```
