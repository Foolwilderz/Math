---
tags:
  - 数论
  - 遍历论
---
# Weyl等分布准则和经典证明
等分布问题由来已久，其原型是自然而且有趣的：对于有理数 $r=\frac{p}{q},\gcd(p,q)=1$，我们知道 $nr$ 的小数部分只有至多 $q$ 种可能，但是对于无理数$`\alpha`$，$`n\alpha`$的小数部分似乎没有明显的规律，通过一些简单的统计可以发现任给一个无理数$`\alpha`$，$`\left\{\langle  n\alpha \rangle:n\in \mathbb{Z}_{+}\right\}`$似乎在$`[0,1)`$中不仅是稠密，而且是“均匀分布”的！下面的*Definition 1*很明显来自于这个统计观察。

>*Definition 1*：设$`(x_{n})_{n}`$为$`[0,1)`$中的实数列，其被称为等分布的，如果对于任何区间$`[a,b)\subset[0,1)`$当$`N\to \infty`$时有
>
>$$
>\frac{1}{N}\sum_{n\le N,x_{n}\in[a,b)}1\to (b-a).
>$$

1916年Weyl给出了所谓的Weyl准则，将等分布数列的判定转化为指数和估计问题：

>*Theorem 1*：$`[0,1)`$之中的数列$`(x_{n})_{n}`$满足对于任何$`m\in \mathbb{Z}_{+}`$，当$`N\to \infty`$时有
>
>$$
>\frac{1}{N}\sum_{n=1}^{N} \mathrm{e}^{2\pi \mathrm{i}mx_{n}}\to 0.
>$$
>
>那么$`(x_{n})`$在$`[0,1)`$之中是等分布的。

*Proof*：经典的证明方式采用函数逼近论，详细的解读可以见Stein第一册的Fourier分析，这里采用泛函分析一点的写法。设$`e_{m}(x)=\mathrm{e}^{2\pi \mathrm{i}mx},\quad x\in [0,1]`$，又考虑线性泛函

$$
\ell_{N}:C(\mathbb{T})\to \mathbb{C}\quad,\ell_{N}(f)=\frac{1}{N}\sum_{n=1}^{N} f(x_{n}).
$$

那么Weyl判据的条件就是对于任何$`m\in \mathbb{Z}_{+}`$都有$`\ell_{N}(e_{m})\to 0,\quad N\to \infty`$.此外注意$`\ell_{N}(\mathbf{1}_{[0,1]})=1`$，且对于$`m\in \mathbb{Z}_{+}`$，$`\ell_{N}(e_{-m})=\ell_{N}(\overline{e_{m}})=\overline{\ell_{N}(e_{m})}\to0,\quad N\to \infty`$.综合起来便是对于所有$`m\in \mathbb{Z}`$有

$$
\ell_{N}(e_{m})\to \int_{[0,1]}e_{m}\ \mathrm{d}x:=\ell(e_{m}),\quad N\to \infty.
$$

现在设$`V`$是$`[0,1]`$上三角多项式全体构成的空间，由于三角多项式可以写成$`\left\{e_{m}:m\in \mathbb{Z}_{+}\right\}`$的线性组合，于是对于任何$`P\in V`$都有$`\ell_{N}(P)\to \ell(P),\quad N\to \infty`$。又由于$`V\subset C(\mathbb{T})`$在$`C(\mathbb{T})`$之中稠密（Fejer定理），并且对于任何$`N\in \mathbb{Z}_{+}`$有

$$
\lVert \ell_{N} \rVert_{C([0,1])^{*}}=\sup_{\lVert f \rVert_{C([0,1])}=1 } \lvert \ell_{N}(f) \rvert\le \sup_{\lVert f \rVert_{C([0,1])}=1}\frac{1}{N}\sum_{n=1}^{N}\lVert f \rVert _{C([0,1])}=1.
$$

于是由Banach-Steinhauss定理知对于任何$`f\in C(\mathbb{T})`$都有

$$
\ell_{N}(f)\to \ell(f)=\int_{[0,1]}f(x)\ \mathrm{d}x,\quad N\to \infty.
$$

