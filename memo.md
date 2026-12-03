# 統計検定準１級 チートシート

## 確率分布
### ベータ分布
ベータ分布はベイズ推定やMAP(最大事後確率)推定の分野で頻出の確率分布である。特にベイズ推定の分野では共役事前分布として扱われ、「ベータ・二項モデル」で知られる。
- 確率密度関数
$$
f(x) = \frac{1}{B(\alpha, \beta)} x^{\alpha - 1} (1 - x)^{\beta - 1} \quad (0 \le x \le 1)\\
B(\alpha, \beta) = \frac{\Gamma(\alpha)\Gamma(\beta)}{\Gamma(\alpha + \beta)}
$$
- 期待値
$$
\mathbb{E}[X] = \frac{\alpha}{\alpha + \beta}
$$
- 分散
$$
\mathrm{Var}(X) = \frac{\alpha\beta}{(\alpha + \beta)^2(\alpha + \beta + 1)}
$$

### ガンマ分布
ガンマ分布もベイズ推定やMAP推定で登場する。特にベイズ推定の分野では共役事前分布として扱われ、「ガンマ・ポアソンモデル」で知られる。
形状母数 $k$、尺度母数 $\theta$のガンマ分布の確率密度関数と期待値・分散は次のとおりである。

- 確率密度関数
$$
f(x; k, \theta) = \frac{1}{\Gamma(k)\theta^k} x^{k-1} e^{-\frac{x}{\theta}}
$$
- 期待値・分散
$$
E[X] = k\theta, \quad V[X] = k\theta^2
$$

## 主成分分析
### 主成分負荷量
標準化して分散共分散行列を計算した場合<br>
$$
主成分負荷量\ =\ 固有ベクトル\ \times \ \sqrt{固有値}
$$  

標準化していない場合<br>
$$
主成分負荷量=\frac{固有ベクトル\times \sqrt{固有値}}{元の変数の標準偏差{s}_{j}}$$  


## マルコフ連鎖
### 定常分布
$$
\begin{cases}
\boldsymbol{\pi}=\boldsymbol{\pi}P\\[4pt]
\displaystyle\sum_{i=1}^{n}\pi_i=1\\[4pt]
\pi_i\geq 0 \quad (i=1,\ldots,n)
\end{cases}
$$

**確率遷移行列$P$の左側にベクトル$\boldsymbol{\pi}$がくる**

## 時系列分析
### ダービン・ワトソン比
$$
DW \approx 2(1-r_1)
$$

ここで、**$r_1$ は残差系列の1次の標本自己相関係数**。
標本自己相関係数は、1次の標本自己共分散を標本分散で割ることで求められる。

$$
r_1=\frac{\text{1次の標本自己共分散}}
{\text{標本分散}}
$$

## モーメント母関数
### モーメント母関数

$$
M_x(t) = E[e^{tX}] \\ 
= \int_{-\infty}^{\infty} e^{t x} f(x) \, dx \\
$$

$e^{tx}$のマクローリン展開より

$$
\Leftrightarrow \int_{-\infty}^{\infty} (1+tx+\frac{(tx)^2}{2!}+\cdots)f(x) \, dx \\
= 1 + tE[X] + \frac{t^2}{2!}E[X^2]+ \cdots
$$

これをn回微分してt=0を代入すると、
$$
M_x^{(n)}(t)=E[X^n]
$$
となる

## 因子分析
観測変数 $X_i$ を標準化した因子分析モデルを考える。
$$
X_i=a_{i1}F_1+a_{i2}F_2+\cdots+a_{im}F_m+\varepsilon_i
$$

ここで、
- $X_i$：観測変数 $i$
- $F_j$：共通因子 $j$
- $a_{ij}$：観測変数 $i$ の因子 $j$ に対する因子負荷量
- $\varepsilon_i$：独自因子（誤差を含む固有の要因）

このとき、異なる2つの観測変数 $X_i,X_k$ の相関係数は、
$$
\begin{aligned}
\operatorname{Corr}(X_i,X_k)
&=\operatorname{Cov}(X_i,X_k)\\
&=\operatorname{Cov}
\left(
\sum_{j=1}^{m}a_{ij}F_j+\varepsilon_i,
\sum_{j=1}^{m}a_{kj}F_j+\varepsilon_k
\right)\\
&=\sum_{j=1}^{m}a_{ij}a_{kj}
\end{aligned}
$$

したがって、
$$
\boxed{
r_{ik}=\sum_{j=1}^{m}a_{ij}a_{kj}
}
$$

