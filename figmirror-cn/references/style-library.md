# 中文论文常见图表风格库

> 6 种最常见的中文学术图表类型的完整代码骨架、风格变体和参数参考。
> 所有代码均可在标准 Python 环境中运行（matplotlib + numpy）。

---

## 一、柱状图（Bar Chart）

### 1.1 分组柱状图

```python
fig, ax = plt.subplots(figsize=(7, 5))

categories = ['方法A', '方法B', '方法C', '方法D']
values_1 = [85.2, 78.5, 92.1, 88.7]
values_2 = [82.1, 80.3, 88.5, 91.2]
values_3 = [79.3, 83.1, 85.6, 87.4]

x = np.arange(len(categories))
width = 0.25  # 柱宽

bars1 = ax.bar(x - width, values_1, width, label='数据集1',
               color='#2166AC', edgecolor='white', linewidth=0.5)
bars2 = ax.bar(x, values_2, width, label='数据集2',
               color='#4393C3', edgecolor='white', linewidth=0.5)
bars3 = ax.bar(x + width, values_3, width, label='数据集3',
               color='#92C5DE', edgecolor='white', linewidth=0.5)

# 数值标注
for bars in [bars1, bars2, bars3]:
    for bar in bars:
        height = bar.get_height()
        ax.text(bar.get_x() + bar.get_width()/2., height + 0.3,
                f'{height:.1f}', ha='center', va='bottom', fontsize=9)

ax.set_xlabel('方法', fontsize=13, labelpad=8)
ax.set_ylabel('准确率 (%)', fontsize=13, labelpad=8)
ax.set_title('各方法在不同数据集上的准确率', fontsize=14, fontweight='bold')
ax.set_xticks(x)
ax.set_xticklabels(categories)
ax.legend(loc='best', framealpha=0.8, edgecolor='gray')
ax.grid(axis='y', linestyle='--', alpha=0.3)
ax.set_ylim(70, 100)
ax.tick_params(direction='in')
```

### 1.2 堆叠柱状图

```python
fig, ax = plt.subplots(figsize=(7, 5))

categories = ['Q1', 'Q2', 'Q3', 'Q4']
precision = [0.82, 0.85, 0.88, 0.91]
recall = [0.78, 0.80, 0.83, 0.86]
f1_remainder = [0.05, 0.04, 0.03, 0.02]

x = np.arange(len(categories))

ax.bar(x, precision, 0.6, label='精确率', color='#2166AC')
ax.bar(x, recall, 0.6, bottom=precision, label='召回率', color='#F4A582')
ax.bar(x, f1_remainder, 0.6, bottom=np.array(precision)+np.array(recall),
       label='F1剩余', color='#D6604D')

ax.set_xlabel('季度', fontsize=13)
ax.set_ylabel('得分', fontsize=13)
ax.set_title('各季度模型性能指标', fontsize=14, fontweight='bold')
ax.set_xticks(x)
ax.set_xticklabels(categories)
ax.legend(loc='best', framealpha=0.8)
ax.grid(axis='y', linestyle='--', alpha=0.3)
ax.set_ylim(0, 2.0)
```

### 1.3 误差棒柱状图

```python
fig, ax = plt.subplots(figsize=(7, 5))

categories = ['模型A', '模型B', '模型C', '模型D', '模型E']
means = [87.3, 82.1, 91.5, 85.7, 88.9]
stds = [2.1, 3.4, 1.5, 2.8, 1.9]

x = np.arange(len(categories))
bars = ax.bar(x, means, 0.6, yerr=stds,
               capsize=4, error_kw=dict(elinewidth=1, capthick=1, color='#333'),
               color='#2166AC', edgecolor='white', linewidth=0.5, alpha=0.85)

ax.set_xlabel('模型', fontsize=13)
ax.set_ylabel('准确率 (%)', fontsize=13)
ax.set_title('各模型准确率（均值 ± 标准差）', fontsize=14, fontweight='bold')
ax.set_xticks(x)
ax.set_xticklabels(categories)
ax.grid(axis='y', linestyle='--', alpha=0.3)
ax.set_ylim(70, 100)
```

### 1.4 风格变体