现在设$`[a,b]\subset[0,1]`$为一个子区间，设$`f^{+}_{k}`$为$`[0,1]`$上一列正连续函数满足$`f^{+}_{k}|_{[a,b]}=1`$，且$`\mathrm{supp}{f_{k}^{+}}\subset\left[ a-\frac{1}{k},b+ \frac{1}{k} \right]`$，设$`f_{k}^{-}`$为$`[0,1]`$上一列正连续函数满足$`f^{-}_{k}|_{\left[ a+ \frac{1}{k}.b- \frac{1}{k} \right]}=1`$且$`\mathrm{supp}{f_{k}^{-}}\subset[a,b]`$.那么对于任何$`x\in[0,1]`$有

$$
f_{k}^{-}(x)\le \mathbf{1}_{[a,b)}(x)\le f_{k}^{+}(x).
$$

从而给出

$$
\ell_{N}(f_{k}^{-})\le \frac{1}{N}\sum_{n\le N:x_{n}\in[a,b)}1\le \ell_{N}(f_{k}^{+}).
$$

令$`N\to \infty`$便得到

$$
\int_{[0,1]}f_{k}^{-}\ \mathrm{d}x\le \liminf_{ N \to \infty }\frac{1}{N}\sum_{n\le N:x_{n}\in[a,b)}1\le \limsup_{ N \to \infty }\frac{1}{N}\sum_{n\le N:x_{n}\in[a,b)}1\le \int_{[0,1]}f_{k}^{+}\ \mathrm{d}x.
$$

再令$`k\to \infty`$得到

$$
\lim_{ N \to \infty } \frac{1}{N}\sum_{n\le N:x_{n}\in[a,b)}1=\int_{[0,1]}\mathbf{1}_{[a,b)}\ \mathrm{d}x=(b-a).
$$

至此命题证完。$`\square`$

如下的反向命题也成立，这个命题从某种程度上说明了“等分布”一词的合理性，因为下面的定理形似一种大数定律。可以反过来想：如果$`X_{1},X_{2},\dots`$是$`[0,1)`$上独立同分布的随机变量，并且$`X_{1}\sim \text{Uniform}[0,1)`$，那么根据强大数定律应该有

$$
\frac{1}{N}\sum_{n=1}^{N} f(X_{n})\to \int_{0}^{1} f(x)\ \mathrm{d}x,\quad a.s.,\quad N\to \infty.
$$

这意味着，如果我们将一个等分布的数列作为$`[0,1)`$上均匀分布的i.i.d.随机变量列的比较合适的数值模拟，至少其可以实现大数定律的效果。

>*Theorem 2*：若数列$`(x_{n})_{n}`$在$`[0,1)`$上等分布，那么对于任何的连续函数$`f\in C([0,1])`$都有
>
>$$
>\frac{1}{N} \sum_{n=1}^{N}f(x_{n})\to\int_{0}^{1}f(x)\ \mathrm{d}x,\quad N\to \infty.
>$$

*Proof*：固定误差$`\varepsilon>0`$，记

$$
S_{N}=\frac{1}{N}\sum_{n=1}^{N} f\left(  \frac{n-1}{N}  \right).
$$

现在进行估计：

$$
\begin{align}
\left\lvert  \frac{1}{N}\sum_{n=1}^{N}f(x_{n})-\int_{0}^{1}f(x)\ \mathrm{d}x  \right\rvert&\le \left\lvert  \frac{1}{N}\sum_{n=1}^{N}f(x_{n})- S_{M}  \right\rvert+\left\lvert  S_{M}-\int_{0}^{1}f(x)\ \mathrm{d}x  \right\rvert\\ &\le \left\lvert    \sum_{m=1}^{M} \left(\frac{1}{N} \sum_{n\le N,x_{n}\in[\frac{m-1}{M}, \frac{m}{M})}f(x_{n})-  \frac{1}{M}f\left( \frac{m-1}{M} \right)  \right)\right\rvert\\&+\left\lvert  S_{M}-\int_{0}^{1} f(x)\ \mathrm{d}x  \right\rvert   \\ &\le \sup_{\lvert x-y \rvert\le \frac{1}{M} }\lvert f(x)-f(y) \rvert\cdot \sum_{m=1}^{M} \left\lvert  \frac{1}{N}\sum_{n\le N,x_{n}\in\left[ \frac{m-1}{M}, \frac{m}{M} \right)} 1- \frac{1}{M} \right\rvert\\&+\left\lvert  S_{M}-\int_{0}^{1} f(x)\ \mathrm{d}x  \right\rvert.    
\end{align}
$$

