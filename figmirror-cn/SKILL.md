# FigMirror-CN SKILL.md — 中文学术数据可视化 Skill

> **一句话定位**：给一张参考论文图 + 你的数据，用 matplotlib 生成同风格的中文图表。
>
> 本文件是 Agent 的核心指令。当用户触发 FigMirror-CN 时，必须严格按照本文件的 5 步工作流执行。

---

## 一、触发条件

当用户满足以下 **任意一条** 时，激活本 Skill：

1. 用户提供了 **一张参考图片**（论文中的图表截图）并说"画一个跟这张一样的风格"、"模仿这个图的风格"、"复制这张图的样式"等
2. 用户提供了 **参考图片 + 数据**，要求生成图表
3. 用户要求生成 **中文学术图表**、"论文级别的图"、"论文配图"、"中文标注的图表"
4. 用户明确说出 "figmirror"、"FigMirror-CN"、"镜像图表" 等

**不触发的情况：**
- 用户只给了数据没有参考图，且没有提到中文学术场景 → 按常规绑图处理
- 用户要求交互式图表、3D 图表、仪表盘 → 不适用本 Skill

---

## 二、工作流（5 步，必须严格按顺序执行）

```
步骤 1：分析参考图
    ↓
步骤 2：提取风格参数
    ↓
步骤 3：生成 matplotlib 代码
    ↓
步骤 4：自我检查（对照 qa-checklist.md）
    ↓
步骤 5：输出文件（PNG + .py）
```

### 步骤 1：分析参考图

当用户提供了参考图片时，Agent 必须：

1. **识别图表类型**：从以下 6 种中判定
   - 柱状图（bar）— 分组柱状图 / 堆叠柱状图
   - 折线图（line）— 单线 / 多线 / 带置信区间
   - 散点图（scatter）— 纯散点 / 带回归线 / 带聚类色
   - 热力图（heatmap）— 相关性矩阵 / 混淆矩阵
   - 箱线图（boxplot）— 单组 / 多组对比
   - 子图排列（subplot）— 2×2 / 1×3 / 2×3 等

2. **识别子图布局**（如果有多图）
   - 子图数量（如 2×2）
   - 子图共享轴（共享 x / 共享 y / 不共享）
   - 子图标签（如 a, b, c, d）

3. **描述参考图内容**（用文字向用户确认理解是否正确）
   - "我看到的参考图是一张 [图表类型]，包含 [几条数据线/几组柱/...]，配色以 [颜色描述] 为主。是否正确？"

### 步骤 2：提取风格参数

从参考图中提取以下 **8 类风格参数**，每类参数必须给出具体数值：

| 参数类别 | 提取内容 | 示例值 |
|---------|---------|--------|
| **配色方案** | 每条数据使用的颜色（hex 值） | `#1f77b4`, `#ff7f0e`, `#2ca02c` |
| **字体风格** | 字体族、粗细、是否斜体 | 黑体，常规，无斜体 |
| **线宽** | 数据线宽度（pt） | `lw=2.0` |
| **标记样式** | 散点/折线标记形状、大小 | `marker='o', markersize=6` |
| **背景** | 背景颜色（白/浅灰/透明） | `facecolor='white'` |
| **网格** | 有无网格、网格样式 | `grid(True, linestyle='--', alpha=0.3)` |
| **子图布局** | 行×列、间距、尺寸 | `figsize=(8,6), subplots_adjust(hspace=0.3)` |
| **坐标轴格式** | 刻度方向、范围、标签格式 | `tick direction: in, fontsize=12` |

**配色提取规则：**
- 如果参考图颜色可以识别，直接提取 hex 值
- 如果颜色模糊，参考 `references/color-palettes.md` 中的 10 套方案选择最接近的
- 如果参考图无明显配色方案，使用「经典学术蓝红」方案（Palette 1）

**线宽提取规则：**
- 参考 `references/style-library.md` 中对应图表类型的默认参数
- 折线图默认 `lw=2.0`，粗线图 `lw=2.5`，细线图 `lw=1.0`

### 步骤 3：生成 matplotlib 代码