## ロジスティック回帰
$$
P(Y=1\mid \boldsymbol{x})
=
\frac{1}{1+\exp\left[-\left(\beta_0+
\sum_{j=1}^{p}\beta_jx_j\right)\right]}
$$
ここで、
- $\beta_0$：切片
- $\beta_j$：説明変数 $x_j$ の回帰係数
- $p$：説明変数の数

である。

また、分母の指数関数の形が
$$
\exp(-\cdot)
$$
のようにマイナスが掛かっていることに注意したい。

## 標本調査法
### ネイマン配分法

ネイマン配分法による各層のサンプル数の一般式は次のとおりである。

$$
\begin{aligned}
n_h
=
n\frac{N_h S_h}
{\displaystyle\sum_{h=1}^{L}N_h S_h}
\end{aligned}
$$

- $n_h$：層 $h$ に割り当てる標本サイズ
- $n$：全体の標本サイズ
- $N_h$：層 $h$ の母集団サイズ
- $S_h$：層 $h$ の標準偏差
- $L$：層の総数

イメージとしては、統計量を「層$h$の母集団サイズ$\times$層$h$の標本分散」として扱って、層$h$ごとの統計量の割合で層$h$のサンプル数を決定している。

## ポアソン過程
① 強度の最尤推定量
$$
\boxed{\hat{\lambda}=\frac{\text{観測期間中の発生回数}}{\text{観測時間}}}
$$

② 事象の平均発生間隔
$$
\boxed{E[T]=\frac{1}{\lambda}}
$$

ポアソン過程では「単位時間当たりの平均発生回数」と「事象間の平均待ち時間」は互いに逆数の関係にある。

## 重回帰分析
総平方和$SST$と決定係数$R^2$から誤差分散$\sigma^2$を求める公式は次のとおりである。

$$
\boxed{
\hat{\sigma}^2
=
\frac{(1-R^2)SST}{n-p-1}
}
$$
- $SST$：総平方和
- $n$：データ数
- $p$：説明変数の数


計算手順：
1. \(SSE=(1-R^2)SST\) で残差平方和を求める。
2. 自由度 \(n-p-1\) を求める。
3. 残差平方和を自由度で割る。

## 判別分析
### フィッシャーの線形判別
判別関数

$$
f(\mathbf{x})
=
\hat{\mathbf{w}}^{T}\mathbf{x}
-\frac{1}{2}
(\bar{\mathbf{x}}^{(1)}-\bar{\mathbf{x}}^{(2)})^{T}
S_W^{-1}
(\bar{\mathbf{x}}^{(1)}+\bar{\mathbf{x}}^{(2)})
$$

判別係数ベクトル

$$
\hat{\mathbf{w}}
=
S_W^{-1}
\left(\bar{\mathbf{x}}^{(1)}-\bar{\mathbf{x}}^{(2)}\right)
$$

記号の意味
- $\mathbf{x}$：判別対象の観測値ベクトル
- $\bar{\mathbf{x}}^{(1)},\bar{\mathbf{x}}^{(2)}$：各群の標本平均ベクトル
- $S_W$：群内プール分散共分散行列
- $\hat{\mathbf{w}}$：判別係数ベクトル

判別方法（事前確率が等しい場合）
- $f(\mathbf{x})>0$：群1に判別
- $f(\mathbf{x})<0$：群2に判別
- $f(\mathbf{x})=0$：判別境界

計算手順
1. 2群の平均ベクトルの差を求める。
2. $S_W$ の逆行列を求める。
3. 判別係数ベクトル $\hat{\mathbf{w}}$ を計算する。
4. 判別関数に観測値を代入する。

## 不完全データの統計処理
### ２変量データにおける欠測

#### 問題設定
ある母集団から $n$個のデータ $(X_i,Y_i)$が得られる状況を考える。ただし、$X$と $Y$は相関のある2変量正規分布に従うものとする。
- $X$は全標本について観測されている。
- $Y$は一部の標本についてのみ観測されており、欠測の有無は $X$の値に依存する。
- $X$と $Y$の関係を利用して、$Y$の母平均 $\mu_Y$を推定したい。
このとき、観測された標本から条件付き分布
$$
Y\mid X=x\sim N(\alpha+\beta x,\tau^2)
$$

を推定し、全標本の $X$の平均を用いて、欠測を補正した $Y$の母平均を推定する。
#### 解法
観測された標本数を $m$とすると、

① 回帰係数
$$
\hat\beta=\frac{S_{XY}}{S_X^2}
$$

