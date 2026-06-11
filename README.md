# FigMirror-CN

> 🎨 中文学术数据可视化 Skill — 给一张参考论文图 + 你的数据，用 matplotlib 生成同风格的中文图表。

---

## 一句话介绍

FigMirror-CN 是一个轻量的 AI Agent Skill，灵感来源于 [FigMirror](https://github.com/VILA-Lab/FigMirror)。它指导 Claude Code / Codex 等 AI Agent 分析参考论文图表的风格，然后用 matplotlib 生成同风格的中文图表。

**核心流程**：参考图 + 数据 → AI 分析风格 → 生成 matplotlib 代码 → PNG 输出

---

## 功能特点

- 🎯 **风格复刻**：分析参考图，提取配色、字体、线宽、布局等风格参数
- 🇨🇳 **中文优化**：默认中文标注（宋体/黑体），完整的中文字体 fallback 链
- 📐 **论文规范**：适配国内主流期刊/顶会的图表规范（计算机学报、软件学报等）
- 🚀 **轻量快速**：纯 matplotlib，无 3D，无 web UI，无外部 API
- 📦 **开箱即用**：标准 Skill 格式，放入 Agent Skill 目录即可使用

---

## 安装方法

### 方法 1：作为 Agent Skill 安装

```bash
# 克隆到本地
git clone https://github.com/ycbing/FigMirror-CN.git
cd FigMirror-CN

# 将 Skill 目录复制到 Agent 的 Skill 目录
cp -r figmirror-cn/ ~/.openclaw/workspace/skills/figmirror-cn/
# 或 OpenClaw ClawHub
clawhub install figmirror-cn
```

### 方法 2：手动使用

直接将 `figmirror-cn/SKILL.md` 的内容提供给 AI Agent，它会按照指令工作。

---

## 使用示例

### 场景 1：复制参考图风格 + 自定义数据

```
用户：[上传参考图] 帮我画一个跟这张图一样的风格，数据如下：
  方法A: 85.2, 78.5, 92.1
  方法B: 82.1, 80.3, 88.5
  方法C: 79.3, 83.1, 85.6
```

AI Agent 会：
1. 分析参考图的图表类型（如：分组柱状图）
2. 提取风格参数（配色方案、线宽、字体等）
3. 生成完整的 matplotlib Python 代码
4. 执行代码，输出 PNG（300 DPI）
5. 提供可编辑的 .py 源文件

### 场景 2：从零生成中文学术图表

```
用户：帮我画一个中文学术论文级别的图表，类型是折线图，
      展示三个模型的训练曲线。
```

AI Agent 会使用默认学术风格（经典蓝红配色 + 黑体 + 白色背景）生成图表。

### 场景 3：修改已有图表的风格

```
用户：[上传现有图表] 把这个图的配色改成黑白灰度，
      我要打印在学位论文里。
```

---

## 支持的图表类型

| 类型 | 变体 | 示意图（ASCII） |
|-----|------|----------------|
| **柱状图** | 分组 / 堆叠 / 误差棒 | `█ █ ▇ ▇ █ █ ▇ ▇` |
| **折线图** | 多线 / 置信区间 / 趋势 | `/\  /\  /\` |
| **散点图** | 回归线 / 聚类 / 分布 | `• ••  •  •• •` |
| **热力图** | 相关性矩阵 / 混淆矩阵 | `[■□□][□■□][□□■]` |
| **箱线图** | 单组 / 多组对比 | `┬─┬─┬─┬─┬─┐` |
| **子图** | 2×2 / 1×3 / 2×3 / 不等分 | `┌──┬──┐ ┌──┬──┬──┐` |

---

## 配色方案

内置 10 套学术配色方案：

| # | 方案名 | 特点 | 适用 |
|---|-------|------|-----|
| 1 | 经典学术蓝红 | 最通用 | 所有图表 |
| 2 | Nature 色系 | 自然和谐 | 多方法对比 |
| 3 | NIPS 经典 | 饱和度适中 | ML/DL 论文 |
| 4 | 单色渐变蓝 | 强调程度 | 热力图 |
| 5 | 对比色系 | 色盲友好 | 答辩/海报 |
| 6 | 中国红金 | 文化特色 | 中文期刊 |
| 7 | 柔和色系 | 温和不刺眼 | 人文社科 |
| 8 | 科技蓝 | 冷色调 | CS/AI 论文 |
| 9 | 灰度学术 | 黑白打印 | 学位论文 |
| 10 | 暖色系 | 热情积极 | 社科/经济 |

---

## 技术栈

- **绑图库**：matplotlib（仅 2D）
- **语言**：Python 3.8+
- **依赖**：numpy（数据处理）、matplotlib（图表生成）
- **不需要**：seaborn、plotly、任何 web 框架

---

## 与原版 FigMirror 的区别

| 特性 | FigMirror | FigMirror-CN |
|-----|-----------|-------------|
| 3D 图表 | ✅ | ❌ |
| Web UI | ✅ | ❌ |
| 迭代优化 | ✅ | ❌ |
| 中文标注 | ❌ | ✅ |
| 中文字体 | ❌ | ✅ |
| 中文论文规范 | ❌ | ✅ |
| 依赖 | 复杂 | 仅 matplotlib |
| 形式 | 独立系统 | Agent Skill |

---

## 项目结构

```
figmirror-cn/
├── README.md              ← 你正在看的文件
├── LICENSE                ← MIT 许可证
├── NOTICE.md              ← 署名与声明
├── .gitignore
└── figmirror-cn/
    ├── SKILL.md           ← 核心：Agent 读这个知道怎么干活
    ├── references/
    │   ├── style-library.md   ← 6 种图表类型代码骨架
    │   ├── color-palettes.md  ← 10 套配色方案
    │   ├── typography.md      ← 中文字体配置
    │   ├── layout-rules.md    ← 排版规范
    │   └── qa-checklist.md    ← 生成后检查清单
    └── assets/
        └── examples/          ← 示例图片（欢迎贡献）
```

---

## 致谢

- 灵感来源：[VILA-Lab/FigMirror](https://github.com/VILA-Lab/FigMirror)
- 绑图引擎：[matplotlib](https://matplotlib.org/)
- 中文字体参考：文泉驿、Noto CJK、思源字体

---

## 许可证

[MIT License](LICENSE) © 2026 ycbing (严财兵)

---

# FigMirror-CN (English)

> 🎨 Chinese Academic Data Visualization Skill — Given a reference figure from a paper + your data, generate a Chinese-labeled chart in the same style using matplotlib.

---

## One-Line Description

FigMirror-CN is a lightweight AI Agent Skill inspired by [FigMirror](https://github.com/VILA-Lab/FigMirror). It guides Claude Code / Codex and similar AI Agents to analyze the style of reference paper figures, then generate matching Chinese-labeled charts using matplotlib.

**Core workflow**: Reference figure + data → AI analyzes style → Generates matplotlib code → PNG output

---

## Features

- 🎯 **Style replication**: Analyze reference figures to extract color palette, fonts, line widths, layout
- 🇨🇳 **Chinese optimization**: Default Chinese labels (Song/Hei fonts), complete Chinese font fallback chain
- 📐 **Paper standards**: Follows formatting conventions of major Chinese journals/conferences
- 🚀 **Lightweight**: Pure matplotlib, no 3D, no web UI, no external APIs
- 📦 **Ready to use**: Standard Skill format, drop into Agent Skill directory

---

## Installation

### Option 1: As an Agent Skill

```bash
git clone https://github.com/ycbing/FigMirror-CN.git
cd FigMirror-CN
cp -r figmirror-cn/ ~/.openclaw/workspace/skills/figmirror-cn/
```

### Option 2: Manual Usage

Provide the content of `figmirror-cn/SKILL.md` directly to an AI Agent.

---

## Usage Examples

### Scenario 1: Copy reference figure style

```
User: [Upload reference image] Draw a chart in the same style with this data:
  Method A: 85.2, 78.5, 92.1
  Method B: 82.1, 80.3, 88.5
  Method C: 79.3, 83.1, 85.6
```

### Scenario 2: Generate from scratch

```
User: Draw a Chinese academic paper-level line chart showing
      training curves for three models.
```

### Scenario 3: Modify existing chart style

```
User: [Upload chart] Change the color scheme to grayscale
      for my thesis printing.
```

---

## Supported Chart Types

Bar charts (grouped/stacked/error bars), Line charts (multi-line/confidence intervals), Scatter plots (regression/clustering), Heatmaps (correlation/confusion matrices), Box plots, Subplot layouts (2×2, 1×3, 2×3, asymmetric).

---

## 10 Built-in Color Palettes

Academic Blue-Red, Nature-Inspired, NIPS Classic, Monochrome Blue, High Contrast (colorblind-friendly), Chinese Red-Gold, Soft Pastel, Tech Blue, Grayscale, Warm Tones.

---

## Tech Stack

- **Charting**: matplotlib (2D only)
- **Language**: Python 3.8+
- **Dependencies**: numpy, matplotlib
- **Not needed**: seaborn, plotly, web frameworks

---

## License

[MIT License](LICENSE) © 2026 ycbing
