# 中文字体在 matplotlib 中的完整配置指南

> 解决中文学术图表中字体乱码、方框、排版不美观的问题。
> 涵盖 Windows / macOS / Linux 三平台，含完整 rcParams 配置。

---

## 一、核心字体配置（必须放在所有绑图代码之前）

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import matplotlib.font_manager as fm

# ============ 方法 1：rcParams 全局设置（推荐） ============
plt.rcParams['font.sans-serif'] = [
    'SimHei',               # 黑体 — Windows 首选
    'Microsoft YaHei',      # 微软雅黑 — Windows 备选
    'STHeiti',               # 华文黑体 — macOS 首选
    'PingFang SC',           # 苹方 — macOS 备选
    'WenQuanYi Micro Hei',   # 文泉驿微米黑 — Linux 首选
    'Noto Sans CJK SC',      # 思源黑体 — 跨平台
    'Arial Unicode MS',      # Arial Unicode — macOS 兜底
    'DejaVu Sans',           # 最终兜底（不支持中文，仅支持英文）
]
plt.rcParams['axes.unicode_minus'] = False  # 解决负号 '-' 显示为方框

# ============ 方法 2：手动检测可用字体（更可靠） ============
def setup_chinese_font():
    """自动检测系统中可用的中文字体并设置"""
    # 按优先级排列的中文字体列表
    chinese_fonts = [
        # Windows
        'SimHei',                    # 黑体
        'Microsoft YaHei',           # 微软雅黑
        'SimSun',                    # 宋体
        'KaiTi',                     # 楷体
        'FangSong',                  # 仿宋
        # macOS
        'STHeiti',                   # 华文黑体
        'PingFang SC',               # 苹方
        'STSong',                    # 华文宋体
        'STKaiti',                   # 华文楷体
        'Hiragino Sans GB',          # 冬青黑体
        # Linux
        'WenQuanYi Micro Hei',       # 文泉驿微米黑
        'WenQuanYi Zen Hei',         # 文泉驿正黑
        'Noto Sans CJK SC',          # 思源黑体（简体）
        'Noto Sans CJK SC Regular',  # 思源黑体（变体名）
        'AR PL UMing CN',            # 文鼎明体
        'AR PL UKai CN',             # 文鼎楷体
        'Droid Sans Fallback',       # Android 兜底
    ]
    
    # 获取系统已安装的字体名称集合
    available = set(f.name for f in fm.fontManager.ttflist)
    
    # 按优先级找到第一个可用的中文字体
    for font_name in chinese_fonts:
        if font_name in available:
            plt.rcParams['font.sans-serif'] = [font_name] + plt.rcParams.get('font.sans-serif', [])
            print(f"[FigMirror-CN] 已设置中文字体: {font_name}")
            return font_name
    
    print("[FigMirror-CN] ⚠️ 警告: 未检测到中文字体，中文标注可能显示为方框")
    print("[FigMirror-CN] 建议安装: WenQuanYi Micro Hei (Linux) 或 Noto Sans CJK SC")
    return None