**严格使用以下标准模板结构。** 不要自行发明模板，在此模板基础上修改参数。

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
FigMirror-CN 生成的中文学术图表
图表类型：{chart_type}
生成时间：{datetime}
"""

import matplotlib
matplotlib.use('Agg')  # 无显示环境必须使用 Agg 后端
import matplotlib.pyplot as plt
import matplotlib.font_manager as fm
import numpy as np

# ============================================================
# 中文字体配置（必须放在最前面）
# ============================================================
# 方案 A：通过 plt.rcParams 全局设置
plt.rcParams['font.sans-serif'] = [
    'SimHei',           # 黑体（Windows/macOS 优先）
    'Microsoft YaHei',  # 微软雅黑（Windows）
    'WenQuanYi Micro Hei',  # 文泉驿微米黑（Linux）
    'Noto Sans CJK SC',     # Noto 思源黑体（跨平台）
    'Arial Unicode MS',     # Arial Unicode（macOS 兜底）
    'DejaVu Sans',          # 最终兜底（支持英文但不支持中文）
]
plt.rcParams['axes.unicode_minus'] = False  # 解决负号显示为方框的问题

# 方案 B：如果方案 A 中文字体均不可用，使用以下手动检测
def setup_chinese_font():
    """检测并设置可用的中文字体"""
    chinese_fonts = [
        'SimHei', 'Microsoft YaHei', 'STHeiti',
        'WenQuanYi Micro Hei', 'Noto Sans CJK SC',
        'AR PL UMing CN', 'AR PL UKai CN',
    ]
    available = set(f.name for f in fm.fontManager.ttflist)
    for font_name in chinese_fonts:
        if font_name in available:
            plt.rcParams['font.sans-serif'] = [font_name] + plt.rcParams['font.sans-serif']
            print(f"[FigMirror-CN] 使用中文字体: {font_name}")
            return
    print("[FigMirror-CN] ⚠️ 未找到中文字体，中文标注可能显示为方框")

setup_chinese_font()

# ============================================================
# 全局样式设置
# ============================================================
# 字号规范
plt.rcParams['font.size'] = 12          # 默认字号
plt.rcParams['axes.titlesize'] = 14     # 子图标题
plt.rcParams['axes.labelsize'] = 13     # 坐标轴标签
plt.rcParams['xtick.labelsize'] = 11    # x 轴刻度标签
plt.rcParams['ytick.labelsize'] = 11    # y 轴刻度标签
plt.rcParams['legend.fontsize'] = 11    # 图例
plt.rcParams['figure.titlesize'] = 16    # 总标题

# 线条和标记
plt.rcParams['lines.linewidth'] = 2.0
plt.rcParams['lines.markersize'] = 6
plt.rcParams['axes.linewidth'] = 1.0     # 坐标轴线宽

# 刻度
plt.rcParams['xtick.direction'] = 'in'   # 刻度朝内
plt.rcParams['ytick.direction'] = 'in'
plt.rcParams['xtick.major.width'] = 0.8
plt.rcParams['ytick.major.width'] = 0.8
plt.rcParams['xtick.major.size'] = 4
plt.rcParams['ytick.major.size'] = 4

# 图表保存
plt.rcParams['savefig.dpi'] = 300
plt.rcParams['savefig.bbox'] = 'tight'
plt.rcParams['savefig.pad_inches'] = 0.1

# ============================================================
# 配色方案
# ============================================================
# 从 references/color-palettes.md 选择，以下为默认「经典学术蓝红」
COLORS = ['#2166AC', '#F4A582', '#4393C3', '#D6604D', '#92C5DE', '#B2182B',
          '#D1E5F0', '#FDDBC7', '#C6DBEF', '#FDDA99']

# ============================================================
# 图表尺寸（根据论文版式选择）
# ============================================================
# 单栏图（适合单栏论文）
# FIGSIZE_SINGLE = (6, 4.5)
# 双栏图（适合双栏论文，图占一栏）
# FIGSIZE_DOUBLE_COL = (3.5, 3)
# 全宽图（适合双栏论文，图占通栏）
# FIGSIZE_FULL_WIDTH = (7, 5)

# ============================================================
# 数据（替换为用户的实际数据）
# ============================================================
# x = np.array([...])
# y1 = np.array([...])
# y2 = np.array([...])

# ============================================================
# 绑图代码（根据图表类型选择模板）
# ============================================================
fig, ax = plt.subplots(figsize=(7, 5))
# ax.set_facecolor('white')  # 白色背景
# ax.grid(True, linestyle='--', alpha=0.3, color='gray')  # 网格

# ---- 在此处填充具体的绑图代码 ----
# 参考 references/style-library.md 中的代码骨架

# ============================================================
# 标注（中文默认）
# ============================================================
# ax.set_xlabel('X轴标签', fontsize=13)
# ax.set_ylabel('Y轴标签', fontsize=13)
# ax.set_title('图表标题', fontsize=14, fontweight='bold')
# ax.legend(loc='best', framealpha=0.8)

# ============================================================
# 刻度格式
# ============================================================
# ax.xaxis.set_major_formatter(plt.FuncFormatter(lambda x, p: f'{x:.1f}'))
# ax.yaxis.set_major_formatter(plt.FuncFormatter(lambda x, p: f'{x:.1f}'))

# ============================================================
# 保存
# ============================================================
output_path = 'figmirror_cn_output.png'
script_path = 'figmirror_cn_output.py'

fig.savefig(output_path, dpi=300, bbox_inches='tight', facecolor='white')
plt.close(fig)
print(f"[FigMirror-CN] 图表已保存至: {output_path}")
print(f"[FigMirror-CN] DPI: 300")
```

**代码生成规则：**

1. **必须** 包含完整的中文字体配置（上面模板中的方案 A + 方案 B）
2. **必须** 使用 `matplotlib.use('Agg')` 后端
3. **必须** 设置 `axes.unicode_minus = False`
4. **必须** 使用 `savefig(dpi=300, bbox_inches='tight')`
5. **禁止** 使用 seaborn
6. **禁止** 使用 `%matplotlib inline` 或 `%matplotlib qt`
7. **禁止** 生成 3D 图（`mpl_toolkits.mplot3d`）
8. **禁止** 调用任何外部 API 或网络请求
9. **禁止** 使用 `plt.show()`（用 savefig 替代）
10. **所有标注文字默认中文**，除非用户明确要求英文

### 步骤 4：自我检查

生成代码后，Agent 必须 **对照以下清单逐项检查**（详细版本见 `references/qa-checklist.md`）：

```
□ 中文字体配置完整（fallback 链 ≥ 3 级）
□ axes.unicode_minus = False 已设置
□ matplotlib.use('Agg') 已声明
□ DPI >= 300
□ bbox_inches='tight' 已设置
□ 所有标签/标题/图例使用中文（或用户指定的语言）
□ 配色方案与参考图一致（或已说明偏差原因）
□ 线宽/标记大小与参考图一致
□ 坐标轴刻度方向正确（学术图默认 inward）
□ 代码可直接运行（无语法错误、无未定义变量）
□ 无 seaborn、无 3D、无交互式
□ figsize 适合论文排版（推荐 7×5 或 3.5×3）
```

**如果发现任何问题，必须修改代码后重新检查。**

### 步骤 5：输出文件

输出 **两个文件**：

1. **PNG 文件**：`figmirror_cn_output.png`（300 DPI，白色背景）
2. **Python 文件**：`figmirror_cn_output.py`（完整可运行的源代码）

向用户说明：
- 图表的风格参数提取结果
- 与参考图的差异（如有）
- 如何修改颜色/字号/布局
- 完整的 .py 文件路径，方便用户后续微调

---

## 三、中文适配规则

### 3.1 字体 fallback 链

```
SimHei（黑体）                     ← Windows 首选
    ↓ 不可用
Microsoft YaHei（微软雅黑）       ← Windows 备选
    ↓ 不可用
STHeiti（华文黑体）                ← macOS 首选
    ↓ 不可用
WenQuanYi Micro Hei（文泉驿微米黑）← Linux 首选
    ↓ 不可用
Noto Sans CJK SC（思源黑体）       ← 跨平台备选
    ↓ 不可用
DejaVu Sans（拉丁兜底）            ← 最终兜底，中文会显示方框
```

### 3.2 字号规范（中文学术论文）

| 元素 | 字号 (pt) | 说明 |
|-----|----------|------|
| 图表标题 | 14-16 | 加粗 |
| 坐标轴标签 | 12-13 | 常规 |
| 刻度标签 | 10-11 | 常规 |
| 图例 | 10-11 | 常规 |
| 子图标注 (a, b, c) | 12-14 | 加粗 |
| 内联注释 | 9-10 | 常规 |

### 3.3 字体选择场景

| 场景 | 推荐字体 | 原因 |
|-----|---------|------|
| 正文标注 | SimHei（黑体） | 清晰、标准、几乎无歧义 |
| 柔和风格 | SimSun（宋体） | 传统学术感、字间距小 |
| 文艺/人文 | KaiTi（楷体） | 手写感、适合人文社科 |
| 数据密集 | SimHei（黑体） | 笔画粗、远距离可读 |
| 数学公式 | Times New Roman / STIX | 国际通用数学字体 |

### 3.4 公式/数学符号

```python
# LaTeX 渲染（matplotlib 默认支持）
ax.set_xlabel(r'准确率 $A$ (%)')          # 行内公式
ax.set_title(r'$f(x) = e^{-x^2/2\sigma^2}$')  # 独立公式

# 数学字体
plt.rcParams['mathtext.fontset'] = 'stix'  # 或 'cm' (Computer Modern)
```

---

## 四、风格提取详细规则

### 4.1 配色提取

当 Agent 分析参考图时，按以下优先级确定配色：

1. **精确匹配**：如果图片中颜色清晰可辨，直接提取 hex 值
2. **近似匹配**：如果颜色模糊，从 `references/color-palettes.md` 中选择最接近的方案
3. **默认方案**：如果无法判断，使用 Palette 1「经典学术蓝红」

**配色数量规则：**
- 数据系列数 ≤ 3：使用 3 色方案
- 数据系列数 4-6：使用 6 色方案
- 数据系列数 7+：使用 10 色方案
- 需要更多颜色时，循环使用或使用渐变色

### 4.2 线宽提取

| 图表类型 | 推荐线宽 | 说明 |
|---------|---------|------|
| 折线图（主数据线） | 1.5-2.5 | 突出数据趋势 |
| 折线图（辅助线） | 0.8-1.2 | 如均值线、基准线 |
| 柱状图边框 | 0.5-1.0 | 加边框增强可读性 |
| 箱线图边框 | 1.0-1.5 | 标准粗细 |
| 网格线 | 0.3-0.5 | 不能喧宾夺主 |
| 坐标轴线 | 0.8-1.0 | 标准粗细 |

### 4.3 标记样式

| 标记 | matplotlib 参数 | 适用场景 |
|-----|----------------|---------|
| 实心圆 | `marker='o'` | 通用 |
| 空心圆 | `marker='o', fillstyle='none'` | 重叠点多 |
| 方块 | `marker='s'` | 折线图区分 |
| 三角形 | `marker='^'` | 折线图区分 |
| 菱形 | `marker='D'` | 折线图区分 |
| 十字 | `marker='+'` | 辅助标记 |
| 无标记 | `marker='none'` | 纯折线、密集数据 |

**标记大小规则：**
- 折线图标记：`markersize=5-8`
- 散点图标记：`s=20-80`（面积，即 `markersize` 的平方量级）
- 高密度散点：`s=10-30` 或使用 alpha 透明

### 4.4 背景规则

- **默认**：白色背景 `fig.patch.set_facecolor('white')`, `ax.set_facecolor('white')`
- **浅灰背景**（部分期刊）：`ax.set_facecolor('#F5F5F5')`
- **禁止**：深色背景、渐变背景、图片背景
- **网格颜色**：灰色，alpha=0.3-0.5

### 4.5 坐标轴格式

```python
# 标准中文学术坐标轴配置
ax.tick_params(direction='in', which='both')      # 刻度朝内
ax.tick_params(top=True, right=True)               # 四边都显示刻度
ax.spines['top'].set_linewidth(1.0)
ax.spines['right'].set_linewidth(1.0)
ax.xaxis.set_minor_locator(plt.MultipleLocator(0.5))  # 次刻度（可选）
ax.tick_params(which='minor', length=2)                  # 次刻度长度
```

### 4.6 图例规范

```python
# 图例位置优先级
# 1. 参考图中图例的实际位置 → 使用相同位置
# 2. 默认 loc='best'（让 matplotlib 自动选择）
# 3. 如果图表空间紧张，考虑放在图外（bbox_to_anchor）
ax.legend(loc='best', framealpha=0.8, edgecolor='gray', fancybox=False)

# 图例放在图外（适用于多系列数据）
# ax.legend(loc='upper center', bbox_to_anchor=(0.5, -0.15), ncol=3)
```

---

## 五、图表类型代码骨架

以下为 6 种图表的 **最小可运行骨架**。完整的风格变体见 `references/style-library.md`。

### 5.1 柱状图

```python
fig, ax = plt.subplots(figsize=(7, 5))

categories = ['方法A', '方法B', '方法C', '方法D']
values_1 = [85.2, 78.5, 92.1, 88.7]
values_2 = [82.1, 80.3, 88.5, 91.2]

x = np.arange(len(categories))
width = 0.35

bars1 = ax.bar(x - width/2, values_1, width, label='数据集1', color=COLORS[0], edgecolor='white', linewidth=0.5)
bars2 = ax.bar(x + width/2, values_2, width, label='数据集2', color=COLORS[3], edgecolor='white', linewidth=0.5)

ax.set_xlabel('方法', fontsize=13)
ax.set_ylabel('准确率 (%)', fontsize=13)
ax.set_title('各方法在两个数据集上的表现', fontsize=14, fontweight='bold')
ax.set_xticks(x)
ax.set_xticklabels(categories)
ax.legend(loc='best', framealpha=0.8)
ax.grid(axis='y', linestyle='--', alpha=0.3)
ax.set_ylim(70, 100)

fig.savefig('figmirror_cn_output.png', dpi=300, bbox_inches='tight')
plt.close(fig)
```

### 5.2 折线图

```python
fig, ax = plt.subplots(figsize=(7, 5))

epochs = np.arange(1, 51)
acc_train = 90 - 70 * np.exp(-epochs/10) + np.random.normal(0, 1, len(epochs))
acc_val = 88 - 65 * np.exp(-epochs/10) + np.random.normal(0, 1.5, len(epochs))

ax.plot(epochs, acc_train, color=COLORS[0], lw=2.0, marker='o', markersize=4, label='训练准确率')
ax.plot(epochs, acc_val, color=COLORS[3], lw=2.0, marker='s', markersize=4, label='验证准确率')

ax.set_xlabel('训练轮次（Epoch）', fontsize=13)
ax.set_ylabel('准确率 (%)', fontsize=13)
ax.set_title('模型训练曲线', fontsize=14, fontweight='bold')
ax.legend(loc='best', framealpha=0.8)
ax.grid(True, linestyle='--', alpha=0.3)
ax.set_ylim(15, 95)

fig.savefig('figmirror_cn_output.png', dpi=300, bbox_inches='tight')
plt.close(fig)
```

### 5.3 散点图

```python
fig, ax = plt.subplots(figsize=(7, 5))

np.random.seed(42)
x = np.random.normal(50, 15, 100)
y = 0.8 * x + 10 + np.random.normal(0, 8, 100)

ax.scatter(x, y, c=COLORS[0], s=30, alpha=0.6, edgecolors='white', linewidths=0.5, label='样本点')

# 回归线
z = np.polyfit(x, y, 1)
p = np.poly1d(z)
x_line = np.linspace(x.min(), x.max(), 100)
ax.plot(x_line, p(x_line), color=COLORS[3], lw=2, linestyle='--', label=f'回归线 (y={z[0]:.2f}x+{z[1]:.2f})')

ax.set_xlabel('特征 X', fontsize=13)
ax.set_ylabel('目标值 Y', fontsize=13)
ax.set_title('特征与目标值的关系', fontsize=14, fontweight='bold')
ax.legend(loc='best', framealpha=0.8)
ax.grid(True, linestyle='--', alpha=0.3)

fig.savefig('figmirror_cn_output.png', dpi=300, bbox_inches='tight')
plt.close(fig)
```

### 5.4 热力图

```python
fig, ax = plt.subplots(figsize=(7, 6))

labels = ['特征A', '特征B', '特征C', '特征D', '特征E']
data = np.array([
    [1.00, 0.82, 0.45, 0.21, 0.15],
    [0.82, 1.00, 0.38, 0.18, 0.12],
    [0.45, 0.38, 1.00, 0.55, 0.30],
    [0.21, 0.18, 0.55, 1.00, 0.72],
    [0.15, 0.12, 0.30, 0.72, 1.00],
])

im = ax.imshow(data, cmap='RdBu_r', vmin=-1, vmax=1, aspect='equal')
ax.set_xticks(np.arange(len(labels)))
ax.set_yticks(np.arange(len(labels)))
ax.set_xticklabels(labels, fontsize=12)
ax.set_yticklabels(labels, fontsize=12)

# 在格子内显示数值
for i in range(len(labels)):
    for j in range(len(labels)):
        text_color = 'white' if data[i, j] > 0.7 else 'black'
        ax.text(j, i, f'{data[i, j]:.2f}', ha='center', va='center',
                fontsize=10, color=text_color)

ax.set_title('特征相关性矩阵', fontsize=14, fontweight='bold')
fig.colorbar(im, ax=ax, shrink=0.8, label='相关系数')

fig.savefig('figmirror_cn_output.png', dpi=300, bbox_inches='tight')
plt.close(fig)
```

### 5.5 箱线图

```python
fig, ax = plt.subplots(figsize=(7, 5))

np.random.seed(42)
data = [
    np.random.normal(72, 8, 200),
    np.random.normal(78, 6, 200),
    np.random.normal(85, 5, 200),
    np.random.normal(82, 7, 200),
]

bp = ax.boxplot(data, labels=['方法A', '方法B', '方法C', '方法D'],
                patch_artist=True, widths=0.6,
                medianprops=dict(color='black', linewidth=1.5),
                whiskerprops=dict(linewidth=1.0),
                capprops=dict(linewidth=1.0),
                flierprops=dict(marker='o', markersize=3, alpha=0.5))

colors = [COLORS[0], COLORS[2], COLORS[4], COLORS[6]]
for patch, color in zip(bp['boxes'], colors):
    patch.set_facecolor(color)
    patch.set_alpha(0.7)

ax.set_xlabel('方法', fontsize=13)
ax.set_ylabel('准确率 (%)', fontsize=13)
ax.set_title('各方法准确率分布', fontsize=14, fontweight='bold')
ax.grid(axis='y', linestyle='--', alpha=0.3)

fig.savefig('figmirror_cn_output.png', dpi=300, bbox_inches='tight')
plt.close(fig)
```

### 5.6 子图排列

```python
fig, axes = plt.subplots(2, 2, figsize=(10, 8))
plt.subplots_adjust(hspace=0.35, wspace=0.3)

sub_labels = ['a', 'b', 'c', 'd']

# --- 子图 a: 柱状图 ---
ax = axes[0, 0]
categories = ['方法A', '方法B', '方法C']
values = [85, 78, 92]
bars = ax.bar(categories, values, color=[COLORS[0], COLORS[3], COLORS[4]], edgecolor='white')
ax.set_title(f'({sub_labels[0]}) 准确率对比', fontsize=13)
ax.set_ylabel('准确率 (%)', fontsize=12)
ax.grid(axis='y', linestyle='--', alpha=0.3)

# --- 子图 b: 折线图 ---
ax = axes[0, 1]
x = np.arange(10)
ax.plot(x, x**0.5, color=COLORS[0], lw=2, marker='o', markersize=5, label='方法A')
ax.plot(x, x**0.6, color=COLORS[3], lw=2, marker='s', markersize=5, label='方法B')
ax.set_title(f'({sub_labels[1]}) 收敛曲线', fontsize=13)
ax.set_xlabel('训练轮次', fontsize=12)
ax.legend(loc='best', fontsize=10)
ax.grid(True, linestyle='--', alpha=0.3)

# --- 子图 c: 散点图 ---
ax = axes[1, 0]
x_scatter = np.random.randn(100) * 2 + 5
y_scatter = 0.5 * x_scatter + np.random.randn(100)
ax.scatter(x_scatter, y_scatter, c=COLORS[0], s=25, alpha=0.5, edgecolors='white', linewidths=0.3)
ax.set_title(f'({sub_labels[2]}) 特征分布', fontsize=13)
ax.set_xlabel('特征值', fontsize=12)
ax.grid(True, linestyle='--', alpha=0.3)

# --- 子图 d: 热力图 ---
ax = axes[1, 1]
matrix = np.random.rand(5, 5)
im = ax.imshow(matrix, cmap='Blues', vmin=0, vmax=1)
ax.set_title(f'({sub_labels[3]}) 相似度矩阵', fontsize=13)
fig.colorbar(im, ax=ax, shrink=0.8)

fig.savefig('figmirror_cn_output.png', dpi=300, bbox_inches='tight')
plt.close(fig)
```

---

## 六、输出规范

### 6.1 必须输出的文件

| 文件 | 格式 | 要求 |
|-----|------|------|
| 图表 | PNG | 300 DPI，`bbox_inches='tight'`，白色背景 |
| 源代码 | .py | 完整可运行，包含字体配置 |

### 6.2 文件命名建议

```
figmirror_cn_{图表类型}_{时间戳}.png
figmirror_cn_{图表类型}_{时间戳}.py
```

### 6.3 向用户报告的格式

```
📊 FigMirror-CN 图表生成完成

【图表类型】柱状图
【风格参数】
  - 配色方案：经典学术蓝红（#2166AC, #F4A582, ...）
  - 字体：黑体 (SimHei)
  - 线宽：2.0
  - figsize：7 × 5 inch

【输出文件】
  - 图表：figmirror_cn_output.png（300 DPI）
  - 源码：figmirror_cn_output.py（可直接运行）

【与参考图的差异】（如有）
  - 配色：参考图使用渐变色，已简化为纯色
  - 标记：参考图使用三角形标记，已匹配
```

---

## 七、禁止事项（硬性规则）

以下行为 **绝对禁止**：

1. ❌ 使用 `seaborn` — 仅使用 `matplotlib`
2. ❌ 生成 3D 图（`mplot3d`）— 本 Skill 仅支持 2D
3. ❌ 使用 `plt.show()` — 用 `savefig()` 替代
4. ❌ 使用 `%matplotlib inline` 或其他 Jupyter magic
5. ❌ 调用任何外部 API（Google Fonts、图片 CDN 等）
6. ❌ 使用网络请求（`requests`, `urllib` 等）
7. ❌ 生成 HTML/JS 交互式图表
8. ❌ 使用深色背景、渐变背景、图片背景
9. ❌ 在标题或标签中使用 emoji
10. ❌ 省略中文字体配置（即使确定字体可用）

---

## 八、参考文件索引

| 文件 | 用途 |
|-----|------|
| `references/style-library.md` | 6 种图表类型的完整代码骨架和风格变体 |
| `references/color-palettes.md` | 10 套配色方案（hex + RGB + 使用场景） |
| `references/typography.md` | 中文字体配置和字号规范 |
| `references/layout-rules.md` | 排版规范（尺寸/坐标轴/图例/间距） |
| `references/qa-checklist.md` | 生成后检查清单 |

生成图表时，**必须读取对应的参考文件**来确保参数准确。

---

## 九、特殊场景处理

### 9.1 用户没有提供参考图

如果用户说"帮我画一个中文学术图表"但没有给参考图：
1. 询问图表类型和数据
2. 使用默认风格（经典学术蓝红配色 + 黑体 + 白色背景）
3. 参考 `style-library.md` 中的默认参数

### 9.2 用户要求修改已有图表

如果用户说"把这个图改一下"：
1. 读取已有的 .py 文件
2. 按用户要求修改具体参数（颜色/字号/线宽等）
3. 重新执行自我检查

### 9.3 参考图质量差/模糊

如果参考图无法清晰识别：
1. 告知用户"参考图较模糊，以下是我的推断"
2. 列出不确定的参数
3. 让用户确认后再生成

### 9.4 数据量很大

如果数据点超过 1000：
- 散点图使用 `alpha=0.3` 和更小的 `s=5-15`
- 折线图不使用标记（`marker='none'`）
- 考虑抽样后绑图

---

## 十、版本信息

- **Skill 版本**: 1.0.0
- **作者**: ycbing (严财兵)
- **灵感来源**: [VILA-Lab/FigMirror](https://github.com/VILA-Lab/FigMirror)
- **许可证**: MIT
