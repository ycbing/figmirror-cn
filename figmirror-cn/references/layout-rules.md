# 中文学术图表排版规范

> 面向国内期刊（计算机学报、软件学报、中文信息学报、自动化学报等）和顶会论文的图表排版标准。

---

## 一、图表尺寸推荐

### 1.1 按论文版式选择

| 版式 | 推荐尺寸 (inch) | 推荐 DPI | 说明 |
|-----|----------------|---------|------|
| **单栏图** | 3.5 × 2.5 ~ 3.5 × 3.0 | 300 | 占双栏论文的一栏 |
| **通栏图** | 7.0 × 4.5 ~ 7.5 × 5.0 | 300 | 占双栏论文的通栏 |
| **单栏论文图** | 6.0 × 4.0 ~ 6.5 × 4.5 | 300 | 占单栏论文全宽 |
| **全幅海报图** | 10 × 7 ~ 12 × 8 | 150-200 | 会议海报/答辩 |
| **PPT 图** | 8 × 5 ~ 10 × 6 | 150 | 幻灯片使用 |
| **最小缩略图** | 2.5 × 2.0 | 300 | 缩略/图标用途 |

### 1.2 matplotlib figsize 设置

```python
# 单栏图（双栏论文一栏宽度）
fig, ax = plt.subplots(figsize=(3.5, 3))

# 通栏图（双栏论文通栏宽度）
fig, ax = plt.subplots(figsize=(7, 5))

# 单栏论文全宽
fig, ax = plt.subplots(figsize=(6, 4.5))

# 2×2 子图（通栏）
fig, axes = plt.subplots(2, 2, figsize=(7, 6))

# 1×3 子图（通栏）
fig, axes = plt.subplots(1, 3, figsize=(10, 3))

# 2×3 子图（通栏）
fig, axes = plt.subplots(2, 3, figsize=(10, 6))

# 3×3 子图（通栏，较少用）
fig, axes = plt.subplots(3, 3, figsize=(10, 9))
```

### 1.3 宽高比原则

| 图表类型 | 推荐宽高比 | 说明 |
|---------|----------|------|
| 柱状图 | 4:3 或 5:3 | 宽一点更好看 |
| 折线图 | 4:3 或 3:2 | 趋势图偏宽 |
| 散点图 | 1:1 或 4:3 | 取决于数据分布 |
| 热力图 | 1:1 | 正方形矩阵 |
| 箱线图 | 3:2 或 4:3 | 标准比例 |
| 子图 2×2 | ≈4:3 (整体) | 每个子图接近正方形 |

---

## 二、坐标轴规范

### 2.1 刻度方向

```python
# 标准：刻度朝内（学术图默认）
ax.tick_params(direction='in', which='both')

# 可选：四边都显示刻度（增加精确度）
ax.tick_params(top=True, right=True)
```

### 2.2 刻度线长度与宽度

```python
ax.tick_params(axis='both', which='major', length=4, width=0.8)
ax.tick_params(axis='both', which='minor', length=2, width=0.5)
```

### 2.3 刻度标签间距

```python
# 标签与刻度线的间距
ax.tick_params(axis='both', pad=5)  # 默认 3.5，建议 5-8

# 标签旋转（x 轴标签过长时）
ax.set_xticklabels(labels, rotation=30, ha='right')  # 30度倾斜
# 或
ax.set_xticklabels(labels, rotation=45, ha='right')  # 45度倾斜
# 或（标签很短时不需要旋转）
```

### 2.4 坐标轴标签

```python
# 位置规范：标签靠近坐标轴，间距适中
ax.set_xlabel('X轴标签名称', fontsize=13, labelpad=8)
ax.set_ylabel('Y轴标签名称', fontsize=13, labelpad=8)
# labelpad: 标签与坐标轴的间距，推荐 5-10 pt

# 单位放在括号内
ax.set_xlabel('训练时间 (秒)', fontsize=13)
ax.set_ylabel('准确率 (%)', fontsize=13)
ax.set_xlabel('温度 ($T$ / K)', fontsize=13)  # 数学单位
```

### 2.5 坐标轴范围

