# 算术张量几何导论

顾才武 · V5.1.48 · 数学史深度研读版

[在线阅读 PDF · 1160 页](./ATG-v5.1.48.pdf) · [下载 PDF](https://raw.githubusercontent.com/caiwugu/arithmetic-tensor-geometry/main/ATG-v5.1.48.pdf) · [下载 LaTeX 源码](https://raw.githubusercontent.com/caiwugu/arithmetic-tensor-geometry/main/ATG-v5.1.48-source.zip)

本书面向学过数学分析、线性代数、抽象代数与初等数论的读者，从具体问题出发，介绍张量、凸几何、信息论和算术高度之间的联系。数学史部分介绍相关概念的来历与发展。

## 阅读说明

这是 AI 辅助编写的研读稿，尚未经过全面人工校订。涉及开放问题的论述、证明与引文仍需对照原始文献独立核验。欢迎通过 Issues 提交勘误，请注明章节、公式编号或页码。

## 本地编译

解压源码，在 ATG-V5.1.48 目录中使用 TeX Live 2026 的 XeLaTeX 编译 main.tex。连续运行三次以更新目录和交叉引用。

```sh
xelatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex
```

源码包保留教材正文、插图、习题解答、样式和辅助材料，移除了旧构建日志。

[作者主页](https://caiwugu.github.io/)

## 编译修订

为兼容 XeLaTeX，给 history/G5.tex 中两处数域下标添加了分组花括号。原始源码可在首次提交中查看。
