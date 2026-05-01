# 🧠 NEURAL GRID · N-back 工作记忆任务

> 一个用于实验心理学课堂演示的经典工作记忆实验，单文件部署，开箱即用。

---

## 📖 关于本实验

**N-back 任务**最早由 Kirchner (1958) 提出，经 Owen 等人 (2005) 系统综述后成为测量**工作记忆容量**与认知灵活性的黄金标准范式。被试持续监控一串快速出现的字母，判断当前字母是否与 **N 步之前**的字母相同——N 越大，需要在工作记忆中同时维护的信息就越多，认知负荷越高。

N-back 与前额叶皮层、顶叶及基底神经节的功能密切相关，被广泛用于认知训练研究、工作记忆干预评估、注意缺陷障碍筛查（如 ADHD），以及年龄相关认知衰退的纵向追踪。

本程序以 **"赛博霓虹 · Cyber Neon"** 设计语言构建——深紫黑底、荧光青色刺激字母、扫描线纹理——营造紧张专注的认知实验氛围。

---

## 🎮 实验设计

### 流程

```
欢迎页（输入被试编号及基本信息）
    ↓
说明页（解释 N-back 逻辑 + 2-back 图示）
    ↓
Block 1 过渡 → Block 1 · 1-back 练习（10 次）
    ↓
Block 2 过渡 → Block 2 · 2-back 练习（12 次）
    ↓
Block 3 过渡 → Block 3 · 1-back 正式（25 次）
    ↓
Block 4 过渡 → Block 4 · 2-back 正式（30 次）
    ↓
Block 5 过渡 → Block 5 · 3-back 正式（30 次）
    ↓
结果汇总页（d′ 卡片 + 条形图 + Block 明细 + CSV 导出）
```

### 5-Block 设计

| Block | N | 类型 | 试次 | 约 Target 数 | 反馈 |
|:-----:|:---:|:----:|:----:|:----------:|:----:|
| **1** | 1 | 练习 | 10  | ~2  | ✅ 有 |
| **2** | 2 | 练习 | 12  | ~2  | ✅ 有 |
| **3** | 1 | 正式 | 25  | ~6  | ❌ 无 |
| **4** | 2 | 正式 | 30  | ~7  | ❌ 无 |
| **5** | 3 | 正式 | 30  | ~7  | ❌ 无 |

> 总计 **107 试次**，预计用时 10–15 分钟。

**Target 定义**：当前字母与序列中 N 步之前的字母相同。约 25% 的可判断位置为 target（前 N 个位置不可判断）。

### 刺激参数

| 参数 | 取值 |
|---|---|
| 刺激类型 | 单字母（8 个辅音：B D F G H J K L） |
| 呈现时长 | **500 ms** |
| ISI（字母间隔） | **1500 ms**（显示注视点 +） |
| 注视点时长 | 300 ms（每个字母前） |
| SOA（试次间隔） | 2000 ms |
| Target 比例 | ~25% |
| 序列算法 | 逐位置随机（概率 0.25 = 重复 N-back 字母；否则从剩余 7 个中随机选取非 N-back 字母） |

### 反应规则

| 情况 | 操作 |
|---|---|
| 当前字母 == N 步前字母（Target） | 按 **SPACE**（或手机端点击 MATCH 按钮） |
| 当前字母 ≠ N 步前字母（Non-target） | **不按键** |

> ⚠️ 只有首次按键有效；每次试次只计一个反应。反应窗口 = 字母出现至 ISI 结束（最多 2000 ms）。

### 反馈机制

| Block 类型 | 反馈 | 详情 |
|---|---|---|
| 练习（Block 1 / 2） | **有** | 每次反应后显示 `✓ HIT`、`✗ MISS`、`✗ FALSE ALARM`、`○ CORRECT REJECTION` |
| 正式（Block 3–5） | **无** | 仅在命中时有全屏绿色闪光，误报时有粉色闪光，无文字说明 |

### 核心因变量（DV）

本程序采用**信号检测论（SDT）**计分，d′ 比简单正确率更能分离工作记忆敏感性与反应偏向：

| 指标 | 公式 / 说明 |
|---|---|
| **d′** | Φ⁻¹(H_adj) − Φ⁻¹(FA_adj)，Loglinear 修正（防 0/1 率） |
| Hit Rate | Hits / N_targets |
| FA Rate  | False Alarms / N_non_targets |
| 准确率   | (Hits + CRs) / Total |
| 均值 RT  | 命中试次的平均反应时（ms，从刺激出现起） |

**Loglinear 修正**（防止极端值导致 ±∞）：
- H_adj  = (Hits + 0.5) / (N_targets + 1)
- FA_adj = (FAs  + 0.5) / (N_non_targets + 1)

**预期模式**：d′ 随 N 增大而下降（3-back < 2-back < 1-back），体现工作记忆的容量极限；如果被试 d′ 在三个 N 级别接近，说明策略或动机问题。