```python
# 手动设置范围（避免 matplotlib 自动裁切）
ax.set_xlim(0, 100)
ax.set_ylim(0, 1.0)

# 从零开始（柱状图强烈建议）
ax.set_ylim(bottom=0)

# 对称范围（误差分布）
ax.set_ylim(-0.5, 0.5)

# Y 轴留白（避免最高点紧贴顶边）
y_max = data.max()
ax.set_ylim(bottom=0, top=y_max * 1.1)
```

### 2.6 坐标轴边框

```python
# 标准四边框
ax.spines['top'].set_visible(True)
ax.spines['right'].set_visible(True)
ax.spines['top'].set_linewidth(1.0)
ax.spines['right'].set_linewidth(1.0)

# 简约两框（仅左下）
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)

# 所有边框颜色
for spine in ax.spines.values():
    spine.set_edgecolor('#333333')
    spine.set_linewidth(1.0)
```

### 2.7 次刻度（可选）

```python
from matplotlib.ticker import MultipleLocator, AutoMinorLocator

# 方法 1：自动次刻度
ax.xaxis.set_minor_locator(AutoMinorLocator(2))  # 每2个主刻度间1个次刻度
ax.yaxis.set_minor_locator(AutoMinorLocator(2))

# 方法 2：手动次刻度间距
ax.xaxis.set_minor_locator(MultipleLocator(0.5))  # 每0.5一个次刻度
ax.yaxis.set_minor_locator(MultipleLocator(10))

# 次刻度样式
ax.tick_params(which='minor', length=2, width=0.5, direction='in')
```

---

## 三、图例规范

### 3.1 位置选择优先级

```
1. 参考图中的实际位置 → 完全复刻
2. 自动最优位置 → loc='best'
3. 数据空旷区域 → 手动指定
4. 图外 → bbox_to_anchor（多系列时）
```

### 3.2 常用位置参数

```python
ax.legend(loc='best')           # 自动选择最优位置
ax.legend(loc='upper right')   # 右上角
ax.legend(loc='upper left')    # 左上角
ax.legend(loc='lower right')   # 右下角
ax.legend(loc='lower left')    # 左下角
ax.legend(loc='center right')  # 右侧居中
ax.legend(loc='center left')   # 左侧居中
```

### 3.3 图外图例（多系列推荐）

```python
# 水平排列在图下方
ax.legend(loc='upper center', bbox_to_anchor=(0.5, -0.15),
          ncol=3, frameon=True, framealpha=0.8)

# 垂直排列在图右侧
ax.legend(loc='center left', bbox_to_anchor=(1.02, 0.5),
          frameon=True, framealpha=0.8)

# 放在图下方（需要调整 fig.subplots_adjust）
fig.subplots_adjust(bottom=0.2)
ax.legend(loc='upper center', bbox_to_anchor=(0.5, -0.1), ncol=4)
```

### 3.4 图例样式

```python
ax.legend(
    loc='best',
    fontsize=11,           # 图例文字大小
    framealpha=0.8,       # 背景透明度（0.8 = 略透明）
    edgecolor='gray',     # 边框颜色
    fancybox=False,       # 不用圆角（学术图建议）
    shadow=False,         # 不用阴影
    borderpad=0.5,       # 边框内边距
    labelspacing=0.5,     # 标签间距
    handlelength=1.5,     # 图标长度
    handletextpad=0.5,    # 图标与文字间距
)
```

---

## 四、子图间距规范

### 4.1 间距参数

```python
# plt.subplots_adjust 参数
fig.subplots_adjust(
    left=0.1,    # 左边距（占图宽度比例）
    right=0.95,  # 右边距
    top=0.92,    # 上边距
    bottom=0.1,  # 下边距
    hspace=0.35, # 子图间垂直间距
    wspace=0.3,  # 子图间水平间距
)

# 或使用 constrained_layout（matplotlib ≥ 2.2）
fig, axes = plt.subplots(2, 2, figsize=(7, 6), constrained_layout=True)

# 或使用 tight_layout
plt.tight_layout()
plt.tight_layout(pad=1.5)    # 全局间距
plt.tight_layout(h_pad=2.0)   # 仅垂直间距
plt.tight_layout(w_pad=2.0)   # 仅水平间距
```

