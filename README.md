# Biotech-Tool

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[English](#english) | [中文](#中文)

---

## English

A collection of privacy-first, browser-native tools for biotechnology research. No installation, no server uploads — everything runs locally in your browser.

### Tools

**1. Gel Chromatography Analysis System** — [gel-chromatography-analysis/](gel-chromatography-analysis/)

Trace elution curves from photos of multiple rows of collection tubes. Draw one sampling box per tube, compare RGB channel and color-difference curves, and click a candidate peak to inspect the original tube images. Plot tube midpoints on a volume axis with an explicit endpoint, and use marker peaks to estimate void and total permeation volumes. Open the downloaded HTML file in a browser for offline use, with PNG chart and CSV data export.

**2. Scientific Image Annotator** — [scientific-annotator/](scientific-annotator/)

Add text annotations, shape markers, scale bars, and borders to scientific images, then export at publication-ready resolution.

```bash
cd scientific-annotator
python run.py
```

### Tech Stack

| Tool | Core Technologies |
|------|-------------------|
| Gel Chromatography Analysis | HTML, CSS, JavaScript, Canvas 2D |
| Scientific Image Annotator | HTML5 Canvas + Fabric.js 5 + ES Modules |

---

## 中文

一套注重隐私、纯浏览器端运行的生物技术科研工具集。无需安装，无需上传至服务器——所有操作都在浏览器本地完成。

### 工具列表

**1. 凝胶层析分析系统** — [gel-chromatography-analysis/](gel-chromatography-analysis/)

导入多排试管照片，逐管框选取样区，切换 RGB 通道与颜色差分洗脱曲线，并点击候选峰回查对应试管原图。洗脱体积按各管收集区间的中点绘制，横轴标注终点，并支持从指定标记峰计算外水体积和总渗透体积。下载 HTML 文件后即可在浏览器中离线使用，支持导出 PNG 曲线图和逐管 CSV 数据。

**2. 科研图像图注编辑器** — [scientific-annotator/](scientific-annotator/)

为科研图像添加文字标注、形状标记、比例尺和边框，导出满足论文发表要求的高清图像。

```bash
cd scientific-annotator
python run.py
```

### 技术栈

| 工具 | 核心技术 |
|------|----------|
| 凝胶层析分析系统 | HTML, CSS, JavaScript, Canvas 2D |
| 图像图注编辑器 | HTML5 Canvas + Fabric.js 5 + ES Modules |

---

## License · 许可证

[MIT](LICENSE)
