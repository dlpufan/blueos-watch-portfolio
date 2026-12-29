# BlueOS 手表应用与表盘作品集（vivo WATCH / GT 系列）

本仓库为面向 **vivo / iQOO BlueOS 蓝河操作系统** 的独立开发作品展示集，展示已完成并在 **vivo WATCH 5 真机** 实测运行的手表游戏与原创表盘效果图、实机实拍与演示视频。

> 注：为保护作品版权，成品 `.rpk` 安装包仅通过轻腕社区 / OrbitV 等正规平台分发，本仓库仅公开展示预览图、实机实拍与演示视频。

---

## 一、BlueOS 腕上游戏作品

### 1. 《异形工厂》手表版（Shapez Watch）

针对手表极低 JS 算力（JerryScript）与 BlueOS Canvas 渲染特性重写的自动化流水线建造游戏：支持矿机开采、拐弯传送带自动衔接、切割机/旋转器/染色机/堆叠机全套产线加工、多关渐进解锁与新手引导，已完成圆屏与 GT 方屏适配。

* **完整实机演示视频**：[`shapez_demo_watch5.mp4`](./games/shapez/shapez_demo_watch5.mp4)（1280×720，vivo WATCH 5 真机实拍操作录屏）

| 真机演示动图 | 实机运行画面 1 | 实机运行画面 2 | 实机运行画面 3 |
| :---: | :---: | :---: | :---: |
| <img src="./previews/shapez/shapez_demo.gif" width="180" /> | <img src="./previews/shapez/shapez_frame_1.jpg" width="180" /> | <img src="./previews/shapez/shapez_frame_2.jpg" width="180" /> | <img src="./previews/shapez/shapez_frame_3.jpg" width="180" /> |

---

### 2. 其他已完成腕上游戏

| 游戏名称 | 核心玩法与手表端优化亮点 | 适配机型 |
| :--- | :--- | :--- |
| **《幸运房东》手表版** | 肉鸽构筑老虎机，含 90 种像素图标、逐级连携倍率结算、可选跳过结算与防抬手误触交互 | vivo 圆屏 & GT 方屏 |
| **《陷阵之志》手表版** | 回合制机甲战棋，含 3 支机甲小队、推撞/地形/敌人意图预告与剧情引导，纯三层 Canvas 零 DOM 架构 | vivo 圆屏 & GT 方屏 |
| **《背包乱斗》手表版** | 6×5 离散背包整理 + 53 件装备与 17 条相邻合成配方 + 全自动体力/护盾/剧毒/粘粘战斗，10 胜通关与无尽模式 | vivo 圆屏 & GT 方屏 |
| **《腕上金铲铲》手表版** | 24 位经典英雄、14 个羁绊、3 合 1 自动升星、散件自动合成装、9 种海克斯强化与 4×4 实时自动对战 | vivo 圆屏 & GT 方屏 |

---

## 二、vivo BlueOS 原创表盘作品

以下表盘均采用原创视觉设计与低功耗分层绘制，支持 **466×466 圆屏（WATCH 3/5/6）与 GT 方屏（390×450）** 双形态适配：

### 1. FLUX_TIDE · 色潮切割
极简高对比大字排版，以流体色块直观呈现电量液面，醒目且易读。

| vivo WATCH 5 真机实拍 | 多主题设计效果图 |
| :---: | :---: |
| <img src="./previews/real/flux_tide_real.jpg" width="220" /> | <img src="./previews/renders/flux_tide_showcase.png" width="460" /> |

---

### 2. INK_BLAST · 涂鸦墨潮
霓虹撞色街头涂鸦风格，同步显示日期、步数与心率数据，已完成圆屏与 GT 方屏双版本。

| vivo WATCH 5 真机实拍 | 圆屏效果图 | GT 方屏效果图 |
| :---: | :---: | :---: |
| <img src="./previews/real/ink_blast_real.jpg" width="220" /> | <img src="./previews/renders/ink_blast_round.png" width="220" /> | <img src="./previews/renders/ink_blast_gt.png" width="190" /> |

---

### 3. PIXEL_QUEST · 像素大冒险
复古 FC 像素风冒险主题，融合昼夜星空、像素主角/宝箱场景与步数/心率/电量条，已完成圆屏与 GT 方屏双版本。

| vivo WATCH 5 真机实拍 | 圆屏效果图 | GT 方屏效果图 |
| :---: | :---: | :---: |
| <img src="./previews/real/pixel_quest_real.jpg" width="220" /> | <img src="./previews/renders/pixel_quest_round.png" width="220" /> | <img src="./previews/renders/pixel_quest_gt.png" width="190" /> |

---

### 4. SOLSTICE · 日月弧光
天文意境表盘，实时展示当前月相与百分比、日出/日落时间与日月轨迹曲线。

| vivo WATCH 5 真机实拍 | 全时段设计效果图 |
| :---: | :---: |
| <img src="./previews/real/solstice_real.jpg" width="220" /> | <img src="./previews/renders/solstice_showcase.png" width="460" /> |

---

### 5. MERIDIAN · 环界时刻
包豪斯现代几何风格表盘，提供多款高质感配色方案。

<img src="./previews/renders/meridian_showcase.png" width="520" />

---

## 三、开发方向

* **擅长领域**：vivo BlueOS 快应用游戏开发与低算力深度优化、多形态手表表盘设计与圆屏/方屏双端适配。
* **后续规划**：持续在轻腕社区发布适配 vivo 全系机型的精品腕上策略/肉鸽游戏与原创表盘。
