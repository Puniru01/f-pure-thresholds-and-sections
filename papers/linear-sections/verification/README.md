# F2 · 复核和复现

[论文](../paper.pdf) · [源码](../paper.tex) · [文献](../PRIOR_ART.md)

复读了单项式检测、共同开集、首一化坐标选择和等号端点。核查时应区分主理想与一般理想的指数约定，并单独检查 Part II 中零限制、严格不等式和最简分母的推导。

## 编译

在本篇目录中执行两次。v1.0 使用 TeX Live 2019 的 pdfLaTeX。分页可能随安装版本略有变化。

~~~sh
pdflatex -no-shell-escape -halt-on-error paper.tex
pdflatex -no-shell-escape -halt-on-error paper.tex
~~~

本篇依赖理论论证，没有配套数值证书。

以上均为内部检查。编译和有限计算不能验证一般定理。
