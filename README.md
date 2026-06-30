# 贵州茅台投研面板

基于 TuShare Pro 日线数据制作的静态 HTML 仪表板，包含：

- 收盘价及 MA5 / MA20 / MA60
- K 线与成交量
- 2023—2025 年基本面指标
- MACD 与 RSI(14)
- 3M / 6M / 1Y 区间切换与悬浮提示

数据截至 2026-06-30。基本面数据来自贵州茅台 2025 年年度报告。本项目仅用于课程研究与数据展示，不构成投资建议。

## Notebook

- [`贵州茅台数据获取与绘图.ipynb`](./notebooks/贵州茅台数据获取与绘图.ipynb)：展示 TuShare 数据获取、CSV 保存、收盘价、K 线、均线、MACD 与 RSI 绘图过程。

## 本地预览

直接打开 `index.html`，或运行：

```bash
python -m http.server 8000
```

## 部署

推送到 `main` 分支后，GitHub Actions 会自动部署到 GitHub Pages。