| 变体 | 关键参数 | 适用场景 |
|-----|---------|---------|
| **简约** | 无边框 `edgecolor='none'`, 无网格 | 极简风格论文 |
| **详细** | 误差棒 + 数值标注 + 子图 | 实验结果表 |
| **对比色** | 蓝红对比 `['#2166AC', '#B2182B']` | A/B 对比 |
| **单色** | 同色不同透明度 `alpha=[0.4, 0.6, 0.8, 1.0]` | 强调程度差异 |

---

## 二、折线图（Line Chart）

### 2.1 多线对比

```python
fig, ax = plt.subplots(figsize=(7, 5))

epochs = np.arange(1, 51)
# 模拟 3 个模型的训练曲线
acc_1 = 92 - 75 * np.exp(-epochs/8) + np.random.normal(0, 0.8, len(epochs))
acc_2 = 90 - 70 * np.exp(-epochs/10) + np.random.normal(0, 1.0, len(epochs))
acc_3 = 88 - 68 * np.exp(-epochs/12) + np.random.normal(0, 1.2, len(epochs))

markers = ['o', 's', '^']
colors = ['#2166AC', '#D6604D', '#4DAF4A']
labels = ['模型A', '模型B', '模型C']

for i, (acc, marker, color, label) in enumerate(zip(
        [acc_1, acc_2, acc_3], markers, colors, labels)):
    ax.plot(epochs, acc, color=color, lw=2.0, marker=marker,
            markersize=4, markevery=5, label=label)

ax.set_xlabel('训练轮次 (Epoch)', fontsize=13)
ax.set_ylabel('验证准确率 (%)', fontsize=13)
ax.set_title('不同模型的训练曲线', fontsize=14, fontweight='bold')
ax.legend(loc='lower right', framealpha=0.8, edgecolor='gray')
ax.grid(True, linestyle='--', alpha=0.3)
ax.set_ylim(10, 98)
ax.tick_params(direction='in')
```

### 2.2 带置信区间的折线图

```python
fig, ax = plt.subplots(figsize=(7, 5))

x = np.linspace(0, 10, 100)
y_mean = 50 + 3 * np.sin(x) + 0.5 * x
y_std = 3 + 0.5 * np.sin(x * 0.5)
y_upper = y_mean + 1.96 * y_std
y_lower = y_mean - 1.96 * y_std

ax.plot(x, y_mean, color='#2166AC', lw=2.0, label='均值')
ax.fill_between(x, y_lower, y_upper, alpha=0.15, color='#2166AC', label='95% 置信区间')
ax.plot(x, y_upper, color='#2166AC', lw=0.8, linestyle='--', alpha=0.5)
ax.plot(x, y_lower, color='#2166AC', lw=0.8, linestyle='--', alpha=0.5)

ax.set_xlabel('时间', fontsize=13)
ax.set_ylabel('响应值', fontsize=13)
ax.set_title('带置信区间的趋势分析', fontsize=14, fontweight='bold')
ax.legend(loc='best', framealpha=0.8)
ax.grid(True, linestyle='--', alpha=0.3)
```

### 2.3 风格变体

| 变体 | 关键参数 | 适用场景 |
|-----|---------|---------|
| **简约** | `marker='none'`, 无网格 | 趋势展示 |
| **详细** | 标记每 N 个点 + 置信区间 | 实验曲线 |
| **对比色** | 每条线不同颜色 + 不同标记 | 多方法对比 |
| **单色** | 同色不同线型 `['-', '--', '-.', ':']` | 需黑白打印 |

### 2.4 线型与标记组合参考

| 线型 | linestyle | 标记 | marker | 场景 |
|-----|----------|------|--------|------|
| 实线 | `'-'` | 圆 | `'o'` | 主要数据 |
| 虚线 | `'--'` | 方块 | `'s'` | 对照组 |
| 点划线 | `'-.'` | 三角 | `'^'` | 辅助数据 |
| 点线 | `':'` | 菱形 | `'D'` | 基准线 |
| 无线 | `'None'` | 无 | `'none'` | 仅标记点 |

---

## 三、散点图（Scatter Chart）

### 3.1 基础散点图 + 回归线