② 切片
$$
\hat\alpha=\bar y-\hat\beta\bar x
$$

③ 欠測補正後の母平均

$$
\boxed{
\hat\mu_Y
=
\bar y+
\frac{S_{XY}}{S_X^2}
(\hat\mu_X-\bar x)
}
$$

ここで、
- $\bar x,\bar y$：Yが観測された標本のX・Yの平均
- $S_X^2$：Yが観測された標本のXの標本分散
- $S_{XY}$：Yが観測された標本のXとYの標本共分散
- $\hat\mu_X$：全標本のXの平均

式のイメージとしては、次のとおりである。

$$
\boxed{
\text{補正後のY平均}
=
\text{観測されたY平均}
+
\text{回帰係数}
\times
(\text{全体のX平均}-\text{観測のX平均})
}
$$

## 多次元尺度構成法(計量MDS)

### 問題設定
$n$ 個の対象間の距離 $d_{ij}$ が与えられたとき、距離関係をできるだけ保ちながら、各対象を $k$ 次元空間上に配置する座標を求める。

### 解法

① 中心化行列
$$
J=I_n-\frac{1}{n}\mathbf{1}\mathbf{1}^{\top}
$$

② 距離行列から内積行列を計算（二重中心化）
$$
\boxed{B=-\frac12 JD^{(2)}J}
$$
$D^{(2)}=(d_{ij}^2)$：距離の2乗行列


③ 内積行列を固有値分解
$$
B=V\Lambda V^\top
$$
固有値を大きい順に並べ、上位 $k$ 個を選択する。

④ 座標行列を計算
$$
\boxed{X=V_k\Lambda_k^{1/2}}
$$
- $V_k$：上位 $k$ 個の固有値に対応する固有ベクトル
- $\Lambda_k$：上位 $k$ 個の固有値を並べた対角行列
- $X$：求める $k$ 次元座標行列

### 3. 解答手順
1. 距離行列を2乗する。
2. 二重中心化して内積行列 $B$ を求める。
3. $B$ を固有値分解する。
4. 大きい固有値から $k$ 個選ぶ。
5. $X=V_k\Lambda_k^{1/2}$ で座標を求める。

## ベイズ法

### ベータ分布 × 二項分布 → ベータ分布
問題設定： 成功確率 $p$ を推定する。事前分布にベータ分布、標本分布に二項分布を使用する。

① 確率密度関数・尤度関数

事前分布：
$$
p\sim \operatorname{Beta}(\alpha,\beta)
$$

$$
\pi(p)=\frac{1}{B(\alpha,\beta)}
p^{\alpha-1}(1-p)^{\beta-1}
$$

標本分布：
$$
X\mid p\sim\operatorname{Bin}(n,p)
$$

$$
P(X=x\mid p)
=\binom nx p^x(1-p)^{n-x}
$$

② 事後分布
$$
\boxed{
p\mid X=x\sim
\operatorname{Beta}(\alpha+x,\beta+n-x)
}
$$

③ 事後分布の平均・分散
$$
\boxed{
E[p\mid x]=\frac{\alpha+x}{\alpha+\beta+n}
}
$$

$$
\boxed{
\operatorname{Var}(p\mid x)
=
\frac{(\alpha+x)(\beta+n-x)}
{(\alpha+\beta+n)^2(\alpha+\beta+n+1)}
}
$$

- $\alpha,\beta$：事前分布のハイパーパラメータ
- $n$：試行回数
- $x$：成功回数
- $n-x$：失敗回数

### ガンマ分布 × ポアソン分布 → ガンマ分布
問題設定： ポアソン分布の発生率 $\lambda$ を推定する。事前分布にガンマ分布を使用する。

① 確率密度関数・尤度関数
事前分布：
$$
\lambda\sim\operatorname{Gamma}(\alpha,\beta)
$$

$$
\pi(\lambda)=
\frac{\beta^\alpha}{\Gamma(\alpha)}
\lambda^{\alpha-1}e^{-\beta\lambda}
$$

標本分布：
$$
X\mid\lambda\sim\operatorname{Poisson}(t\lambda)
$$

$$
P(X=x\mid\lambda)
=\frac{(t\lambda)^x e^{-t\lambda}}{x!}
$$

② 事後分布
$$
\boxed{
\lambda\mid X=x
\sim\operatorname{Gamma}(\alpha+x,\beta+t)
}
$$