---

## ✨ 功能特性

- **零依赖**：单个 `nback.html` 文件，无外部资源、无网络请求，双击即可运行
- **被试基本信息**：欢迎页可填写编号、性别、年龄、利手、教育程度，**所有字段均可选**，留空跳过；ID 留空时自动生成 `ANON_<时间戳>`
- **5-Block 设计**：2 个练习 block（1/2-back）+ 3 个正式测试 block（1/2/3-back），合计 107 试次
- **刺激动画**：每个字母以轻微弹性缩放（0.78→1.04→1.0）出现，视觉上更清晰，减少边际模糊带来的误判
- **即时音效**：命中 → 双音上行和声；误报 → 锯齿波下行；block 完成 → 四音琶音；使用 Web Audio API 实时合成，按 `M` 可静音
- **全屏闪光反馈**：命中 = 绿色闪光，误报 = 粉色闪光（正式 block 也有，但无文字说明）
- **练习阶段文字反馈**：HIT / MISS / FALSE ALARM / CORRECT REJECTION，帮助被试理解任务规则
- **实时 HUD**：N 级别（霓虹青色大字）、试次进度、block 类型（练习/正式）、实时准确率
- **Block 进度指示点**：每个 block 开始前显示 5 个点的进度条（已完成/当前/未完成）
- **说明页 N-back 图示**：静态 2-back 序列示例，直观展示"相同"位置
- **d′ 自动计算**：完成后自动呈现三个 N 级别（1/2/3-back）的 d′、Hit%、FA%、准确率、均值 RT
- **SVG 条形图**：霓虹色彩编码的 d′ 对比图（N=1 青色，N=2 粉色，N=3 黄色）
- **CSV 导出**：一键导出完整数据（UTF-8 含 BOM），含 4 个区段：主试次表、Block 汇总、d′ 汇总、元数据
- **键盘 + 触摸双模**：桌面端 `SPACE` 键；移动端底部大 MATCH 按钮（点击全宽）
- **响应式布局**：960px 和 640px 双断点适配，手机上隐藏按键提示栏、展示 MATCH 按钮

---

## 📊 数据格式

点击结果页的 **"Export CSV · 导出"** 按钮，将下载一个 UTF-8（含 BOM）的 CSV 文件，文件名格式：

```
NBACK_<participant_id>_<YYYYMMDD>_<HHMMSS>.csv
```

CSV 包含 **4 个区段**：

### 1️⃣ 主试次表（每行对应一个试次）

| 字段 | 说明 |
|:-----|:-----|
| `participant_id` | 被试编号 |
| `block_id` | Block 编号（1–5） |
| `block_n` | N-back 水平（1 / 2 / 3） |
| `block_type` | `practice` / `test` |
| `trial_in_block` | Block 内试次编号（1-based） |
| `trial_global` | 全局试次编号（1–107） |
| `letter` | 呈现的字母 |
| `is_target` | 是否为 target（0 / 1） |
| `responded` | 是否有反应（0 / 1） |
| `outcome` | `hit` / `miss` / `fa` / `cr` |
| `rt_ms` | 反应时（ms，从刺激出现起）；未反应时为空 |
| `stim_onset_unix_ms` | 刺激出现的 UNIX 毫秒时间戳 |
| `response_unix_ms` | 按键的 UNIX 毫秒时间戳；未反应时为空 |
| `t_ms_since_start` | 距实验开始的毫秒数 |

### 2️⃣ Block 汇总

每个 block 的 hits、misses、FAs、CRs、Hit%、FA%、d′、准确率、均值 RT。

### 3️⃣ d′ 汇总（仅正式 block）

合并同 N 级别所有正式 block 的数据，计算综合 d′（1-back 合并 Block 3 数据；2-back 合并 Block 4；3-back 合并 Block 5）。

### 4️⃣ 元数据

被试 ID 及基本信息、实验参数（timing、target ratio、刺激池）、起止时间戳、用户代理字符串、屏幕尺寸。

---

## 📁 文件结构

```
.
├── nback_README.md
└── nback.html    # 全部代码：HTML + CSS + JavaScript，约 1,925 行，含详细中文注释
```

---

## 🚀 快速开始

### 方式 1：本地直接打开

下载 `nback.html`，双击即可在浏览器中运行。

### 方式 2：本地服务器（推荐，音效更稳定）

```bash
python3 -m http.server 8000
# 或
npx serve
```

然后访问 `http://localhost:8000/nback.html`。

### 方式 3：免费在线部署