# 执行字体检测
current_font = setup_chinese_font()
```

---

## 二、三平台字体对照表

### Windows

| 字体名称 | 英文名 | 字体文件 | 适用场景 | 推荐度 |
|---------|--------|---------|---------|-------|
| 黑体 | SimHei | `simhei.ttf` | 标题、坐标轴标签、正文标注 | ⭐⭐⭐⭐⭐ |
| 微软雅黑 | Microsoft YaHei | `msyh.ttc` | 正文标注、图表标题 | ⭐⭐⭐⭐ |
| 宋体 | SimSun | `simsun.ttc` | 数据密集的图表、表格 | ⭐⭐⭐ |
| 楷体 | KaiTi | `simkai.ttf` | 人文社科、书法风格 | ⭐⭐ |
| 仿宋 | FangSong | `simfang.ttf` | 古典文献、传统论文 | ⭐⭐ |

### macOS

| 字体名称 | 英文名 | 字体文件 | 适用场景 | 推荐度 |
|---------|--------|---------|---------|-------|
| 华文黑体 | STHeiti | 系统内置 | 标题、坐标轴标签 | ⭐⭐⭐⭐⭐ |
| 苹方 | PingFang SC | 系统内置 | 正文标注、UI 风格 | ⭐⭐⭐⭐ |
| 华文宋体 | STSong | 系统内置 | 传统学术感 | ⭐⭐⭐ |
| 华文楷体 | STKaiti | 系统内置 | 人文风格 | ⭐⭐ |
| 冬青黑体 | Hiragino Sans GB | 系统内置 | 正文标注 | ⭐⭐⭐⭐ |

### Linux

| 字体名称 | 英文名 | 安装方式 | 适用场景 | 推荐度 |
|---------|--------|---------|---------|-------|
| 文泉驿微米黑 | WenQuanYi Micro Hei | `apt install fonts-wqy-microhei` | 全场景首选 | ⭐⭐⭐⭐⭐ |
| 文泉驿正黑 | WenQuanYi Zen Hei | `apt install fonts-wqy-zenhei` | 正文标注 | ⭐⭐⭐⭐ |
| 思源黑体 | Noto Sans CJK SC | `apt install fonts-noto-cjk` | 全场景 | ⭐⭐⭐⭐⭐ |
| 文鼎明体 | AR PL UMing CN | `apt install fonts-arphic-uming` | 传统学术 | ⭐⭐⭐ |
| 文鼎楷体 | AR PL UKai CN | `apt install fonts-arphic-ukai` | 人文风格 | ⭐⭐ |
| Droid Sans Fallback | Droid Sans Fallback | `apt install fonts-droid-fallback` | 兜底 | ⭐⭐ |

---

## 三、字体选择场景指南

### 3.1 宋体 vs 黑体 vs 楷体

| 特性 | 黑体 (SimHei) | 宋体 (SimSun) | 楷体 (KaiTi) |
|-----|--------------|---------------|-------------|
| 笔画粗细 | 均匀粗 | 横细竖粗 | 有顿有挫 |
| 字间距 | 较宽 | 较窄 | 中等 |
| 远距离可读性 | 最好 | 好 | 一般 |
| 学术正式感 | 强 | 最强 | 一般 |
| 适用学科 | 理工 | 文史哲 | 人文 |
| 推荐场景 | 理工论文图表 | 数据密集图表 | 人文社科论文 |

### 3.2 按学科推荐

| 学科领域 | 推荐字体 | 理由 |
|---------|---------|------|
| 计算机科学 | SimHei（黑体） | 清晰、现代、标准 |
| 数学/统计 | SimHei + Times New Roman（公式） | 数学符号兼容 |
| 物理/化学 | SimHei | 符号多，需要清晰 |
| 生物/医学 | SimHei | 术语清晰 |
| 经济/管理 | SimHei 或 SimSun | 看期刊要求 |
| 文学/历史 | KaiTi（楷体） | 人文气质 |
| 法学/政治 | SimSun（宋体） | 正式、庄重 |
| 教育/心理 | SimHei 或 SimSun | 灵活 |

---

## 四、数学符号与公式字体

```python
# ============ 数学字体配置 ============

# 方案 A：使用 STIX 字体（推荐，学术最常用）
plt.rcParams['mathtext.fontset'] = 'stix'
plt.rcParams['mathtext.rm'] = 'STIXGeneral'        # 数学正文
plt.rcParams['mathtext.it'] = 'STIXGeneral:italic'   # 数学斜体
plt.rcParams['mathtext.bf'] = 'STIXGeneral:bold'     # 数学粗体

# 方案 B：使用 Computer Modern（LaTeX 经典字体）
# plt.rcParams['mathtext.fontset'] = 'cm'

# 方案 C：如果需要与论文字体完全一致
# plt.rcParams['mathtext.fontset'] = 'custom'
# plt.rcParams['mathtext.rm'] = 'Times New Roman'
# plt.rcParams['mathtext.it'] = 'Times New Roman:italic'
# plt.rcParams['mathtext.bf'] = 'Times New Roman:bold'

# ============ 常见数学标注示例 ============
# 中文 + 数学混排（使用 raw string r'...'）
ax.set_xlabel(r'损失值 $L$')                           # 变量
ax.set_xlabel(r'准确率 $A$ (%)')                       # 百分比
ax.set_title(r'$f(x) = \frac{1}{1+e^{-x}}$')         # 复杂公式
ax.set_ylabel(r'概率密度 $p(x|\theta)$')              # 条件概率
ax.annotate(r'$R^2$ = 0.95', xy=(50, 50))           # 注释中嵌公式
ax.set_xlabel(r'温度 $T$ (K, $T=273+\Delta T$)')     # 混合标注
```

---

## 五、完整 rcParams 配置模板

```python
import matplotlib.pyplot as plt

# ============ 字体 ============
plt.rcParams['font.family'] = 'sans-serif'
plt.rcParams['font.sans-serif'] = ['SimHei', 'Microsoft YaHei', 'WenQuanYi Micro Hei',
                                   'Noto Sans CJK SC', 'PingFang SC', 'DejaVu Sans']
plt.rcParams['font.size'] = 12
plt.rcParams['axes.unicode_minus'] = False

# ============ 数学字体 ============
plt.rcParams['mathtext.fontset'] = 'stix'

# ============ 字号 ============
plt.rcParams['font.size'] = 12               # 全局默认
plt.rcParams['figure.titlesize'] = 16        # 图表总标题
plt.rcParams['axes.titlesize'] = 14          # 子图标题
plt.rcParams['axes.labelsize'] = 13          # 坐标轴标签
plt.rcParams['xtick.labelsize'] = 11         # x 轴刻度
plt.rcParams['ytick.labelsize'] = 11         # y 轴刻度
plt.rcParams['legend.fontsize'] = 11          # 图例
plt.rcParams['legend.title_fontsize'] = 12    # 图例标题

# ============ 线宽 ============
plt.rcParams['lines.linewidth'] = 2.0         # 数据线
plt.rcParams['lines.markersize'] = 6          # 标记大小
plt.rcParams['axes.linewidth'] = 1.0          # 坐标轴线宽
plt.rcParams['grid.linewidth'] = 0.5          # 网格线宽

