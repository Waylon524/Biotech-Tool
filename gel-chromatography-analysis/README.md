# Multi-row Image Gel Chromatography Analysis System

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](../LICENSE)

[English](#english) | [中文](#中文)

---

## English

Analyze photos of gel chromatography fractions in a standalone HTML file. Image processing and charting run locally in the browser, so the downloaded file works offline. On a wide screen, the photos and sampling regions appear on the left. The elution curves and analysis settings are on the right.

### Quick start

Download the HTML file from GitHub and open it in a modern browser. [Standalone HTML](Multi-slice%20Tomography%20Image%20Analysis%20System.html)

1. Select or drop multiple photos, with one row of tubes per photo. Arrange the photos in collection order. Tubes are numbered continuously from left to right within each photo.
2. Drag one rectangle per tube inside the liquid, away from the tube walls, meniscus, and reflections. Click a box or its tube number to redraw or delete it. The optional expected tube count helps catch missed boxes.
3. In the analysis settings, enter the tube numbers of any known blank fractions, or select the image-based reference estimate. To plot against elution volume, enter the volume per tube and the volume collected before tube 1. The x-axis defaults to tube number.
4. Generate the curve and switch between **Color difference** (颜色差分) and **Raw RGB** (原始 RGB). Click a candidate peak to highlight its range and inspect the original image crops with the sampling boxes. Export the chart as PNG or the per-tube signals and sampling coordinates as CSV.

### Signal and volume calculations

The tool averages linearized RGB pixel values within each box. It uses the mean of the selected blank tubes as the reference or, in estimation mode, the 90th percentile of tube means for each channel. It calculates the log-ratio image signal $S = \log_{10}(I_0/I)$, where $I$ is the tube’s channel mean and $I_0$ is the reference for that channel.

The default color-difference curves use R−B for Blue Dextran, G−R for cytochrome c, and B−G for riboflavin phosphate. These are differences between channel log-ratio signals. You can turn smoothing off or use a 3- or 5-tube moving average, and optionally normalize each curve to its peak. The reported peak range incorporates the near-top tubes and shifts observed when varying the smoothing window and sampling within the original rectangles.

Elution volume for tube $n$ is $V_n = V_{\mathrm{pre}} + n V_{\mathrm{tube}}$. Selecting a void-volume marker reports its peak elution volume as $V_0$. Entering the bed volume $V_t$ also gives $V_i = V_t - V_0$.

Keep lighting, exposure, and white balance consistent across photos. The curves show relative image signals for comparing elution trends and candidate peak positions.

**Implementation** · HTML, CSS, vanilla JavaScript, and Canvas 2D.

---

## 中文

使用分排拍摄的洗脱液试管照片分析凝胶层析结果。工具是单文件 HTML，下载后即可在浏览器内离线处理照片并绘图。宽屏下，左侧显示试管照片和取样框，右侧显示洗脱曲线和分析设置。

### 快速开始

从 GitHub 下载 HTML 文件后，用现代浏览器打开。 [单文件 HTML](Multi-slice%20Tomography%20Image%20Analysis%20System.html)

1. 批量选择或拖入照片，每张对应一排试管。将照片按收集顺序排列，软件会按每排从左到右连续编号。
2. 在每支试管的液体内部拖出一个矩形，避开管壁、液面边缘和反光。点击已有框或管号可重画或删除。可填入每排应有的管数，检查是否漏框。
3. 在分析设置中指定已知空白管的管号，或选择按图像估算参照。横轴默认显示管号，填入单管体积和分管前累计体积后可换算为洗脱体积。
4. 生成曲线后可切换**颜色差分**和**原始 RGB**。点击候选峰可高亮峰区，并查看峰顶及相邻试管的原图裁剪和取样框。可导出 PNG 曲线图，或导出包含逐管信号和采样框坐标的 CSV。

### 信号与体积计算

程序计算各取样框内线性化后的 RGB 通道均值。指定空白管时，以空白管在各通道的均值作为参照。按图像估算时，取全部试管在对应通道读数的第 90 百分位数。对数图像信号为 $S = \log_{10}(I_0/I)$，其中 $I$ 为该管的通道均值，$I_0$ 为对应通道的参照值。

默认颜色差分曲线使用 R−B、G−R 和 B−G，分别辅助判读蓝色葡聚糖、细胞色素 C 和核黄素磷酸钠的洗脱峰。差分取自各通道的对数图像信号。可关闭平滑，或选择 3 管、5 管移动平均，并可将每条曲线分别按其峰值归一化。峰区综合峰顶附近的高信号管，以及调整平滑窗口和框内取样位置后观察到的峰顶变化。

第 $n$ 管的洗脱体积为 $V_n = V_{\mathrm{pre}} + n V_{\mathrm{tube}}$，其中 $V_{\mathrm{pre}}$ 为分管前累计体积，$V_{\mathrm{tube}}$ 为单管体积。选定外水体积标记物后，软件以其峰顶对应的洗脱体积作为 $V_0$。填入柱床体积 $V_t$ 后可计算 $V_i = V_t - V_0$。

分排拍摄时应保持光照、曝光和白平衡一致。曲线反映相对图像信号，用于比较洗脱趋势和判断候选峰位。

**技术栈** · HTML、CSS、原生 JavaScript 和 Canvas 2D。

---

## License · 许可证

[MIT](../LICENSE)
