# Neowow 平台分析 → Skill 说明（已按方案 B 完善）

> 分析来源：[neowow.cn/home](https://neowow.cn/home)  
> Skill：`neowow-manju-pipeline`  
> 同步目录：`~/.cursor/skills/neowow-manju-pipeline/` 与本文件夹

---

## 一、产品是什么

**Neowow（牛渥）** = AI 漫剧/短片超创工作站：无限画布 + 官方四步（剧本→美术资产→分镜→合成）。

与 `lingyang` 的 LibTV「09 一镜一卡」是**两条产线**；同故事用 **方案 B** 并行。

---

## 二、本轮已写入 Skill 的要点

| 要点 | 说明 |
|:-----|:-----|
| 方案 B | 保留 `09`；画布卡放 `neowow-manju-pipeline/07_…`，避开制作时间线 `07` |
| STYLE_LOCK_V1 | 全片唯一；完整粘贴末尾必含 |
| 对白进 07 | 禁止「对白去看分镜」 |
| CHAR_/SCENE_ | 资产 ID 强制；口型 `_mouth` |
| 08 对照表 | 只认 SCENE_xxx，修复旧字母错位 |
| 空场景规则 | 先无动物底板再合角色出视频 |

---

## 三、怎么用

```
用 neowow-manju-pipeline skill，按 Neowow 流程 / 方案 B，
根据现有羊王者之路（或新小说）生成/更新画布方案。
```

日常只打开：**`07_画布一镜一卡.md`**

LibTV 仍打开：**`../09_LibTV一镜一卡_直接复制.md`**

---

## 四、文件位置

```
e:\Desktop\aigc创作\lingyang\neowow-manju-pipeline\
├── SKILL.md                 ← 主 Skill（已完善）
├── templates.md
├── vs-lingyang.md
├── NEOWOW_SKILL说明.md
├── 00_09与07分工.md
└── 07_画布一镜一卡.md        ← 日常入口

e:\Desktop\aigc创作\lingyang\SKILL.md   ← aigc-novel-to-film-kit（已交叉引用方案 B）
```

个人目录：`C:\Users\GX\.cursor\skills\neowow-manju-pipeline\`  
与：`C:\Users\GX\.cursor\skills\aigc-novel-to-film-kit\`
