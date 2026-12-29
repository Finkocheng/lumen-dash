# 光核疾走 LUMEN DASH

一款面向**手柄操作手感**打造的纯网页端二次元风格双轨节奏音游，无人物纯光核几何美学，打开浏览器插上手柄即可游玩。

* **在线试玩**：https://finkocheng.github.io/lumen-dash/

---

## 曲库与 4 档难度（v7 · 10 首完整版全曲库 + 本地任意歌曲导入）

全部内置曲目均保留 **100% 完整原曲时长**（不裁剪短版），统一响度 `-14 LUFS`（96kbps 44.1kHz 立体声 MP3），配合 **`charts.js`（40 张离线频谱采音谱面 + 逐小节连续情绪曲线 `emotionCurve` + Boss 降临高潮段）**：

| 曲目 | 分类 | 风格 | BPM | 完整时长 | 作者 / 来源 | Boss 形态 | 萌新 / 进阶 / 高手 / 大触 |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- | :---: |
| **シャイニングスター · Shining Star** | 二次元人声 | 女声代表曲 | 158 | 4:37 | [魔王魂](https://maou.audio/14_shining_star/) | 星耀歌姬 · SHINING CORE | Lv.3 / 6 / 9 / 11 |
| **Burning Heart · 烈焰之心** | 二次元人声 | 燃系人声 OP | 142 | 5:13 | [魔王魂](https://maou.audio/08_burning_heart/) | 烈焰心核 · BURNING TITAN | Lv.3 / 6 / 9 / 12 |
| **Sakuya · 樱花和风** | 萌系·和风 | 和风治愈 | 102 | 2:48 | [PeriTune](https://peritune.com/sakuya/) | 樱花机甲 · SAKUYA CORE | Lv.1 / 3 / 6 / 9 |
| **Sweet · 甜美轻快** | 萌系·和风 | 萌系流行 | 124 | 3:12 | [PeriTune](https://peritune.com/sweet/) | 糖霜棱镜 · SWEET PRISM | Lv.2 / 5 / 8 / 10 |
| **FamiPop 3 · 像素甜波** | 像素·萌系 | 8-bit 像素 | 120 | 2:14 | [甘茶の音楽工房](https://amachamusic.chagasi.com/music_famipop3.html) | 像素魔王 · FAMIPOP BIT | Lv.2 / 4 / 7 / 9 |
| **PicoPico Disco · 霓虹迪斯科** | 像素·萌系 | 复古电音 | 120 | 1:41 | [甘茶の音楽工房](https://amachamusic.chagasi.com/music_picopicodisco.html) | 霓虹迪斯科 · PICO DISCO | Lv.2 / 4 / 7 / 10 |
| **Spook · 午夜魅影** | 赛博·硬核 | 万圣哥特 | 160 | 2:13 | [PeriTune](https://peritune.com/spook/) | 午夜魅影 · SPOOK PHANTOM | Lv.3 / 6 / 8 / 11 |
| **Irregular · 赛博电音** | 赛博·硬核 | 赛博燃曲 | 165 | 6:39 | [PeriTune](https://peritune.com/irregular/) | 失控矩阵 · IRREGULAR TITAN | Lv.4 / 7 / 10 / 12 |
| **Rapid · 高速战斗** | 赛博·硬核 | 高速 DnB | 170 | 2:53 | [PeriTune](https://peritune.com/rapid/) | 超频霸主 · RAPID OVERLORD | Lv.4 / 7 / 10 / 12 |
| **Havoc · 终焉裁决** | 赛博·硬核 | 交响金属 | 118/236 | 3:43 | [PeriTune](https://peritune.com/havoc/) | 终焉裁决 · HAVOC EMPEROR | Lv.4 / 7 / 10 / 12 |

### v7 核心升级
- **全曲完整版 + 顶部进度条**：10 首全部保留原曲完整结构，局内顶部细发光进度条与 `mm:ss / mm:ss` 实时显示。
- **📂 导入本地歌曲（无限曲库）**：大厅点击「导入本地歌」或直接将本地 `MP3 / OGG / WAV / M4A` 拖入窗口，浏览器纯离线自动测 BPM、频带采音、生成连续情绪曲线与 Boss 段落并产 4 档谱面；支持卡片内 `÷2 / ×2` 一键修正 BPM 并实时重算谱面。
- **分类筛选 & 滚动选曲**：支持 `全部` / `二次元人声` / `萌系·和风·像素` / `赛博·硬核` / `本地导入` 快速切换。

### v6 核心能力保留
- **随音乐情绪层层递进**：离线 `emotionCurve` 融合实时 `AnalyserNode` 能量驱动舞台色温、网格滚屏速度、水平霓虹速度线与情绪阶段胶囊。
- **5 态 Boss 降临高潮演出**：`pre_buildup` 远景蓄力 → `warning` 红金警戒 → `active` 机械核心炮击/反击光束 → `defeated` 爆破奖励 `+2000`。
- **真频谱 & 双套预烘焙打击乐音效包**：**清脆鼓乐 / 赛博斩击**、月牙斩击光弧、分层音符造型、燃烧弹跳 Combo、濒死红框预警。
- **完整游玩闭环**：大厅副歌 16 秒循环试听、独立滚屏流速（`0.7×~1.6×`）、BGM / SFX 双音量条、本地战绩存档（最佳评级 + `FC` / `AP` / `NEW BEST!` 徽章）。

> **音源授权声明**：本仓库 `audio/` 内音轨版权分别归 **魔王魂**（[https://maou.audio/](https://maou.audio/)）、**PeriTune**（[https://peritune.com/](https://peritune.com/)）、**甘茶の音楽工房**（[https://amachamusic.chagasi.com/](https://amachamusic.chagasi.com/)）所有，按各站官方授权免费用于游戏内置游玩；**请勿单独提取或作为素材包二次分发**。

* **萌新（Easy）**：慢速滚屏（`0.33 px/ms`），纯 1~2 拍单点 + 少量长按与摇杆光点，**无双押/连打/转圈压力**，失误扣血减缓。
* **进阶（Normal）**：适中速度（`0.42 px/ms`），加入温和双押、7 次连打与 2.5 圈双摇杆旋涡。
* **高手（Hard）**：偏快节奏（`0.52 px/ms`），完整双轨 8 分音符交替、11 次连打与 4 圈双摇杆旋涡。
* **大触（Master）**：高速冲刺（`0.60 px/ms`），8 分/16 分连段、高频双押、16~18 次连打与 5.5 圈双摇杆狂转。

---

## 手柄与摇杆交互

* **上半区（4 个肩键）**：`LT / RT / LB / RB`（Switch：`ZL / ZR / L / R`，PS：`L2 / R2 / L1 / R1`，键盘：`Q / E / D / F`）
* **下半区（下方全部 8 键）**：`A / B / X / Y + 十字键四向`（键盘：`J / K / Z / X`；已屏蔽 `L3 / R3` 防转圈误触）
* **特殊光点**：推动左/右摇杆上下方向对齐判定线上的翡翠绿目标（键盘：`W / ↑`、`S / ↓`）
* **双摇杆狂转核**：同时疯狂转动左摇杆与右摇杆画圈转满圈数引爆核心（键盘：按住 `Space`）
* **判定与调校**：支持 **宽松 / 标准 / 严格** 三档判定窗口 + 可视化判定光带 + 250Hz 独立轮询 + 线性扳机软件微动（12% 触发 / 5% 重置）+ 双马达分层震动 + 8 拍延迟校准 + 结算页遥测散点图与双摇杆转速测速。