### 4.2 不同布局的推荐间距

| 布局 | hspace | wspace | 左/右边距 | 上/下边距 |
|-----|--------|--------|----------|----------|
| 1×2 | — | 0.35 | 0.08/0.95 | 0.92/0.12 |
| 2×2 | 0.35 | 0.3 | 0.1/0.95 | 0.92/0.1 |
| 1×3 | — | 0.3 | 0.05/0.97 | 0.92/0.12 |
| 2×3 | 0.4 | 0.3 | 0.06/0.96 | 0.92/0.08 |
| 3×3 | 0.45 | 0.35 | 0.06/0.96 | 0.93/0.06 |

### 4.3 子图标注 (a, b, c, d)

```python
fig, axes = plt.subplots(2, 2, figsize=(7, 6))
sub_labels = ['a', 'b', 'c', 'd']

for i, ax in enumerate(axes.flat):
    # 标准位置：子图左上角内侧
    ax.text(-0.12, 1.05, f'({sub_labels[i]})', transform=ax.transAxes,
            fontsize=13, fontweight='bold', va='top', ha='right')

# 或者使用更精确的位置
ax.annotate('(a)', xy=(-0.05, 1.02), xycoords='axes fraction',
            fontsize=13, fontweight='bold')

# 或者使用标题
ax.set_title('(a) 图表描述', fontsize=13, fontweight='bold', loc='left', pad=8)
```

---

## 五、边距和留白

### 5.1 整体布局

```python
# 标准留白
fig.subplots_adjust(left=0.12, right=0.95, top=0.92, bottom=0.12)

# 紧凑布局（节省空间）
fig.subplots_adjust(left=0.08, right=0.97, top=0.95, bottom=0.08)

# 留出 colorbar 空间
fig.subplots_adjust(right=0.85)  # 右侧留 15% 给 colorbar
```

### 5.2 savefig 留白控制

```python
fig.savefig('output.png',
           dpi=300,
           bbox_inches='tight',      # 自动裁切空白（推荐）
           pad_inches=0.1,           # 保留最小边距（0 = 完全裁切）
           facecolor='white',       # 确保白色背景
           transparent=False,        # 不透明
           edgecolor='none',        # 无外边框
           )
```

---

## 六、标注与注释规范

### 6.1 数据标注

```python
# 在柱状图柱子上方标注数值
for bar, val in zip(bars, values):
    ax.text(bar.get_x() + bar.get_width()/2, bar.get_height() + 0.5,
            f'{val:.1f}', ha='center', va='bottom', fontsize=10)

# 在折线图数据点上标注
ax.annotate(f'{val:.2f}', xy=(x, y), xytext=(5, 5),
            textcoords='offset points', fontsize=9,
            arrowprops=dict(arrowstyle='->', color='gray', lw=0.5))
```

### 6.2 注释与说明

```python
# 文本框注释
ax.text(0.98, 0.02, '注: 数据来源于XXX实验',
        transform=ax.transAxes, fontsize=9,
        ha='right', va='bottom',
        style='italic', color='gray')

# 箭头注释（指向特定数据点）
ax.annotate('最优值', xy=(50, 95), xycoords='data',
            xytext=(60, 80), textcoords='data',
            fontsize=10,
            arrowprops=dict(arrowstyle='->', color='#D62728', lw=1.5),
            bbox=dict(boxstyle='round,pad=0.3', facecolor='#FFE0E0', edgecolor='#D62728'))

# 水平/垂直参考线
ax.axhline(y=50, color='gray', linestyle='--', linewidth=0.8, alpha=0.5)
ax.axvline(x=25, color='gray', linestyle='--', linewidth=0.8, alpha=0.5)

# 填充区域
ax.fill_between(x, y1, y2, alpha=0.15, color='#2166AC', label='置信区间')
```

### 6.3 标注位置原则

1. **数据标注**：紧贴数据点/柱子上方，避免遮挡
2. **注释箭头**：箭头从文字指向数据点，文字放在空白区域
3. **参考线**：使用低透明度虚线，不喧宾夺主
4. **说明文字**：放在图表角落（右下或右上），小字号灰色斜体
5. **显著性标记**：用星号 (*) 标注显著性差异