当固定误差$`\varepsilon>0`$时，先确定$`M=M(\varepsilon)`$充分大，使得$`\left\lvert  S_{M}-\int_{0}^{1}f  \right\rvert\le \frac{\varepsilon}{2},\quad\sup_{\lvert x-y \rvert\le \frac{1}{M}}\lvert f(x)-f(y) \rvert\le 1`$，然后确定充分大的$`N_{1}=N_{1}(\varepsilon,M)=N_{1}(\varepsilon)`$，使得对于任何$`m=1,2,\dots,M`$都有

$$
\left\lvert  \frac{1}{N}\sum_{n\le N,x_{n}\in\left[ \frac{m-1}{M}, \frac{m}{M} \right)} 1- \frac{1}{M} \right\rvert\le \frac{\varepsilon}{M}.
$$

这样命题即证.$`\square`$

# 为什么是指数和？
由于$`\mathbb{T}=[0,1)\pmod{1}`$和$`S^{1}=\left\{\mathrm{e}^{\mathrm{i}\theta}:\theta\in[0,2\pi)\right\}`$之间的同构关系，研究$`[0,1)`$中的点列$`(x_{n})_{n}`$是否等分布等价于研究$`S^{1}`$上的点列$`(z_{n}=\mathrm{e}^{2\pi \mathrm{i}x_{n}})_{n}`$是否等分布（当然，由于显而易见的同构关系，两者“等分布”的定义是一样的）。这一节我们尝试说明为什么Weyl准则会引入一个等幂指数和来描述等分布数列的判定？
## 模仿单位根的均匀分布

第一个灵感来自于对单位根“均匀分布”性质的模仿。$`q`$次单位根全体$`\left\{\xi_{m}=\mathrm{e}^{2\pi \mathrm{i} \frac{m}{q}}:0\le m\leq q-1,m\in \mathbb{Z}_{+}\right\}`$“均匀分布”在单位圆周$`S^{1}`$上，同时满足

$$
\sum_{m=0}^{q-1} \xi_{m}^{k}=0,\quad k=1,2,\dots,(q-1).\tag{*}
$$

也即$`q`$次单位根的$`1,2,\dots,(q-1)`$次等幂和都是$`0`$。

另一方面，如果对根的等幂和与多项式系数的关系比较熟悉，可以看出$`\text{(*)}`$应该事实上就是单位根的一个刻画等式：

>*Theorem 3*：若$`z_{1},z_{2},\dots z_{q}`$是单位圆周$`S^{1}\subset \mathbb{C}`$上的点，并且满足
>
>$$
>s_{k}=\sum_{m=1}^{q}z_{m}^{k}=0,\quad k=1,2,\dots,(q-1).
>$$
>
>那么$`z_{1},z_{2},\dots,z_{q}`$可以由一组$`q`$次单位根通过旋转得到。

*Proof*：定义$`P(z)=(z-z_{1})(z-z_{2})\dots(z-z_{q})=z^{q}+a_{1}z^{q-1}+\dots +a_{q-1}z+a_{q},\quad z\in \mathbb{C}`$，等幂和$`s_{1},s_{2},\dots,s_{q-1}`$已定义，设$`s_{q}=\sum_{m=1}^{q}z_{m}^{q}`$，现在Newton恒等式给出对于任何$`1\le m\le q`$都有

$$
s_{m}+a_{1}s_{m-1}+\dots+a_{m-1}s_{1}+ma_{m}=0.
$$

当$`m=1,2,\dots,(q-1)`$时，由于$`s_{1}=s_{2}=\dots=s_{q-1}=0`$，知$`ma_{m}=0`$，从而知$`a_{m}=0`$.这样一来就知道$`P(z)=z^{q}+a_{q}`$，那么$`P(z)=0`$的全体解只能是由一组$`q`$次单位根旋转得到的那些复数。$`\square`$

我们可以把*Theorem 2*类比成一种有限版本的Weyl准则。$`\text{(*)}`$完全刻画了单位圆周上有限个点何时“均匀分布”。现在回到原问题，我们想知道何时$`(\mathrm{e}^{2\pi \mathrm{i}x_{n}})_{n}`$在单位圆周$`S^{1}`$上“均匀分布”？模仿上述方案，我们试试

