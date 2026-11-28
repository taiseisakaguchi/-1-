# 統計検定準１級 チートシート

## 主成分分析
### 主成分負荷量
- **$主成分負荷量\ =\ 固有ベクトル\ \times \ \sqrt{固有値}$**  
  - 標準化して分散共分散行列を計算した場合に限る  
- $主成分負荷量=\frac{固有ベクトル\times \sqrt{固有値}}{元の変数の標準偏差{s}_{j}}$  
  - 標準化していない場合

## マルコフ連鎖
### 定常分布
$
\begin{cases}
\boldsymbol{\pi}=\boldsymbol{\pi}P\\[4pt]
\displaystyle\sum_{i=1}^{n}\pi_i=1\\[4pt]
\pi_i\geq 0 \quad (i=1,\ldots,n)
\end{cases}
$

**確率遷移行列$P$の左側にベクトル$\boldsymbol{\pi}$がくる**

## 時系列分析
### ダービン・ワトソン比
$
DW \approx 2(1-r_1)
$

ここで、**$r_1$ は残差系列の1次の標本自己相関係数**。
標本自己相関係数は、1次の標本自己共分散を標本分散で割ることで求められる。

$
r_1=\frac{\text{1次の標本自己共分散}}
{\text{標本分散}}
$

## モーメント母関数
### モーメント母関数

$
M_x(t) = E[e^{tX}] \\ 
= \int_{-\infty}^{\infty} e^{t x} f(x) \, dx \\
e^{tx}のマクローリン展開より \\
\Leftrightarrow \int_{-\infty}^{\infty} (1+tx+\frac{(tx)^2}{2!}+\cdots)f(x) \, dx \\
= 1 + tE[X] + \frac{t^2}{2!}E[X^2]+ \cdots
$

これをn回微分してt=0を代入すると、
$
M_x^{(n)}(t)=E[X^n]
$
となる