```python
fig, ax = plt.subplots(figsize=(7, 5))

np.random.seed(42)
x = np.random.normal(50, 15, 150)
y = 0.8 * x + 10 + np.random.normal(0, 8, 150)

# 散点
ax.scatter(x, y, c='#2166AC', s=30, alpha=0.5,
          edgecolors='white', linewidths=0.3, label='样本点')

# 回归线
z = np.polyfit(x, y, 1)
p = np.poly1d(z)
x_line = np.linspace(x.min(), x.max(), 100)
ax.plot(x_line, p(x_line), color='#D6604D', lw=2, linestyle='--',
        label=f'$y = {z[0]:.2f}x + {z[1]:.2f}$')

# R² 值
from scipy import stats
slope, intercept, r_value, p_value, std_err = stats.linregress(x, y)
ax.text(0.05, 0.92, f'$R^2 = {r_value**2:.3f}$',
        transform=ax.transAxes, fontsize=12,
        bbox=dict(boxstyle='round,pad=0.3', facecolor='white', alpha=0.8))

ax.set_xlabel('特征 X', fontsize=13)
ax.set_ylabel('目标值 Y', fontsize=13)
ax.set_title('特征与目标值的线性关系', fontsize=14, fontweight='bold')
ax.legend(loc='best', framealpha=0.8)
ax.grid(True, linestyle='--', alpha=0.3)
```

### 3.2 聚类着色散点图

```python
fig, ax = plt.subplots(figsize=(7, 5))

np.random.seed(42)
# 3 组聚类数据
cluster_colors = ['#2166AC', '#D6604D', '#4DAF4A']
cluster_labels = ['类别A', '类别B', '类别C']
centers = [(20, 30), (50, 60), (80, 40)]

for i, (cx, cy) in enumerate(centers):
    x = np.random.normal(cx, 10, 50)
    y = np.random.normal(cy, 10, 50)
    ax.scatter(x, y, c=cluster_colors[i], s=30, alpha=0.6,
              edgecolors='white', linewidths=0.3, label=cluster_labels[i])

ax.set_xlabel('特征维度 1', fontsize=13)
ax.set_ylabel('特征维度 2', fontsize=13)
ax.set_title('聚类分析结果', fontsize=14, fontweight='bold')
ax.legend(loc='best', framealpha=0.8)
ax.grid(True, linestyle='--', alpha=0.3)
```

### 3.3 风格变体

| 变体 | 关键参数 | 适用场景 |
|-----|---------|---------|
| **简约** | 无回归线、无标注 | 纯分布展示 |
| **详细** | 回归线 + R² + 置信椭圆 | 统计分析 |
| **对比色** | 每组聚类不同颜色 | 聚类/分类 |
| **单色** | 同色不同 alpha | 密度展示 |

---

## 四、热力图（Heatmap）

### 4.1 相关性矩阵

```python
fig, ax = plt.subplots(figsize=(7, 6))

feature_names = ['准确率', '召回率', 'F1值', '训练时间', '参数量']
# 模拟相关性矩阵
corr_matrix = np.array([
    [ 1.00,  0.85,  0.92, -0.45, -0.62],
    [ 0.85,  1.00,  0.88, -0.38, -0.55],
    [ 0.92,  0.88,  1.00, -0.50, -0.68],
    [-0.45, -0.38, -0.50,  1.00,  0.73],
    [-0.62, -0.55, -0.68,  0.73,  1.00],
])

im = ax.imshow(corr_matrix, cmap='RdBu_r', vmin=-1, vmax=1, aspect='equal')
ax.set_xticks(np.arange(len(feature_names)))
ax.set_yticks(np.arange(len(feature_names)))
ax.set_xticklabels(feature_names, fontsize=11, rotation=30, ha='right')
ax.set_yticklabels(feature_names, fontsize=11)

# 格内数值
for i in range(len(feature_names)):
    for j in range(len(feature_names)):
        val = corr_matrix[i, j]
        text_color = 'white' if abs(val) > 0.7 else 'black'
        ax.text(j, i, f'{val:.2f}', ha='center', va='center',
                fontsize=10, color=text_color, fontweight='bold' if abs(val) > 0.7 else 'normal')

ax.set_title('特征相关性矩阵', fontsize=14, fontweight='bold', pad=10)
cbar = fig.colorbar(im, ax=ax, shrink=0.8)
cbar.set_label('皮尔逊相关系数', fontsize=11, labelpad=10)
```

### 4.2 混淆矩阵

