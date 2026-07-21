# Neowow Skill vs LibTV 包（lingyang）

| 维度 | `aigc-novel-to-film-kit` | `neowow-manju-pipeline` |
|:-----|:-------------------------|:------------------------|
| 目标平台 | LibTV / 可灵单点生成 | [Neowow](https://neowow.cn/home) 无限画布 |
| 产品叙事 | 单集纪实/短片方案 | 漫剧全链路：剧本→资产→分镜→合成 |
| 核心操作文件 | `09_LibTV一镜一卡` | `07_画布一镜一卡` |
| 项目内 `07` 含义 | **制作时间线**（勿覆盖） | **画布一镜一卡**（宜放子目录防重名） |
| 一致性 | 垫图 cref + STYLE LOCK | 资产 ID + STYLE_LOCK_V1 + 口型图 |
| 场景查找 | `08` 用 **SCENE_xxx** 标题 + 文首对照表 | `03`/`07` 同 ID，禁止字母错位 |
| 何时用哪个 | 用户说 LibTV / 一镜一卡抽卡 | 用户说 Neowow / 漫剧 / 画布 / WowTV / 方案 B |

## 方案 B（同故事双开 · 推荐）

```
lingyang/
  09_LibTV一镜一卡_直接复制.md     ← LibTV
  08_…（SCENE_xxx 与画布一致）
  neowow-manju-pipeline/
    07_画布一镜一卡.md             ← Neowow
    00_09与07分工.md
```

- 故事、对白、STYLE 锁同源  
- 定稿图可共用 `img/renwu/`，上传画布按 `CHAR_`/`SCENE_` 命名  
- **禁止**混用操作习惯（09 当画布资产流 / 07 当 LibTV 抽卡）

## 场景 ID 错位教训（禁止再犯）

用户曾无法把 `08` 对上 `07`：旧 08「场景 B=岩缝」与 Neowow「SCENE_草坡_B」字母冲突。  
**正确做法：** 全文只认 `SCENE_岩缝_C` 这类完整 ID；08/03/07 文首对照表必须同表。

## Neowow 首页能力摘要

- 短片全链路：剧本创作 / 美术设计 / 分镜设计 / 短片合成  
- 原子能力：短片 Agent、图片、视频、音频  
- 展示：WowTV  
- 生态：技能商城、画布智能体、Seedance / Seedream 等  