③ 事後分布の平均・分散
$$
\boxed{
E[\lambda\mid x]=\frac{\alpha+x}{\beta+t}
}
$$

$$
\boxed{
\operatorname{Var}(\lambda\mid x)
=\frac{\alpha+x}{(\beta+t)^2}
}
$$

記号の意味
- $\alpha$：事前分布の形状母数
- $\beta$：事前分布の率母数
- $x$：観測された発生回数
- $t$：観測時間
- $\lambda$：単位時間あたりの発生率

### 正規分布 × 正規分布（分散既知）→ 正規分布
問題設定： 正規分布の母平均 $\mu$ を推定する。母分散 $\sigma^2$ は既知とし、事前分布に正規分布を使用する。

① 確率密度関数・尤度関数

事前分布：
$$
\mu\sim N(\mu_0,\tau_0^2)
$$

$$
\pi(\mu)=
\frac{1}{\sqrt{2\pi\tau_0^2}}
\exp\left[-\frac{(\mu-\mu_0)^2}{2\tau_0^2}\right]
$$

標本分布：
$$
X_i\mid\mu\sim N(\mu,\sigma^2)
$$

$$
f(x_i\mid\mu)=
\frac{1}{\sqrt{2\pi\sigma^2}}
\exp\left[-\frac{(x_i-\mu)^2}{2\sigma^2}\right]
$$

② 事後分布
$$
\boxed{
\mu\mid\mathbf{x}\sim N(\mu_n,\tau_n^2)
}
$$

事後分散：
$$
\boxed{
\tau_n^2=
\frac{1}{\frac{1}{\tau_0^2}+\frac{n}{\sigma^2}}
}
$$

事後平均：
$$
\boxed{
\mu_n=
\tau_n^2
\left(
\frac{\mu_0}{\tau_0^2}
+\frac{n\bar{x}}{\sigma^2}
\right)
}
$$

- $\mu_0$：事前分布の平均
- $\tau_0^2$：事前分布の分散
- $\sigma^2$：標本分布の既知の分散
- $n$：標本サイズ
- $\bar{x}$：標本平均
- $\mu_n$：事後平均
- $\tau_n^2$：事後分散

## AIC/BIC
- AIC・BICともに値が小さいモデルを選択する。
- 対数尤度が大きいほど、データへの当てはまりが良い。
- パラメータ数 $k$ が多いほど、複雑さに対するペナルティが大きくなる。
- BICのペナルティは $k\log n$ なので、標本サイズ $n$ が大きくなるほど複雑なモデルを選びにくくなる。
$$
\boxed{
\begin{aligned}
AIC&=-2\log L(\hat{\theta})+2k\\
BIC&=-2\log L(\hat{\theta})+k\log n
\end{aligned}
}
$$

覚え方： AICは「2」、BICは「標本数の対数 $\log n$」がパラメータ数に掛かる、と覚えるとよいです。

## 時系列分析
### AR(1)モデルの自己共分散
1. 問題設定
時系列データ $X_t$ が、定常な1次自己回帰モデル（AR(1)）に従うとする。このとき、時点 $t$ と $t-h$ の間の自己共分散 $\gamma(h)$ を求める。
2. モデルの定義
$$
X_t-\mu=\phi(X_{t-1}-\mu)+\varepsilon_t
$$

- $\mu$：時系列の平均
- $\phi$：自己回帰係数（$|\phi|<1$）
- $\varepsilon_t$：ホワイトノイズ（平均0、分散 $\sigma_\varepsilon^2$）
3. 試験で覚えておくべき公式
① 自己共分散
$$
\boxed{
\gamma(h)=
\frac{\sigma_\varepsilon^2}{1-\phi^2}
\phi^{|h|}
}
$$

特に、ラグ0（分散）は、
$$
\boxed{
\gamma(0)=\frac{\sigma_\varepsilon^2}{1-\phi^2}
}
$$

② 自己相関係数
$$
\boxed{
\rho(h)=\frac{\gamma(h)}{\gamma(0)}
=\phi^{|h|}
}
$$

4. 覚えておくポイント
- 自己共分散は、ラグ $h$ が大きくなるほど絶対値が小さくなる。
- $\phi>0$：正負の符号が変わらず減衰する。
- $\phi<0$：正負が交互に入れ替わりながら減衰する。
- $|\phi|<1$：定常性の条件。
最重要：
$$
\boxed{
\text{自己共分散}=
\text{分散}\times\phi^{|h|}
}
$$
---
##備考
- 2019年問9の「ブラウン標準運動」についての問題はいい練習になる