```python
fig, ax = plt.subplots(figsize=(7, 6))

class_names = ['体育', '财经', '娱乐', '科技', '教育']
# 模拟混淆矩阵
conf_matrix = np.array([
    [85,  3,  2,  5,  1],
    [ 4, 78,  6,  3,  2],
    [ 1,  5, 82,  4,  3],
    [ 6,  2,  3, 80,  4],
    [ 2,  3,  4,  5, 76],
])

# 归一化（按行）
conf_norm = conf_matrix / conf_matrix.sum(axis=1, keepdims=True)

im = ax.imshow(conf_norm, cmap='Blues', vmin=0, vmax=1, aspect='equal')
ax.set_xticks(np.arange(len(class_names)))
ax.set_yticks(np.arange(len(class_names)))
ax.set_xticklabels(class_names, fontsize=11)
ax.set_yticklabels(class_names, fontsize=11)

# 格内显示原始值 + 归一化值
for i in range(len(class_names)):
    for j in range(len(class_names)):
        text_color = 'white' if conf_norm[i, j] > 0.5 else 'black'
        ax.text(j, i, f'{conf_matrix[i, j]}\n({conf_norm[i, j]:.1%})',
                ha='center', va='center', fontsize=9, color=text_color)

ax.set_xlabel('预测类别', fontsize=13, labelpad=8)
ax.set_ylabel('真实类别', fontsize=13, labelpad=8)
ax.set_title('文本分类混淆矩阵', fontsize=14, fontweight='bold', pad=10)
cbar = fig.colorbar(im, ax=ax, shrink=0.8)
cbar.set_label('归一化值', fontsize=11)
```

### 4.3 风格变体

| 变体 | cmap | 适用场景 |
|-----|------|---------|
| **发散型** | `RdBu_r`, `bwr`, `coolwarm` | 相关性（正负值） |
| **单色渐变** | `Blues`, `Reds`, `Greens` | 混淆矩阵、计数 |
| **perceptual** | `viridis`, `plasma` | 通用连续值 |
| **自定义** | LinearSegmentedColormap | 特殊需求 |

---

## 五、箱线图（Boxplot）

### 5.1 多组对比箱线图

```python
fig, ax = plt.subplots(figsize=(7, 5))

np.random.seed(42)
methods = ['基线模型', '模型A', '模型B', '模型C', '模型D']
data = [
    np.random.normal(72, 8, 200),
    np.random.normal(78, 6, 200),
    np.random.normal(85, 5, 200),
    np.random.normal(83, 7, 200),
    np.random.normal(88, 4, 200),
]

bp = ax.boxplot(data, labels=methods, patch_artist=True, widths=0.5,
                medianprops=dict(color='black', linewidth=1.5),
                whiskerprops=dict(linewidth=1.0, color='#555'),
                capprops=dict(linewidth=1.0, color='#555'),
                flierprops=dict(marker='o', markersize=3, alpha=0.4, markerfacecolor='#999'))

# 填充颜色
box_colors = ['#F4A582', '#92C5DE', '#2166AC', '#4393C3', '#08306B']
for patch, color in zip(bp['boxes'], box_colors):
    patch.set_facecolor(color)
    patch.set_alpha(0.7)
    patch.set_edgecolor('#333')

# 均值标记（可选）
means = [np.mean(d) for d in data]
ax.scatter(range(1, len(means)+1), means, marker='D', color='#D62728',
           s=30, zorder=5, label='均值')

ax.set_xlabel('模型', fontsize=13, labelpad=8)
ax.set_ylabel('准确率 (%)', fontsize=13, labelpad=8)
ax.set_title('各模型准确率分布对比', fontsize=14, fontweight='bold')
ax.legend(loc='upper left', fontsize=10, framealpha=0.8)
ax.grid(axis='y', linestyle='--', alpha=0.3)
ax.set_ylim(50, 105)
ax.tick_params(direction='in')
```

### 5.2 风格变体

| 变体 | 关键参数 | 适用场景 |
|-----|---------|---------|
| **简约** | 无均值标记、无填充色 | 基本分布 |
| **详细** | 均值 + 中位数 + 显著性标注 | 统计对比 |
| **对比色** | 每组不同颜色填充 | 直观区分 |
| **单色** | 同色不同 alpha | 简洁统一 |

---

## 六、子图排列（Subplot Layout）

### 6.1 2×2 布局