直接上传到 [Vercel](https://vercel.com) / [Netlify](https://netlify.com) / GitHub Pages 即可。

---

## 🛠️ 自定义与二次开发

所有可调参数集中在 `<script>` 顶部的 `CONFIG` 对象。用任意文本编辑器打开 `nback.html`：

### 修改 N 级别与 Block 结构（最常见）

定位到 `CONFIG.BLOCKS` 数组：

```javascript
CONFIG.BLOCKS = [
  { id: 1, n: 1, type: 'practice', trials: 10,  label: 'PRACTICE' },
  { id: 2, n: 2, type: 'practice', trials: 12,  label: 'PRACTICE' },
  { id: 3, n: 1, type: 'test',     trials: 25,  label: 'TEST'     },
  { id: 4, n: 2, type: 'test',     trials: 30,  label: 'TEST'     },
  { id: 5, n: 3, type: 'test',     trials: 30,  label: 'TEST'     },
];
```

- **只做 2-back 测试**：删掉 N=1 和 N=3 的 block；
- **增加 3-back 练习**：在 Block 5 之前插入 `{ id: 5, n: 3, type: 'practice', trials: 15, label: 'PRACTICE' }`，后续 id 顺延；
- **减少试次**（快速演示版）：将 `trials` 减到 15–20 即可。

### 修改刺激池

定位到 `CONFIG.STIMULI`：

```javascript
CONFIG.STIMULI: ['B', 'D', 'F', 'G', 'H', 'J', 'K', 'L'],
```

替换为任意无视觉混淆的字母（避免 I/O/Q 与数字混淆，避免 B/D、P/F 等形近对）。也可改为数字（0–9）或中文单字，但需确保刺激 CSS 大小合适。

### 修改时间参数

```javascript
CONFIG.STIM_ON_MS:   500,   // 字母呈现时长（500ms 是经典值）
CONFIG.ISI_MS:      1500,   // ISI（加上 STIM_ON_MS = SOA = 2000ms）
CONFIG.FIXATION_MS:  300,   // 每个字母前的注视点时长
CONFIG.FEEDBACK_MS:  700,   // 练习阶段反馈文字持续时长
CONFIG.TARGET_RATIO: 0.25,  // Target 比例（0.25 = 约 25%）
```

> 经典 N-back 的 SOA 为 2000–3000ms，太短（< 1800ms）会让高 N 的 d′ 虚低。

### 修改主题颜色

定位到 `:root` CSS 变量：

```css
:root {
  --bg:           #060010;   /* 整体背景 */
  --paper:        #110828;   /* 卡片/HUD 背景 */
  --neon-cyan:    #00F0FF;   /* 刺激字母颜色 / N 指示 */
  --neon-pink:    #FF2EC4;   /* 误报闪光 / 不相容色 */
  --neon-yellow:  #FFD60A;   /* 3-back 颜色 / 练习 badge */
  --neon-green:   #39FF14;   /* 命中闪光 */
}
```

### 关闭练习阶段反馈

在 `runTrial()` 函数中，将：

```javascript
if (b.type === 'practice') {
  showPracticeFeedback(trialRecord.outcome);
  ...
}
```

中的条件改为 `if (false)` 即可对所有 block 关闭反馈。

---

## 🖥️ 浏览器兼容性

支持所有现代浏览器（Chrome / Firefox / Safari / Edge 最近 2 年版本）。不支持 IE。

推荐分辨率：≥ 1280×720。640px 以下自动切换为移动端触摸模式（隐藏键盘提示，显示 MATCH 大按钮）。

> 💡 **音效说明**：Web Audio API 要求用户首次交互后才能播放声音（浏览器政策）。首次点击任意按钮后，后续音效均正常工作。若完全无音效，请确认浏览器未屏蔽网页音频。

---

## 📚 参考文献

Kirchner, W. K. (1958). Age differences in short-term retention of rapidly changing information. *Journal of Experimental Psychology, 55*(4), 352–358. <https://doi.org/10.1037/h0043569>

Owen, A. M., McMillan, K. M., Laird, A. R., & Bullmore, E. (2005). N-back working memory paradigm: A meta-analysis of normative functional neuroimaging studies. *Human Brain Mapping, 25*(1), 46–59. <https://doi.org/10.1002/hbm.20131>

Jaeggi, S. M., Buschkuehl, M., Jonides, J., & Perrig, W. J. (2008). Improving fluid intelligence with training on working memory. *Proceedings of the National Academy of Sciences, 105*(19), 6829–6833. <https://doi.org/10.1073/pnas.0801268105>

---

## 🤝 Skill与其他实验项目

本项目的设计与文档结构运用到  [psychology-experiment-builder](https://github.com/conglinxiumu-ops/psychology-experiment-builder) Skill 。其他心理学实验项目陆续更新中，可在 [conglinxiumu-ops](https://github.com/conglinxiumu-ops/) Github仓库中查询下载。

---

## 📄 许可证

本项目采用 **MIT License** 开源，您可以自由地使用、修改和分发，无论是用于教学演示还是学术研究。

---

<div align="center">

**🧠 NEURAL GRID**

*Made for the curious minds of Experimental Psychology.*

</div>
