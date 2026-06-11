# 图表生成后检查清单（QA Checklist）

> 每次生成图表后，Agent 必须逐项检查以下清单。
> 任何一项不通过，必须修改后重新检查。

---

## 一、字体检查（最关键）

- [ ] **中文字体配置完整**：fallback 链 ≥ 3 级（SimHei → 备选 → 兜底）
- [ ] **axes.unicode_minus = False** 已设置（负号不会显示为方框）
- [ ] **matplotlib.use('Agg')** 已声明（确保无显示环境可运行）
- [ ] **setup_chinese_font() 函数存在**（或等效的字体检测逻辑）
- [ ] **无中文字符方框化风险**：代码中使用的所有中文字符都能被已配置字体渲染
- [ ] **数学符号字体正确**：`mathtext.fontset` 已配置（推荐 'stix'）

**检查方法**：
```python
# 检查当前生效的中文字体
import matplotlib.pyplot as plt
print(plt.rcParams['font.sans-serif'])
# 检查是否包含至少一个中文字体
chinese_fonts = ['SimHei', 'Microsoft YaHei', 'WenQuanYi', 'Noto', 'PingFang', 'STHeiti']
has_chinese = any(f in str(plt.rcParams['font.sans-serif']) for f in chinese_fonts)
print(f"有中文字体: {has_chinese}")
```

---

## 二、配色检查

- [ ] **配色方案已明确**：使用了 `color-palettes.md` 中的方案，或从参考图提取了具体的 hex 值
- [ ] **颜色数量合理**：数据系列数与颜色数匹配（不超过实际需要）
- [ ] **黑白打印兼容**（可选）：如果图表需要打印，检查颜色转为灰度后是否仍可区分
- [ ] **色盲友好**（可选）：如果需要色盲友好，使用 Palette 5（对比色系）
- [ ] **背景为白色**：`fig.patch.set_facecolor('white')`, `ax.set_facecolor('white')`
- [ ] **网格颜色低对比**：`alpha=0.3`, color='gray'

**检查方法**：
```python
# 检查颜色是否定义
assert 'COLORS' in globals() or colors are explicitly specified in plot calls
# 检查是否有超过 10 种颜色（可能太多）
assert len(COLORS) <= 10 or len(actual_colors_used) <= 10
```

---

## 三、线宽与标记检查

- [ ] **折线图线宽**：1.5-2.5 pt（主数据线），0.8-1.2 pt（辅助线）
- [ ] **散点图标记大小**：`s=20-80` 或 `markersize=5-8`
- [ ] **柱状图边框**：`edgecolor='white'`, `linewidth=0.5`（可选）
- [ ] **网格线宽度**：0.3-0.5 pt
- [ ] **坐标轴线宽**：0.8-1.0 pt
- [ ] **标记与参考图一致**（如有参考图）：标记形状、大小匹配

---

## 四、坐标轴检查

- [ ] **刻度方向**：`direction='in'`（学术图标准，朝内）
- [ ] **刻度线长度**：主刻度 4pt，次刻度 2pt
- [ ] **坐标轴标签**：中文、字号 12-13pt、labelpad ≥ 5
- [ ] **刻度标签**：字号 10-11pt、无重叠
- [ ] **Y 轴从零开始**（柱状图必须）
- [ ] **Y 轴有上留白**：`ylim` 的最大值 > 数据最大值（约 5-10%）
- [ ] **无裸科学记数法**：大数字使用刻度格式化（如 `1e5 → 100k`）

**坐标轴格式化示例**：
```python
# 避免科学记数法
ax.ticklabel_format(style='plain', axis='both')
# 或使用千分位分隔
ax.yaxis.set_major_formatter(plt.FuncFormatter(lambda x, p: f'{x:,.0f}'))
# 或使用 K/M 后缀
ax.yaxis.set_major_formatter(plt.FuncFormatter(lambda x, p: f'{x/1000:.0f}K'))
```

---

## 五、图例检查

- [ ] **图例位置合理**：不遮挡数据、不超出图表边界
- [ ] **图例文字清晰**：中文、字号 10-11pt
- [ ] **图例样式统一**：`framealpha=0.8`, `edgecolor='gray'`, `fancybox=False`
- [ ] **图例项与数据系列一一对应**：数量和名称正确
- [ ] **多系列时图例放图外**（可选）：使用 `bbox_to_anchor` 避免遮挡

---

## 六、子图检查（仅子图）

- [ ] **子图间距合理**：`hspace=0.3-0.45`, `wspace=0.25-0.35`
- [ ] **子图标注 (a, b, c)**：左上角、加粗、字号 12-14pt
- [ ] **各子图字体大小一致**
- [ ] **共享轴正确设置**（如需要）：`sharex=True`, `sharey=True`
- [ ] **无子图内容超出边界**

---

## 七、输出文件检查

- [ ] **DPI ≥ 300**：`savefig(dpi=300)` 或更高
- [ ] **bbox_inches='tight'** 已设置
- [ ] **pad_inches 合理**：0.05-0.15（0 则完全裁切）
- [ ] **facecolor='white'** 已设置
- [ ] **transparent=False** 已设置（除非用户要求透明背景）
- [ ] **文件扩展名正确**：`.png`
- [ ] **文件名有意义**：如 `figmirror_cn_bar_20260611.png`
- [ ] **plt.close(fig)** 已调用（防止内存泄漏）
- [ ] **代码可直接运行**：无未定义变量、无语法错误

---

## 八、禁止事项检查（硬性规则）

- [ ] ❌ **未使用 seaborn**（仅 matplotlib）
- [ ] ❌ **未使用 3D**（无 mplot3d）
- [ ] ❌ **未使用 plt.show()**（用 savefig）
- [ ] ❌ **未使用 Jupyter magic**（无 %matplotlib）
- [ ] ❌ **未调用外部 API/网络请求**
- [ ] ❌ **无深色/渐变/图片背景**
- [ ] ❌ **标题和标签中无 emoji**
- [ ] ❌ **无交互式组件**（无 slider/button）

---

## 九、代码质量检查

- [ ] **代码结构清晰**：按 字体配置→全局设置→数据→绑图→标注→保存 分段
- [ ] **注释充分**：关键步骤有中文注释
- [ ] **变量命名有意义**：避免 x1, y2 这种无意义名称
- [ ] **import 完整**：matplotlib, numpy 等必要库已导入
- [ ] **Agg 后端设置在 import 之后立即执行**
- [ ] **无冗余代码**：没有注释掉的废代码块

---

## 十、最终确认

生成图表前，Agent 应向用户输出以下摘要：

```
✅ FigMirror-CN 质量检查通过

【图表类型】{type}
【尺寸】{width} × {height} inch | DPI: 300
【字体】{font_name}（检测到可用中文字体）
【配色】{palette_name}（{n} 色）
【线宽】{linewidth} pt
【刻度方向】inward
【图例位置】{legend_position}

【输出文件】
  📊 {png_path}
  📝 {py_path}

【备注】{notes，如：参考图中绿色无法精确提取，已使用最接近的 #4DAF4A 替代}
```