---

## 七、网格线规范

### 7.1 网格设置

```python
# 标准网格（学术图推荐）
ax.grid(True, linestyle='--', linewidth=0.5, alpha=0.3, color='gray')

# 仅 Y 轴网格（柱状图推荐）
ax.grid(axis='y', linestyle='--', linewidth=0.5, alpha=0.3)

# 仅 X 轴网格（时间序列推荐）
ax.grid(axis='x', linestyle='--', linewidth=0.5, alpha=0.3)

# 无网格（极简风格）
ax.grid(False)

# 次网格
ax.grid(which='minor', linestyle=':', linewidth=0.3, alpha=0.2)
```

### 7.2 网格层级

```python
# 主网格 + 次网格
ax.grid(which='major', linestyle='--', linewidth=0.5, alpha=0.4)
ax.grid(which='minor', linestyle=':', linewidth=0.3, alpha=0.2)
ax.minorticks_on()
```

---

## 八、色彩映射 (Colormap) 规范

### 8.1 热力图推荐 colormap

| 场景 | 推荐 cmap | 说明 |
|-----|----------|------|
| 相关性矩阵 | `RdBu_r` 或 `bwr` | 蓝白红，0为中心 |
| 混淆矩阵 | `Blues` 或 `YlOrRd` | 单色渐变 |
| 密度图 | `viridis` 或 `plasma` | perceptually uniform |
| 正值数据 | `Blues` 或 `Greens` | 从白到深 |
| 负值数据 | `Reds` | 从白到深 |
| 发散数据 | `coolwarm` 或 `RdBu_r` | 蓝-白-红 |

```python
# 热力图 colormap 使用
im = ax.imshow(data, cmap='RdBu_r', vmin=-1, vmax=1)

# 自定义 colormap
from matplotlib.colors import LinearSegmentedColormap
colors_list = ['#2166AC', '#F7F7F7', '#B2182B']
custom_cmap = LinearSegmentedColormap.from_list('custom', colors_list)
```

### 8.2 colorbar 规范

```python
# 标准 colorbar
cbar = fig.colorbar(im, ax=ax, shrink=0.8)
cbar.set_label('数值', fontsize=11, labelpad=10)
cbar.ax.tick_params(labelsize=10)

# 缩小 colorbar
cbar = fig.colorbar(im, ax=ax, shrink=0.7, aspect=20)

# colorbar 刻度
cbar.set_ticks([0, 0.25, 0.5, 0.75, 1.0])
cbar.set_ticklabels(['低', '较低', '中', '较高', '高'])
```

---

## 九、完整图表模板

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import numpy as np

# ====== 字体与全局配置 ======
plt.rcParams['font.sans-serif'] = ['SimHei', 'Microsoft YaHei',
                                    'WenQuanYi Micro Hei', 'Noto Sans CJK SC',
                                    'DejaVu Sans']
plt.rcParams['axes.unicode_minus'] = False
plt.rcParams['font.size'] = 12
plt.rcParams['axes.titlesize'] = 14
plt.rcParams['axes.labelsize'] = 13
plt.rcParams['xtick.labelsize'] = 11
plt.rcParams['ytick.labelsize'] = 11
plt.rcParams['legend.fontsize'] = 11

# ====== 创建图表 ======
fig, ax = plt.subplots(figsize=(7, 5))

# ====== 绑图内容 ======
# ... (根据图表类型填充)

# ====== 坐标轴 ======
ax.tick_params(direction='in', which='both')
ax.tick_params(top=True, right=True)
ax.set_xlabel('X轴标签', fontsize=13, labelpad=8)
ax.set_ylabel('Y轴标签', fontsize=13, labelpad=8)
ax.grid(True, linestyle='--', linewidth=0.5, alpha=0.3)

# ====== 图例 ======
ax.legend(loc='best', framealpha=0.8, edgecolor='gray', fancybox=False)

# ====== 布局 ======
fig.subplots_adjust(left=0.12, right=0.95, top=0.92, bottom=0.12)

# ====== 保存 ======
fig.savefig('output.png', dpi=300, bbox_inches='tight', pad_inches=0.1,
           facecolor='white', transparent=False)
plt.close(fig)
```