# ============ 刻度 ============
plt.rcParams['xtick.direction'] = 'in'         # 刻度朝内
plt.rcParams['ytick.direction'] = 'in'
plt.rcParams['xtick.major.size'] = 4          # 主刻度长度
plt.rcParams['ytick.major.size'] = 4
plt.rcParams['xtick.minor.size'] = 2          # 次刻度长度
plt.rcParams['ytick.minor.size'] = 2
plt.rcParams['xtick.major.width'] = 0.8        # 主刻度线宽
plt.rcParams['ytick.major.width'] = 0.8
plt.rcParams['xtick.minor.width'] = 0.5        # 次刻度线宽
plt.rcParams['ytick.minor.width'] = 0.5

# ============ 图例 ============
plt.rcParams['legend.framealpha'] = 0.8       # 图例背景透明度
plt.rcParams['legend.edgecolor'] = 'gray'      # 图例边框颜色
plt.rcParams['legend.fancybox'] = False         # 图例不用圆角

# ============ 保存 ============
plt.rcParams['savefig.dpi'] = 300
plt.rcParams['savefig.bbox'] = 'tight'
plt.rcParams['savefig.pad_inches'] = 0.1
plt.rcParams['savefig.facecolor'] = 'white'
```

---

## 六、字号规范速查表

### 中文学术论文推荐字号（pt）

| 元素 | 最小值 | 推荐值 | 最大值 | 说明 |
|-----|-------|-------|-------|------|
| 图表标题 | 13 | 14 | 16 | 加粗 |
| 子图标注 (a, b, c) | 11 | 12-14 | 16 | 加粗，左上角 |
| 坐标轴标签 | 11 | 12-13 | 14 | 常规或加粗 |
| 刻度标签 | 9 | 10-11 | 12 | 常规 |
| 图例文字 | 9 | 10-11 | 12 | 常规 |
| 数据标注 | 8 | 9-10 | 11 | 常规 |
| 注释文字 | 8 | 9 | 10 | 常规或斜体 |
| colorbar 标签 | 10 | 11 | 12 | 常规 |
| colorbar 刻度 | 9 | 10 | 11 | 常规 |

### 按图表尺寸调整

| 图表尺寸 (inch) | 标题 | 轴标签 | 刻度 | 图例 |
|----------------|------|-------|------|------|
| 3.5 × 3（小图） | 12 | 10 | 8 | 8 |
| 5 × 4（中图） | 13 | 11 | 9 | 9 |
| 7 × 5（标准） | 14 | 12-13 | 10-11 | 10-11 |
| 10 × 8（大图） | 16 | 14 | 12 | 12 |

---

## 七、常见问题与解决方案

### Q1：中文显示为方框 □□□

**原因**：系统中没有安装 matplotlib 能识别的中文字体。

**解决方案**：
```python
# 1. 检查可用的中文字体
import matplotlib.font_manager as fm
chinese_available = [f.name for f in fm.fontManager.ttflist
                     if any(c in f.name for c in ['Hei', 'Song', 'Kai', 'Fang',
                                                    'Noto', 'WenQuan', 'PingFang',
                                                    'STHeiti', 'Hiragino'])]
print("可用中文字体:", chinese_available)

# 2. 如果列表为空，安装字体：
# Linux: sudo apt install fonts-wqy-microhei fonts-noto-cjk
# 安装后需要清除 matplotlib 字体缓存：
# rm -rf ~/.cache/matplotlib
```

### Q2：负号显示为方框

**原因**：默认字体（如 DejaVu Sans）的 unicode_minus 设置不对。

**解决方案**：
```python
plt.rcParams['axes.unicode_minus'] = False
```

### Q3：字体安装后 matplotlib 仍不识别

**原因**：matplotlib 缓存了旧的字体列表。

**解决方案**：
```python
# 方法 1：删除缓存（推荐）
import matplotlib
import os
cache_dir = matplotlib.get_cachedir()
print(f"缓存目录: {cache_dir}")
# 手动删除缓存目录后重启 Python

# 方法 2：强制重建字体列表
fm._load_fontmanager(try_read_cache=False)
```

### Q4：混合中英文排版不一致

**原因**：matplotlib 对中英文使用不同字体渲染。

**解决方案**：
```python
# 同时指定中文和英文字体
plt.rcParams['font.sans-serif'] = [
    'SimHei',           # 中文
    'Arial',            # 英文
    'DejaVu Sans',      # 兜底
]
# matplotlib 会自动用 sans-serif 列表中的第一个匹配字体渲染每个字符
```

### Q5：LaTeX 公式渲染与字体冲突

**解决方案**：
```python
# 如果使用 mathtext.fontset='stix' 但中文也变成了 STIX 字体
# 确保中文配置在 mathtext 配置之后
plt.rcParams['mathtext.fontset'] = 'stix'
plt.rcParams['font.sans-serif'] = ['SimHei'] + plt.rcParams['font.sans-serif']
plt.rcParams['axes.unicode_minus'] = False
```