$$
\sum_{n=1}^{N} \mathrm{e}^{2\pi \mathrm{i}mx_{n}}\to 0,\quad m\in \mathbb{Z}_{+}.
$$

有没有可能是一个刻画条件？只是这样还不够，因为这个条件似乎太脆弱了，只需要在$`(\mathrm{e}^{2\pi \mathrm{i}x_{n}})_{n}`$数列前面添加一些常数$`1`$就足够破坏“收敛到$`0`$”这个断言，但是明显添加有限多个$`1`$是不影响点列的等分布性的，这时结合*Definition 1*稍作修正，我们就得到一个看上去很合理的条件：

$$
\frac{1}{N}\sum_{n=1}^{N} \mathrm{e}^{ 2\pi \mathrm{i}mx_{n}}\to 0,\quad m\in \mathbb{Z}_{+}.
$$

这正是Weyl准则的条件。

## 经验测度和Fourier变换

从统计学入手则可以将*Definition 1*解释成一种经验测度。具体来说，设$`z_{n}=\mathrm{e}^{2\pi \mathrm{i}x_{n}}`$，用$`A_{[a,b)}`$表示$`\mathbb{T}`$中线段$`[a,b)`$在$`S^{1}`$上所表示的弧，那么*Definition 1*可以翻译为

$$
\left(\frac{1}{N}\sum_{n=1}^{N}\delta_{z_{n}}\right)(A_{[a,b)})\to b-a=\mu(A_{[a,b)}),\quad N\to \infty.
$$

其中$`\mu`$表示$`S^{1}`$上的归一测度，$`\delta_{z}`$是标准的Diarc测度，同时定义$`\mu_{N}=\frac{1}{N}\sum_{n=1}^{N}\delta_{z_{n}}`$.注意全体$`A_{[a,b)}`$构成的半代数生成$`S^{1}`$上Borel代数，于是知$`(x_{n})`$等分布当且仅当

$$
\mu_{N}\overset{\text{weak}}{\to} \mu,\quad N\to \infty.
$$

另一方面，Fourier分析提示我们，想要证明各种收敛性关系，可以去考虑Fourier系数的收敛关系。这里，$`(z^{m})_{m\in \mathbb{Z}}`$构成$`S^{1}`$上的一组Fourier Pattern），那么对于$`m\in \mathbb{Z}_{+}`$有

$$
\widehat{\mu_{N}}(m)=\int_{S^{1}} z^{m}\ \mathrm{d}\mu_{N}(z)= \frac{1}{N}\sum_{n=1}^{N}\mathrm{e}^{2\pi \mathrm{i}mx_{n}},\quad \widehat{ \mu}(m)=\int_{S^{1}} z^{m}\ \mathrm{d}\mu(z)=0.
$$

（若$`m=0`$，则有$`\widehat{\mu_{N}}(m)=\widehat{\mu}(m)=1`$，若$`m\in-\mathbb{Z}_{+}`$，那么给上述公式添上共轭即可，总之核心的是上述条件），由此我们看到Weyl准则的条件恰好就是对于任何$`m\in \mathbb{Z}_{+}`$有

$$
\frac{1}{N}\sum_{n=1}^{N} \mathrm{e}^{2\pi \mathrm{i}mx_{n}}\to 0\iff \widehat{\mu_{N}}(m)\to \widehat{\mu}(m),\quad N\to \infty.
$$

这个意义下，我们要证明的Weyl准则其实就是希望从Fourier系数的收敛性还原回弱收敛性。但我们下面的证明不沿着这条路走，所以姑且当作一个小小的注记，用来展示Weyl准则挑选等幂指数和作为条件的理由。

# 对数位势证明
让我们用复分析的方法再次证明*Theorem 2*，也就是有限版本的Weyl准则来找一点感觉。

>*Theorem 3*：若$`z_{1},z_{2},\dots z_{q}`$是单位圆周$`S^{1}\subset \mathbb{C}`$上的点，并且满足
>
>$$
>s_{k}=\sum_{m=1}^{q}z_{m}^{k}=0,\quad k=1,2,\dots,(q-1).
>$$
>
>那么$`z_{1},z_{2},\dots,z_{q}`$可以由一组$`q`$次单位根通过旋转得到。

