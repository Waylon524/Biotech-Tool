# Multi-row Image Gel Chromatography Analysis System · 多行图像凝胶层析分析系统

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](../LICENSE)

[English](#english) | [中文](#中文)

---

## English

Turn photos of gel chromatography collection tubes into elution curves. The tool runs from a single HTML file and processes photos locally in the browser. Download the file and open it in a modern browser to work offline. The interface uses Chinese labels, with their English descriptions below. [Downloadable HTML file](Multi-slice%20Tomography%20Image%20Analysis%20System.html)

### Workflow

1. **Import photos.** Select or drop multiple images, with one row of tubes per image. A batch is sorted by filename in natural numeric order. Use the up and down buttons to put the rows in collection order. Tubes are numbered continuously from left to right across the rows.
2. **Mark each tube.** Drag one rectangle inside the central liquid area of each tube. Keep the rectangle within the liquid and clear of the meniscus, tube wall, and glare. Click an existing box or tube number, then drag again to replace that region. To remove it, use **Delete region** (删除选区). Enter the expected tube count for a row under **Check tube count** (核对管数) to catch missed boxes.
3. **Set the reference and x-axis.** Under **Analysis settings** (分析设置), choose the reference, moving average, and y-axis scale. Enter the measured volume per tube under **Elution volume** (洗脱体积) to switch the x-axis from tube numbers to mL. The volume collected before tube 1 can be entered separately.
4. **Generate and inspect.** Click **Generate elution curve** (生成洗脱曲线). Switch between **Color difference** (颜色差分) and **Raw RGB** (原始 RGB) using the same sampling regions. Click a candidate peak to highlight its range on the plot and inspect the peak tube and up to two neighboring tubes on either side.
5. **Export.** PNG saves the plot in the active mode with its legend. CSV records tube numbers, volumes when available, source filenames, sampling coordinates in source-image pixels, linearized RGB means, reference values, curve signals, and peak-range information. After changing a sampling box or analysis setting, regenerate the curve before exporting.

### Reference and image signals

| Reference setting | How it works |
| --- | --- |
| **Use specified blank tubes** (使用指定空白管) | Enter the known blank tube numbers, such as **1** if tube 1 was collected as a blank. The reference for each channel is the mean across the specified tubes. You can enter individual numbers and ranges, for example **1, 2, 58–60**. |
| **Estimate reference from images** (按图像估算参照) | Uses the 90th percentile of tube means separately for each channel as an estimate from the brighter end of the observed readings. |

The program converts the RGB pixel values to linear light and averages them within each sampling rectangle. For channel *c*, I<sub>c</sub> is the tube’s mean value and I<sub>0,c</sub> is the reference for that channel. The resulting quantity is a relative image signal.

```math
S_c = \log_{10}\!\left(\frac{I_{0,c}}{I_c}\right)
```

**Raw RGB** plots the individual channel signals. **Color difference** uses differences between those log-ratio signals. The default curves are:

| Curve | Channel-signal difference | Example component |
| --- | --- | --- |
| Blue | S<sub>R</sub> − S<sub>B</sub> | Blue Dextran |
| Red | S<sub>G</sub> − S<sub>R</sub> | Cytochrome c |
| Yellow | S<sub>B</sub> − S<sub>G</sub> | Riboflavin phosphate |

### Smoothing and peak review

You can turn smoothing off or choose a 3- or 5-tube moving average. With 3-tube smoothing, the point for tube *n* is the average of its own signal and those of its immediate neighbors. At the ends, the window uses the available tubes. Here *D* denotes the signal selected for a curve.

```math
\bar D_n = \frac{D_{n-1} + D_n + D_{n+1}}{3}
```

The plot keeps positive responses after smoothing. With normalization enabled, each curve is divided by its own maximum when that maximum is positive. CSV also includes the signed, unsmoothed signals. Use the original crops to interpret peaks that appear in more than one channel. If needed, open **Channels and peak search** (颜色通道与找峰) and set a tube-number interval for a curve, such as **12–30**. This restricts peak reporting while preserving the full plotted curve.

The peak range combines the neighboring tubes near the top of the curve with peak positions found by varying the smoothing window and by resampling the upper and lower portions of each selected rectangle. This range helps review broad or sampling-sensitive peaks.

### Elution volume

| Setting | Meaning |
| --- | --- |
| Volume per tube | The measured volume collected in each numbered tube, in mL. |
| Volume collected before tube 1 | The volume already collected when numbered fraction collection started, in mL. The volume axis starts here. |
| Void-volume marker | Optional. Select the curve whose reported peak represents the void volume V<sub>0</sub>. |
| Bed-volume marker | Optional. Select the curve for the fully permeating marker. The tool uses the elution volume at its reported peak as the bed-volume estimate V<sub>t</sub>. |

With a volume per tube entered, the table, plot, and CSV use the midpoint of each tube’s collection interval. For tube *n*, count from 1. V<sub>pre</sub> is the volume collected before tube 1, V<sub>tube</sub> is the volume per tube, and *N* is the total number of tubes.

```math
\begin{aligned}
V_n &= V_{\mathrm{pre}} + \left(n-\frac{1}{2}\right)V_{\mathrm{tube}},\\
V_{\mathrm{end}} &= V_{\mathrm{pre}} + N V_{\mathrm{tube}}.
\end{aligned}
```

For example, with 1.00 mL collected before tube 1 and 0.20 mL per tube, tube 5 collects 1.80–2.00 mL and is plotted at 1.90 mL. The axis ends at the end of collection for the last tube. Regular ticks follow a 2.00 mL grid from V<sub>pre</sub>. The endpoint is always labeled. When it falls less than 1.00 mL after the preceding regular tick, that tick is omitted. An endpoint on the regular grid is labeled once.

When both marker peaks are available and V<sub>t</sub> exceeds V<sub>0</sub>, the tool reports the inner volume V<sub>i</sub> as their difference.

```math
V_i = V_t - V_0
```

For comparable readings across photographs, keep lighting, exposure, and white balance consistent. Use the curves to compare elution trends and candidate peak positions, and use the source crops to check tube-wall artifacts and overlapping color responses.

**Implementation** · HTML, CSS, native JavaScript, and Canvas 2D.

---

## 中文

用分排拍摄的试管照片绘制凝胶层析洗脱曲线。工具以单文件 HTML 提供，照片读取、取样和绘图都在浏览器本地完成。下载后用现代浏览器打开即可离线使用。 [单文件 HTML](Multi-slice%20Tomography%20Image%20Analysis%20System.html)

### 操作步骤

1. **导入照片。** 批量选择或拖入图片，每张对应一排试管。同批照片按文件名自然排序，可用上移和下移按钮核对收集顺序。软件按各排从左到右连续编号。
2. **逐管框选。** 在每支试管的液体中央拖出一个矩形，避开管壁、液面弯月和反光。点击已有框或管号后，再拖一次即可重画，也可点**删除选区**。填写每排的**核对管数**可检查是否漏框。
3. **设置参照和横轴。** 在**分析设置**中选择参照方式、移动平均和纵轴。横轴默认显示管号。在**洗脱体积**里填入实测单管体积后，横轴可换算为 mL。若开始分管前已收集部分洗脱液，可以单独填入该体积。
4. **生成并核对。** 点**生成洗脱曲线**，可在**颜色差分**和**原始 RGB**之间切换，两种模式共用选区。点击候选峰会高亮峰区，并显示峰顶管及前后各最多两管的原图裁剪和取样框。
5. **导出结果。** PNG 保存当前模式的曲线和图例。CSV 记录管号、已换算的洗脱体积、照片文件名、取样框在原图上的像素坐标、线性 RGB 均值、参照值、曲线信号和峰区信息。改动采样框或分析设置后，重新生成曲线即可导出新结果。

### 空白参照与图像信号

| 参照方式 | 使用方法 |
| --- | --- |
| **使用指定空白管** | 输入已知空白管的管号。若实验以第 1 管为空白，可填 **1**。可输入多个管号或连续范围，例如 **1, 2, 58–60**。软件对指定空白管在各通道的读数分别取均值。 |
| **按图像估算参照** | 在每个通道分别取全部试管读数的第 90 百分位数，利用较亮一端的读数估算参照。 |

程序将框内 RGB 像素值转换为线性强度，再求各通道的均值。对于通道 *c*，I<sub>c</sub> 表示本管的通道均值，I<sub>0,c</sub> 表示对应通道的参照。计算所得为相对图像信号。

```math
S_c = \log_{10}\!\left(\frac{I_{0,c}}{I_c}\right)
```

**原始 RGB**显示各通道的对数图像信号。**颜色差分**使用这些信号之间的差值。默认曲线如下。

| 曲线 | 通道信号差值 | 用于辅助判读 |
| --- | --- | --- |
| 蓝色曲线 | S<sub>R</sub> − S<sub>B</sub> | 蓝色葡聚糖 |
| 红色曲线 | S<sub>G</sub> − S<sub>R</sub> | 细胞色素 C |
| 黄色曲线 | S<sub>B</sub> − S<sub>G</sub> | 核黄素磷酸钠 |

### 平滑与峰区判读

可关闭平滑，或使用 3 管、5 管移动平均。以 3 管为例，第 *n* 管的平滑值取前一管、本管、后一管的均值。首末两端按实际可用的管数取平均。式中的 *D* 表示该曲线选用的信号。

```math
\bar D_n = \frac{D_{n-1} + D_n + D_{n+1}}{3}
```

绘图时保留平滑后的正向信号。启用归一化后，有正峰的曲线分别除以自身的最大值。CSV 同时保留带正负号的未平滑信号。若同一峰在多条曲线中出现，可点击峰位回查试管原图，也可在**颜色通道与找峰**中指定某条曲线的候选管号范围，例如 **12–30**，完整曲线仍可用于对照。

峰区综合峰顶附近的高信号管，以及改变平滑窗口、在原采样框内分取上部和下部像素时得到的峰顶位置。宽峰或对取样位置较敏感的峰可结合这个范围判读。

### 洗脱体积

| 设置 | 含义 |
| --- | --- |
| 单管体积 | 每支编号试管实际收集的体积，单位为 mL。 |
| 分管前累计体积 | 开始收集第 1 管之前已收集的体积，单位为 mL，也是体积轴的起点。 |
| 外水体积标记物 | 可选。指定标记物曲线，取其峰顶对应的洗脱体积作为外水体积 V<sub>0</sub>。 |
| 柱床体积标识物 | 可选。指定全渗透标记物的曲线，以其峰顶对应的洗脱体积估算柱床体积 V<sub>t</sub>。 |

填入单管体积后，曲线、峰位表和 CSV 均以各管收集区间的中点表示洗脱体积。第 *n* 管从 1 开始计数，V<sub>pre</sub> 为分管前累计体积，V<sub>tube</sub> 为单管体积，*N* 为总管数。

```math
\begin{aligned}
V_n &= V_{\mathrm{pre}} + \left(n-\frac{1}{2}\right)V_{\mathrm{tube}},\\
V_{\mathrm{end}} &= V_{\mathrm{pre}} + N V_{\mathrm{tube}}.
\end{aligned}
```

例如，分管前累计体积为 1.00 mL、单管体积为 0.20 mL 时，第 5 管收集的区间为 1.80–2.00 mL，绘图位置为中点 1.90 mL。横轴右端对应最后一管收集结束时的累计体积。常规刻度从 V<sub>pre</sub> 起每隔 2.00 mL 设置，终点始终标出。终点距前一个常规刻度小于 1.00 mL 时，省略该常规刻度。终点与常规刻度重合时只标一次。

当两个标记物均检出峰位且 V<sub>t</sub> 大于 V<sub>0</sub> 时，软件以两者之差计算内水体积 V<sub>i</sub>。

```math
V_i = V_t - V_0
```

分排拍摄时尽量保持光照、曝光和白平衡一致。曲线适合比较洗脱趋势和候选峰位，原图裁剪可用于检查管壁反光和不同组分的颜色响应重叠。

**技术栈** · HTML、CSS、原生 JavaScript 和 Canvas 2D。

---

## License · 许可证

[MIT](../LICENSE)