```python
fig, axes = plt.subplots(2, 2, figsize=(8, 7))
plt.subplots_adjust(hspace=0.35, wspace=0.3)
sub_labels = ['a', 'b', 'c', 'd']

for idx, ax in enumerate(axes.flat):
    ax.set_title(f'({sub_labels[idx]})', fontsize=13, fontweight='bold', loc='left')
    ax.tick_params(direction='in')
    ax.grid(True, linestyle='--', alpha=0.3)

# 在各子图中填充具体内容...
# axes[0, 0]: 柱状图
# axes[0, 1]: 折线图
# axes[1, 0]: 散点图
# axes[1, 1]: 热力图

fig.suptitle('实验结果综合展示', fontsize=16, fontweight='bold', y=0.98)
```

### 6.2 1×3 布局

```python
fig, axes = plt.subplots(1, 3, figsize=(12, 4))
plt.subplots_adjust(wspace=0.3)
sub_labels = ['a', 'b', 'c']

for idx, ax in enumerate(axes):
    ax.set_title(f'({sub_labels[idx]})', fontsize=13, fontweight='bold', loc='left')
    ax.tick_params(direction='in')

fig.suptitle('三组实验对比', fontsize=16, fontweight='bold', y=1.02)
```

### 6.3 2×3 布局

```python
fig, axes = plt.subplots(2, 3, figsize=(12, 8))
plt.subplots_adjust(hspace=0.35, wspace=0.3)
sub_labels = ['a', 'b', 'c', 'd', 'e', 'f']

for idx, ax in enumerate(axes.flat):
    ax.set_title(f'({sub_labels[idx]})', fontsize=12, fontweight='bold', loc='left')
    ax.tick_params(direction='in')

fig.suptitle('六组实验结果', fontsize=16, fontweight='bold', y=0.98)
```

### 6.4 不等分布局

```python
# 左大右小布局
fig = plt.figure(figsize=(10, 5))
gs = fig.add_gridspec(2, 3, hspace=0.35, wspace=0.3)

ax_main = fig.add_subplot(gs[:, 0:2])    # 占左侧 2/3
ax_top = fig.add_subplot(gs[0, 2])         # 右上
ax_bottom = fig.add_subplot(gs[1, 2])      # 右下

ax_main.set_title('(a) 主图', fontsize=13, fontweight='bold', loc='left')
ax_top.set_title('(b)', fontsize=13, fontweight='bold', loc='left')
ax_bottom.set_title('(c)', fontsize=13, fontweight='bold', loc='left')
```

### 6.5 子图间距参考

| 布局 | hspace | wspace | 整体 figsize |
|-----|--------|--------|-------------|
| 1×2 | — | 0.3 | (10, 4) |
| 2×2 | 0.35 | 0.3 | (8, 7) |
| 1×3 | — | 0.3 | (12, 4) |
| 2×3 | 0.4 | 0.3 | (12, 8) |
| 3×3 | 0.45 | 0.35 | (12, 10) |

---

## 七、常见参数速查

### 通用参数

```python
figsize      # 图表尺寸，如 (7, 5)
dpi          # 分辨率，标准 300
facecolor    # 背景色，默认 'white'
tight_layout # 自动调整布局

# 字体
fontsize     # 字号，标题 14、标签 13、刻度 11、图例 11
fontweight   # 'normal', 'bold'

# 颜色
color        # 单色，如 '#2166AC'
alpha        # 透明度 0-1
cmap         # colormap 名称

# 线条
linewidth    # 线宽 pt
linestyle    # '-', '--', '-.', ':'

# 标记
marker       # 'o', 's', '^', 'D', '+', 'none'
markersize   # 标记大小 pt
markevery    # 每隔 N 个点显示标记
```

### 各图表类型特有参数

| 图表 | 参数 | 说明 |
|-----|------|------|
| 柱状图 | width | 柱宽 |
| 柱状图 | yerr / xerr | 误差棒 |
| 柱状图 | edgecolor | 柱边框色 |
| 折线图 | lw | 线宽 |
| 折线图 | markevery | 标记间隔 |
| 散点图 | s | 标记面积 |
| 热力图 | cmap | 颜色映射 |
| 热力图 | vmin/vmax | 值范围 |
| 箱线图 | widths | 箱体宽度 |
| 箱线图 | patch_artist | 是否填充颜色 |