*Proof*：对于$`\lvert z \rvert>1`$定义

$$
F(z)= \prod_{m=1}^{q}\left( 1-  \frac{z_{m}}{z_{}}  \right).
$$

由于$`F(z)=1+O\left( \frac{1}{\lvert z \rvert} \right)`$，于是知存在$`R>0`$，使得对于任何$`\lvert z \rvert\ge R`$都有$`\lvert F(z)-1 \rvert\le \frac{1}{2}`$.

先声明一下对数函数的定义。由于整函数$`1+z`$在$`D(0,1)`$之中没有零点，存在$`f:D(0,1)\to \mathbb{C}`$使得$`1+z= \mathrm{e}^{f(z)}`$，在此处以及后面，定义对数函数$`\log(1+\cdot):D(0,1)\to \mathbb{C},\quad \log(1+z)=f(z)`$.可以验证这个对数函数在定义域内满足对数函数的常见性质和Taylor展开。

现在注意对于任何$`\lvert z \rvert\ge R`$有

$$
\log F(z)=\sum_{m=1}^{q}\log\left( 1-\frac{z_{m}}{z} \right)=-\sum_{m=1}^{q}\sum_{\ell=1}^{\infty} \frac{1}{\ell}\left( \frac{z_{m}}{z} \right)^{\ell}=-\sum_{\ell=1}^{\infty} z^{-\ell}\sum_{m=1}^{q} \frac{z_{m}^{\ell}}{\ell}.
$$

级数的换序由绝对收敛性保证。注意右侧出现了$`z_{1},z_{2},\dots,z_{q}`$的等幂和，于是代入$`s_{1}=s_{2}=\dots=s_{q-1}=0`$便知

$$
\log F(z)=-\sum_{\ell=q }^{\infty} z^{-\ell}\sum_{m=1}^{q} \frac{z_{m}^{\ell}}{\ell}= O\left( \frac{1}{\lvert z \rvert ^{q}} \right).
$$

现在设$`P(z)=(z-z_{1})(z-z_{2})\dots(z-z_{q})`$，那么对于$`\lvert z \rvert\ge R`$有

$$
P(z)=z^{q}F(z)=z^{q}\mathrm{e}^{\log(1+F(z)-1)}=z^{q}(1+\mathrm{e}^{O(\lvert z \rvert^{-q} )})=z^{q}+O(1).
$$

现在$`P(z)-z^{q}`$是有界整函数，根据Liouville定理，必定存在$`c\in \mathbb{C}`$使得$`P(z)=z^{q}+c`$，命题得证。$`\square`$

*Remark*：这个思路其实是相当自然的，如果在学习复变函数或者解析数论的时候有亲手算过$`\log\left( \prod_{m=1}^{q}\left( 1- \frac{z}{z_{m}} \right) \right)`$形式的Laurent展开，应该就会记得其中出现过根的等幂和形式的系数。结合这里前$`q-1`$个等幂和都是$`0`$，便不难得到思路了。

现在我们沿着这个方案来证明Weyl准则。想法是：在单位圆周上任意放置$`N`$个大小为$`\frac{1}{N}`$的Dirac测度形成测度$`\mu_{N}`$，如果放置的足够均匀，我们可以期待其产生的势场$`u_{N}`$很接近与单位圆周上均匀测度$`\mu`$产生的势场$`u`$，经过计算$`u_{N}`$和$`u`$的在单位圆内/单位圆外的幂级数/Laurent级数展开，可以发现Weyl准则的条件恰好对应着幂级数/Laurent级数的系数的收敛关系（事实上通过上面*Theorem 2*的证明以及前面对于经验测度Fourier系数的谈论，这点是不难看出来的），如果能够知道$`u_{N}`$和$`u`$很接近，我们可以利用分布的Laplacian恢复$`\mu_{N}`$和$`\mu`$之间的弱收敛关系。

