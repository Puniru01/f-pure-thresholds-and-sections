# F1 · 复核和复现

[论文](../paper.pdf) · [源码](../paper.tex) · [文献](../PRIOR_ART.md)

对照猜想 6.1 的同余条件和已知周期，复读了首次下降、系数方程及分支结论。进一步核查应分别处理 Jacobian 满秩、判别式非消失及各分支能否避开更早的下降层。非空时的余维公式本身不能保证非空。

## 编译

在本篇目录中执行两次。v1.0 使用 TeX Live 2019 的 pdfLaTeX。分页可能随安装版本略有变化。

~~~sh
pdflatex -no-shell-escape -halt-on-error paper.tex
pdflatex -no-shell-escape -halt-on-error paper.tex
~~~

本篇依赖理论论证，没有配套数值证书。

以上均为内部检查。编译和有限计算不能验证一般定理。
