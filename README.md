# mmlab@SIGS LaTeX 论文模板

适用于英文单栏预印本。当前版本为 v1.5，使用 pdfLaTeX 编译。

[预览 PDF](preview.pdf) · [下载模板 ZIP](https://github.com/ZhiminWangSS/mmlab-sigs-template/archive/refs/heads/main.zip)

## 快速使用

1. 在 Overleaf 新建项目并上传 ZIP，选择 `main.tex` 为主文件，编译器选 pdfLaTeX。
2. 在 `main.tex` 中替换标题、作者、单位、日期、摘要和链接，再替换示例正文和图表。
3. 在 `references.bib` 中维护参考文献，重新编译并检查引用和页码。

**目录页可选。** 示例在第二页显示目录。注释掉 `\papercontents` 即可关闭。正文长度变化后，可把该命令移到新首页末尾。

## 本地编译

安装完整 TeX Live 后，在模板目录运行以下命令。

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

输出为 `main.pdf`。提交 arXiv 前，请重新生成 `main.bbl`，并随源码和用到的图片一同提交。

模板样式由 `mmlab-sigs.cls` 控制。字体与标识来源见[素材说明](THIRD-PARTY-NOTICES.md)。