>*Theorem 1'*：设$`(z_{n})_{n}`$为$`S^{1}`$上的一列点。若其满足Weyl判据，即对于任何$`m\in \mathbb{Z}_{+}`$有
>
>$$
>\frac{1}{N}\sum_{n=1}^{N} z_{n}^{m}\to 0,\quad N\to \infty.
>$$
>
>那么$`(z_{n})_{n}`$在$`S^{1}`$上等分布。换句话说，若设$`\mu_{N}=\frac{1}{N}\sum_{n=1}^{N}\delta_{z_{n}}`$，$`\mu`$为$`S^{1}`$上的归一均匀测度，那么
>
>$$
>\mu_{N}\overset{\text{weak}}{\to}\mu,\quad N\to \infty.
>$$

*Proof*：先固定一些记号：

$$
P_{N}(z)=\prod_{n=1}^{N}(z-z_{n}),\quad u_{N}(z)=\frac{1}{N}\log \lvert P_{N}(z) \rvert ,\quad z\in \mathbb{C},\quad s_{m,N}=\sum_{n=1}^{N}z_{n}^{m}.
$$

这个证明的三步可以归纳成：势函数收敛$`\to`$边界圆周控制$`\to`$分布Laplacian恢复。

**Step 1**:对于固定的$`\lvert z \rvert>1`$，以类似刚刚证明*Theorem 2*的手法处理$`u_{N}(z)`$，有

$$
\begin{align} u_{N}(z)&= \log \lvert z \rvert+\frac{1}{N}\sum_{n=1}^{N} \log \left\lvert  1- \frac{z_{n}}{z}   \right\rvert\\&= \log \lvert z \rvert+ \frac{1}{N} \mathrm{Re}\left(\sum_{n=1}^{N} \log\left( 1-\frac{z_{n}}{z} \right) \right)\\ &= \log \lvert z \rvert+ \frac{1}{N}\mathrm{Re}\left( - \sum_{n=1}^{N}\sum_{m=1}^{\infty}  \frac{1}{m} \left( \frac{z_{n}}{z_{}} \right)^{m}  \right)\\ &= \log \lvert z \rvert+ \mathrm{Re}\left( -\sum_{m=1}^{\infty} \frac{1}{mz^{m}}\cdot \frac{s_{m,N}}{N}  \right)    . \end{align}
$$

此处复对数的定义按照前一个证明，级数的交换是因为绝对收敛性。注意到对于固定的$`m\in \mathbb{Z}_{+}`$有$`\frac{s_{m,N}}{N}\to 0,\quad N\to \infty.`$并且对于固定的$`m\in \mathbb{Z}_{+}`$有

$$
\left\lvert  \frac{1}{mz^{m}}\cdot  \frac{s_{m,N}}{N}  \right\rvert\le \frac{1}{\lvert z \rvert^{m} }.
$$

由控制收敛定理可知

$$
\mathrm{Re}\left( \sum_{m=1}^{\infty} \frac{1}{mz^{m}}\cdot \frac{s_{m,N}}{N}  \right)\to 0,\quad N\to \infty.
$$

并且可以验证这个收敛在$`\mathbb{C}\setminus \overline{D(0,1)}`$中的紧集上是一致的。换言之我们得到对于任何$`K\subset \mathbb{C}\setminus\overline{D(0,1)}`$为紧集，有

$$
\sup_{z\in K}\lvert u_{N}(z)-\log \lvert z \rvert  \rvert\to 0,\quad N\to \infty.
$$

又固定$`\lvert z \rvert<1`$，这里利用对称性

$$
\begin{align}u_{N}(z)&=\frac{1}{N}\sum_{n=1}^{N} \log \lvert 1-\overline{z_{n}}z \rvert\\&= \frac{1}{N}\mathrm{Re}\left( \sum_{n=1}^{N}\log(1-\overline{z_{n}}z) \right)\\ &= \frac{1}{N}\mathrm{Re}\left( -\sum_{n=1}^{N}\sum_{m=1}^{\infty} \frac{\overline{z_{n}}^{m}}{m}z^{m} \right)\\ &= \mathrm{Re}\left( - \sum_{m=1}^{\infty} \frac{1}{m} \frac{\overline{s_{m,N}}}{N} z^{m}\right).  \end{align}
$$

级数交换是因为绝对收敛性。利用类似上面的论证可以得出对于任何$`K\subset D(0,1)`$为紧集，有

$$
\sup_{z\in K} \lvert u_{N}(z) \rvert\to 0,\quad N\to \infty.
$$

至此我们证明了对于$`z\in \mathbb{C}\setminus S^{1}`$，有

$$
u_{N}(z)\to u(z):=\log^{+}\lvert z \rvert=\begin{cases}\log \lvert z \rvert,\quad \lvert z \rvert\ge 1\\0,\quad \lvert z \rvert<1   \end{cases}.
$$

并且这收敛在$`\mathbb{C}\setminus S^{1}`$的任何一个紧子集上一致。

**Step 2**：这一步是为下一步的分布计算作准备。固定$`K\subset \mathbb{C}`$为紧集，我们来证明

$$
\lVert u_{N}-u \rVert_{L^{1}(K)}\to 0,\quad N\to \infty.
$$

设$`0<\eta<1`$。主要的困难来自单位圆附近。设$`A_{\eta}=D(0,1+\eta)\setminus \overline{D(0,1-\eta)}`$.那么注意

$$
\int_{A_{\eta}}\lvert u_{N} \rvert \ \mathrm{d}A\le\frac{1}{N}\sum_{n=1}^{N}\int_{A_{\eta}} \lvert \log \lvert z-z_{n} \rvert  \rvert \ \mathrm{d}A(z)=\int_{A_{\eta}} \lvert \log \lvert z-z_{1} \rvert  \rvert \ \mathrm{d}A(z):=I(\eta).
$$

右侧等号来自于对称性。另一方面，注意对于$`R>0`$有

$$
\int_{D(0,R)}\lvert \log \lvert z \rvert  \rvert \ \mathrm{d}A(z)=\int_{0}^{R} r\lvert \log r \rvert \ \mathrm{d}r \int_{0}^{2\pi}\ \mathrm{d}\theta<\infty.
$$

即知$`\lvert \log \lvert z \rvert \rvert`$是$`\mathbb{C}`$上的局部可积函数，从而$`I(\eta)\to 0,\quad \eta\to 0+`$.

又注意$`|u|`$在$`A_{\eta}`$上有上界$`2`$，故也是局部可积的，于是有

$$
J(\eta)=\int_{A_{\eta}}\lvert u \rvert \ \mathrm{d}A\to 0,\quad \eta\to 0+.
$$

现在知道

$$
\begin{align}\lVert u_{N}-u \rVert _{L^{1}(K)}&\le\lVert u_{N}-u \rVert_{L^{1}(K\cap( \mathbb{C}\setminus A_{\eta}))}+ \int_{A_{\eta}}\lvert u_{N} \rvert \ \mathrm{d}A+\int_{A_{\eta}}\lvert u \rvert \ \mathrm{d}A\\ &\le \lVert u_{N}-u \rVert_{L^{1}(K\cap( \mathbb{C}\setminus A_{\eta}))}+I(\eta)+J(\eta) \end{align}
$$

给定误差$`\varepsilon>0`$时，先取$`\eta>0`$充分小使得$`I(\eta)+J(\eta)\le \frac{\varepsilon}{2}`$，此时存在$`N_{0}=N_{0}(\varepsilon)`$使得对于任何$`N\ge N_{0}`$都有$`\lVert u_{N}-u \rVert_{L^{1}(K)}\le \varepsilon`$.

**Step 3**：由熟知的分布计算知在分布意义下有

$$
\Delta u_{N}=\frac{1}{N}\sum_{n=1}^{N}2\pi\delta_{z_{n}}=2\pi\mu_{N},\quad \Delta u=2\pi \mu.
$$

（这里$`\mu_{N}`$和$`\mu`$被视作$`\mathbb{C}`$上的Borel测度）现在设$`\varphi\in C_{c}^{\infty}(\mathbb{C})`$，那么就有

$$
\begin{align}\langle \mu_{N} ,\varphi \rangle&= \langle \frac{1}{2\pi}\Delta u_{N} ,\varphi \rangle\\&= \frac{1}{2\pi}\langle u_{N} ,\Delta \varphi \rangle\\ &\to \frac{1}{2\pi}\langle  u ,\Delta \varphi \rangle= \langle \mu ,\varphi \rangle \end{align}.
$$

也就是有

$$
\mu_{N}\overset{\text{weak}}{\to}\mu,\quad N\to \infty.
$$
