# EE6407 ML 第 3 章：Bayesian Decision Theory

---

## 1. 基本概念（第 1–7 页）

**课件引例：鱼的分类**。ω1 表示鲈鱼（sea bass），ω2 表示鲑鱼（salmon），x 是鱼的亮度。

| 名称 | 符号 | 含义 |
|---|---|---|
| **Prior（先验概率）** | p(ωj) | 看到证据之前对类别的初始判断。只有两类时 p(ω1) + p(ω2) = 1 |
| **Class-conditional density（类条件概率密度）** | p(x \| ωj) | 已知类别是 ωj 时，特征 x 的分布 |
| **Posterior（后验概率）** | p(ωj \| x) | 观测到 x 之后，属于 ωj 的概率 |
| **Evidence（证据）** | p(x) | 归一化因子，对所有类都一样 |
| **Joint probability（联合概率）** | p(x, ωj) | 两个事件同时发生的概率 |

**为什么不能只用先验**【课堂】：老师的例子是班上 60% 男生、40% 女生，只按先验猜，下一个进门的同学永远猜“男生”。这样**所有样本都被分到同一类**，分类失去意义，而且全部女生都被分错，错误率高达 40%。所以必须加入新的证据（鱼的长度、亮度等特征 x），用**后验概率**来决策。

## **Bayes 定理**

设有 c 个类别 {ω1, …, ωc}，**x** 是特征向量：

$$
p(\omega_j\mid\mathbf{x}) = \frac{p(\mathbf{x}\mid\omega_j)\,p(\omega_j)}{p(\mathbf{x})},\qquad p(\mathbf{x}) = \sum_{j=1}^{c} p(\mathbf{x}\mid\omega_j)\,p(\omega_j)
$$

**判别函数** gi(**x**)：分类器把 **x** 分到 ωi，当且仅当

$$
g_i(\mathbf{x}) > g_j(\mathbf{x}) \quad \text{for all } j \neq i
$$

结构上就是先算出 c 个判别函数，再选最大的那个。Bayes 分类器的判别函数有三种**等价**写法：

$$
g_i(\mathbf{x}) = p(\omega_i\mid\mathbf{x})
\qquad
g_i(\mathbf{x}) = p(\mathbf{x}\mid\omega_i)\,p(\omega_i)
\qquad
g_i(\mathbf{x}) = \ln p(\mathbf{x}\mid\omega_i) + \ln p(\omega_i)
$$

最后一种用于计算题最方便。

> 一句话：**Bayes 分类器由类条件概率密度和先验概率共同决定。**

---

## 2. 正态（高斯）密度（第 11–14 页）

**一维**：
$$
p(x\mid\omega) = \frac{1}{\sqrt{2\pi}\,\sigma}\exp\!\left[-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^{2}\right] \sim N(\mu,\sigma^2)
$$

$$
\mu = \int_{-\infty}^{+\infty} x\,p(x\mid\omega)\,dx,\qquad
\sigma^2 = \int_{-\infty}^{+\infty} (x-\mu)^2\,p(x\mid\omega)\,dx
$$

性质：μ ± 2σ 之外，两侧各约占 2.5%。

**d 维**：

$$
p(\mathbf{x}\mid\omega) = \frac{1}{(2\pi)^{d/2}\,|\mathbf{C}|^{1/2}}\exp\!\left[-\frac{1}{2}(\mathbf{x}-\boldsymbol{\mu})^{T}\mathbf{C}^{-1}(\mathbf{x}-\boldsymbol{\mu})\right]
$$

其中 **μ** 是 d 维均值向量，**C** 是 d×d 协方差矩阵，|**C**| 和 **C**⁻¹ 分别是它的行列式和逆。二维时 (2π)^(d/2) = 2π。样本分布呈椭圆形，中心在 **μ**，形状由 **C** 决定。

---

## 【例题 1】用训练数据设计高斯 Bayes 分类器（第 22–26 页,24-S1 Q2(a) ）

**题目**：两类共 200 个训练样本（每类 100 个），假设数据服从正态分布，设计 Bayes 决策规则。

**第 1 步：MLE 估计参数(会给)**
$$
\hat{\boldsymbol\mu}_1=\begin{bmatrix}-0.1055\\-0.0974\end{bmatrix},\quad
\hat{\mathbf{C}}_1=\begin{bmatrix}1.0253&-0.0036\\-0.0036&0.8880\end{bmatrix};\qquad
\hat{\boldsymbol\mu}_2=\begin{bmatrix}2.0638\\3.0451\end{bmatrix},\quad
\hat{\mathbf{C}}_2=\begin{bmatrix}1.1884&-0.0130\\-0.0130&1.0198\end{bmatrix}
$$

**第 2 步：求行列式和逆矩阵**

2×2 矩阵求逆公式（**记忆**）：
$$
\begin{bmatrix}a&b\\c&d\end{bmatrix}^{-1}=\frac{1}{ad-bc}\begin{bmatrix}d&-b\\-c&a\end{bmatrix}
$$

$$
\begin{aligned}
|\hat{\mathbf{C}}_1| &= 1.0253\times0.8880-(-0.0036)^2 = 0.91045, & \sqrt{|\hat{\mathbf{C}}_1|} &= 0.9542\\
\hat{\mathbf{C}}_1^{-1} &= \frac{1}{0.91045}\begin{bmatrix}0.8880&0.0036\\0.0036&1.0253\end{bmatrix} = \begin{bmatrix}0.9753&0.0040\\0.0040&1.1261\end{bmatrix}\\[6pt]
|\hat{\mathbf{C}}_2| &= 1.1884\times1.0198-(-0.013)^2 = 1.21176, & \sqrt{|\hat{\mathbf{C}}_2|} &= 1.1008\\
\hat{\mathbf{C}}_2^{-1} &= \frac{1}{1.21176}\begin{bmatrix}1.0198&0.013\\0.013&1.1884\end{bmatrix} = \begin{bmatrix}0.8416&0.0107\\0.0107&0.9807\end{bmatrix}
\end{aligned}
$$

注意：原矩阵的非对角元素是负的，求逆后变成正的。

**第 3 步：写出类条件密度**（d = 2，所以 (2π)^(d/2) = 2π）

二次型公式（**记忆**）：
$$
\boldsymbol\Delta^T\begin{bmatrix}a&b\\b&c\end{bmatrix}\boldsymbol\Delta=a\Delta_1^2+2b\,\Delta_1\Delta_2+c\,\Delta_2^2
$$

$$
p(\mathbf{x}\mid\omega_1)=\frac{1}{2\pi\times0.9542}\exp\!\left[-\frac12\left(\mathbf{x}-\begin{bmatrix}-0.1055\\-0.0974\end{bmatrix}\right)^{T}\begin{bmatrix}0.9753&0.004\\0.004&1.1261\end{bmatrix}\left(\mathbf{x}-\begin{bmatrix}-0.1055\\-0.0974\end{bmatrix}\right)\right]
$$

$$
p(\mathbf{x}\mid\omega_2)=\frac{1}{2\pi\times1.1008}\exp\!\left[-\frac12\left(\mathbf{x}-\begin{bmatrix}2.0638\\3.0451\end{bmatrix}\right)^{T}\begin{bmatrix}0.8416&0.0107\\0.0107&0.9807\end{bmatrix}\left(\mathbf{x}-\begin{bmatrix}2.0638\\3.0451\end{bmatrix}\right)\right]
$$

**第 4 步：判别函数与决策规则**（先验 100/200 = 1/2）
$$
g_1(\mathbf{x}) = p(\mathbf{x}\mid\omega_1)\,p(\omega_1) = \tfrac{1}{2}\,p(\mathbf{x}\mid\omega_1),\qquad
g_2(\mathbf{x}) = p(\mathbf{x}\mid\omega_2)\,p(\omega_2) = \tfrac{1}{2}\,p(\mathbf{x}\mid\omega_2)
$$

$$
\begin{cases}
g_1(\mathbf{x}) > g_2(\mathbf{x}) & \Rightarrow\ \mathbf{x}\in\omega_1\\
g_2(\mathbf{x}) > g_1(\mathbf{x}) & \Rightarrow\ \mathbf{x}\in\omega_2\\
g_1(\mathbf{x}) = g_2(\mathbf{x}) & \Rightarrow\ \text{on the decision boundary (undecided)}
\end{cases}
$$

两类的协方差矩阵不同，所以决策边界是**二次曲线**（第 26 页图中是一条弧线）。

**【练习】分类 x = [1, 1]ᵀ**
$$
\begin{aligned}
\omega_1:\quad &\mathbf{x}-\hat{\boldsymbol\mu}_1 = [1.1055,\ 1.0974]^T\\
&q_1 = 0.9753(1.1055)^2 + 2(0.004)(1.1055)(1.0974) + 1.1261(1.0974)^2\\
&\phantom{q_1} = 1.1919+0.0097+1.3562 = 2.5578\\
&p(\mathbf{x}\mid\omega_1) = \frac{e^{-2.5578/2}}{2\pi\times0.9542} = \frac{0.2783}{5.9954} = 0.04643\\
&g_1 = \tfrac12\times0.04643 = 0.02321\\[8pt]
\omega_2:\quad &\mathbf{x}-\hat{\boldsymbol\mu}_2 = [-1.0638,\ -2.0451]^T\\
&q_2 = 0.8416(1.0638)^2 + 2(0.0107)(-1.0638)(-2.0451) + 0.9807(2.0451)^2\\
&\phantom{q_2} = 5.1009\\
&p(\mathbf{x}\mid\omega_2) = \frac{e^{-5.1009/2}}{2\pi\times1.1008} = \frac{0.0780}{6.9165} = 0.01128\\
&g_2 = \tfrac12\times0.01128 = 0.00564
\end{aligned}
$$

g1 > g2，所以 **x ∈ ω1**。用对数形式算：ln g1 = −1.9251，ln g2 = −3.3396，结论相同。

---

## 5. 朴素贝叶斯 Naïve Bayes （第 53–71 页）

### 5.1 推导（第 53–55 页）

先用链式法则展开：

$$
\begin{aligned}
p(\mathbf{x}\mid\omega_j)\,p(\omega_j) &= p(x_1,x_2,\dots,x_d,\omega_j)\\
&= p(x_1\mid x_2,\dots,x_d,\omega_j)\,p(x_2\mid x_3,\dots,x_d,\omega_j)\cdots p(x_d\mid\omega_j)\,p(\omega_j)
\end{aligned}
$$

**朴素假设Conditional independence**：给定类别时，各特征相互独立。
$$
p(x_i\mid x_{i+1},\dots,x_d,\omega_j) = p(x_i\mid\omega_j)
$$

于是

$$
p(\mathbf{x}\mid\omega_j)\,p(\omega_j) = \prod_{i=1}^{d}p(x_i\mid\omega_j)\;p(\omega_j),\qquad
p(\omega_j\mid\mathbf{x}) = \frac{\prod_{i=1}^{d}p(x_i\mid\omega_j)\,p(\omega_j)}{p(\mathbf{x})}
$$

**三种类型**：

1. **Gaussian NB**：用于连续数据；
2. **Bernoulli NB**：用于特征取二值的离散数据；
3. **Multinomial NB**：用于文本分类，用词频表示文本。

### 5.2 【例题 3】Gaussian NB（第 56 页）24-S1 Q2(b)

**题目**：class 1 和 class 2 分别有 500 和 300 个训练样本，两类的均值向量和协方差矩阵（MLE 估计）如下。设计 Naïve Bayes 决策规则，分类测试样本 **x**₁ = [0.567, 1.101]ᵀ，并写出所作的假设。
$$
\mathbf m_1=\begin{bmatrix}0.026\\0.048\end{bmatrix},\quad
\mathbf m_2=\begin{bmatrix}1.542\\2.011\end{bmatrix},\qquad
\mathbf C_1=\begin{bmatrix}0.942&0.012\\0.012&1.087\end{bmatrix},\quad
\mathbf C_2=\begin{bmatrix}0.945&0.054\\0.054&1.037\end{bmatrix}
$$

**第 1 步：假设**

1. 每个特征在每一类中都服从**一维高斯分布**；

**第 2 步：决策规则**
$$
g_i(\mathbf x)=p(x_1\mid\omega_i)\,p(x_2\mid\omega_i)\,P(\omega_i),\qquad
p(x_j\mid\omega_i)=\frac{1}{\sqrt{2\pi}\,\sigma_{ij}}\exp\!\left[-\frac12\left(\frac{x_j-\mu_{ij}}{\sigma_{ij}}\right)^2\right]
$$

$$
\text{Decide }\omega_1\text{ if } g_1(\mathbf x)>g_2(\mathbf x);\ \text{otherwise }\omega_2
$$

参数：

$$
\omega_1:\ \mu_{11}=0.026,\ \sigma_{11}^2=0.942;\quad \mu_{12}=0.048,\ \sigma_{12}^2=1.087
$$

$$
\omega_2:\ \mu_{21}=1.542,\ \sigma_{21}^2=0.945;\quad \mu_{22}=2.011,\ \sigma_{22}^2=1.037
$$

**第 3 步：代入 x₁ 计算**

类 1：

$$
\begin{aligned}
p(0.567\mid\omega_1)&=\frac{1}{\sqrt{2\pi(0.942)}}\exp\!\left[-\frac{(0.541)^2}{2(0.942)}\right]=\frac{e^{-0.1554}}{2.4329}=\frac{0.8561}{2.4329}=0.3519\\[6pt]
p(1.101\mid\omega_1)&=\frac{1}{\sqrt{2\pi(1.087)}}\exp\!\left[-\frac{(1.053)^2}{2(1.087)}\right]=\frac{e^{-0.5101}}{2.6134}=\frac{0.6005}{2.6134}=0.2298\\[6pt]
g_1(\mathbf x_1)&=0.3519\times0.2298\times0.625=\mathbf{0.05053}
\end{aligned}
$$

类 2：

$$
\begin{aligned}
p(0.567\mid\omega_2)&=\frac{1}{\sqrt{2\pi(0.945)}}\exp\!\left[-\frac{(-0.975)^2}{2(0.945)}\right]=\frac{e^{-0.5030}}{2.4367}=\frac{0.6047}{2.4367}=0.2482\\[6pt]
p(1.101\mid\omega_2)&=\frac{1}{\sqrt{2\pi(1.037)}}\exp\!\left[-\frac{(-0.910)^2}{2(1.037)}\right]=\frac{e^{-0.3993}}{2.5526}=\frac{0.6708}{2.5526}=0.2628\\[6pt]
g_2(\mathbf x_1)&=0.2482\times0.2628\times0.375=\mathbf{0.02446}
\end{aligned}
$$

**第 4 步：结论**
$$
g_1(\mathbf x_1)=0.05053>g_2(\mathbf x_1)=0.02446\ \Rightarrow\ \mathbf x_1\in\omega_1
$$

**易错点**：

- 一维高斯的分母是 √(2πσ²)，要开根号；
- 先验不相等（0.625 和 0.375），不能漏乘；

### 5.3 【例题 4】Bernoulli NB：Pass/Fail 分类（第 57–63 页） 24-S2 Q3(a) ，25-S1 Q3(a) Bernoulli NB

设成功概率为 r，失败概率为 q = 1 − r：

$$
p(x) = P(X=x) = \begin{cases} r, & x = 1\\ 1-r, & x = 0\end{cases}
$$

### 

训练数据：

| Confident | Studied | Sick | Result |
|---|---|---|---|
| Yes | No | No | Fail |
| Yes | No | Yes | Pass |
| No | Yes | Yes | Fail |
| No | Yes | No | Pass |
| Yes | Yes | Yes | Pass |

**任务**：分类 **x** = (Confident = Yes, Studied = Yes, Sick = No)。记 ω1 = Pass，ω2 = Fail；X1 = Confident，X2 = Studied，X3 = Sick。

**第 1 步：先验**（Pass 有 3 个，Fail 有 2 个）

$$
p(\omega_1) = \frac35 = 0.6,\qquad p(\omega_2) = \frac25 = 0.4
$$

**第 2 步：各特征的类条件概率**

Pass 是第 2、4、5 行，Fail 是第 1、3 行：

$$
\begin{aligned}
&p(x_1=\text{Yes}\mid\omega_1)=\frac23 \ (\text{第 2、5 行}),\quad
p(x_2=\text{Yes}\mid\omega_1)=\frac23 \ (\text{第 4、5 行}),\quad
p(x_3=\text{No}\mid\omega_1)=\frac13 \ (\text{第 4 行})\\[4pt]
&p(x_1=\text{Yes}\mid\omega_2)=\frac12 \ (\text{第 1 行}),\quad
p(x_2=\text{Yes}\mid\omega_2)=\frac12 \ (\text{第 3 行}),\quad
p(x_3=\text{No}\mid\omega_2)=\frac12 \ (\text{第 1 行})
\end{aligned}
$$

**第 3 步：相乘**

$$
p(\mathbf{x}\mid\omega_1)\,p(\omega_1) = \frac23\times\frac23\times\frac13\times\frac35 = \frac{4}{45} \approx 0.0889
$$

$$
p(\mathbf{x}\mid\omega_2)\,p(\omega_2) = \frac12\times\frac12\times\frac12\times\frac25 = \frac{1}{20} = 0.05
$$

**第 4 步：比较**。p(**x**) 是公共分母，可以忽略。0.0889 > 0.05，所以**预测为 Pass**。

如果要算后验概率：

$$
p(\text{Pass}\mid\mathbf{x}) = \frac{0.0889}{0.0889+0.05} = 0.64,\qquad p(\text{Fail}\mid\mathbf{x}) = 0.36
$$

> **对照考题**：24-S2 Q3(a) 和 25-S1 Q3(a) 都是这个结构。三个条件概率同样是 2/3、2/3、1/3 和 1/2、1/2、1/2，先验同样是 3/5 和 2/5，答案也是 ω1。

### 5.4【例题 5】Multinomial NB：文本分类（第 64–70 页）25-S1 Q3(b) 

训练数据：

| Text | Category |
|---|---|
| "A great game" | Sports |
| "The election was over" | Not sports |
| "Very clean match" | Sports |
| "A clean but forgettable game" | Sports |
| "It was a close election" | Not sports |

**任务**：分类 "A very close game"。

**第 1 步：先验**
$$
p(\text{Sports}) = \frac35,\qquad p(\text{Not sports}) = \frac25
$$

**第 2 步：统计词数**

- Sports 共 **11** 个词：a×2，great×1，game×2，very×1，clean×2，match×1，but×1，forgettable×1；
- Not sports 共 **9** 个词：the×1，election×2，was×2，over×1，it×1，a×1，close×1；
- 所有训练文本中词表 **d = 14** 个：a，great, game, the, election, was, over, very, clean, match, but, forgettable, it, close。

**第 3 步：Laplace 平滑（加 1）**：
$$
p(x_i\mid\omega_j) = \frac{\text{counts}(x_i,\omega_j)+1}{\sum_{k=1}^{d}\big(\text{counts}(x_k,\omega_j)+1\big)} = \frac{\text{counts}(x_i,\omega_j)+1}{\sum_{k=1}^{d}\text{counts}(x_k,\omega_j)+d}
$$

Sports 的分母是 11 + 14 = 25，Not sports 的分母是 9 + 14 = 23：

| Word | p(word \| Sports) | p(word \| Not sports) |
|---|---|---|
| a | (2+1)/25 = 3/25 | (1+1)/23 = 2/23 |
| very | (1+1)/25 = 2/25 | (0+1)/23 = 1/23 |
| close | (0+1)/25 = 1/25 | (1+1)/23 = 2/23 |
| game | (2+1)/25 = 3/25 | (0+1)/23 = 1/23 |

**第 5 步：相乘**（分母 p(A very close game) 两边相同，可以不算）
$$
p(\text{Sports}\mid\text{text}) \propto \frac{3}{25}\times\frac{2}{25}\times\frac{1}{25}\times\frac{3}{25}\times\frac35 = 2.765\times10^{-5}
$$

$$
p(\text{Not sports}\mid\text{text}) \propto \frac{2}{23}\times\frac{1}{23}\times\frac{2}{23}\times\frac{1}{23}\times\frac25 = 5.718\times10^{-6}
$$

2.765×10⁻⁵ > 5.718×10⁻⁶，所以**分类为 Sports**（后验约为 0.83）。

**易错点**：**测试文本中重复出现的词要重复相乘。**

### 5.6 朴素贝叶斯的优点（第 71 页）

1. **只需要少量训练数据**就能估计参数；
2. **速度极快**：各特征的类条件分布解耦了，每个都能作为一维分布单独估计，这也**缓解了维数灾难**。









## 3. 最大似然参数估计 MLE（第 15–21 页）

实际问题中 p(ωi) 和 p(**x**|ωi) 都不知道，要用训练样本估计：

- 先验：p(ωi) = ni / n，即该类样本数除以总样本数；
- 均值向量和协方差矩阵：用 MLE 估计。

**设定**：

- 有 c 个数据集 D1, …, Dc，Dj 中的样本独立地从 p(**x**|ωj) ~ N(**μ**j, **C**j) 抽取；
- Di 中的样本不提供关于 **μ**j、**C**j（i ≠ j）的任何信息，所以**每一类可以单独估计**；
- 于是得到 c 个独立的问题：用样本集 D 估计参数向量 **θ**（由 **μ** 和 **C** 组成）。

**似然与对数似然**（样本独立，所以可以连乘）：

$$
p(D\mid\boldsymbol\theta) = \prod_{k=1}^{n} p(\mathbf{x}_k\mid\boldsymbol\theta),\qquad
l(\boldsymbol\theta) = \ln p(D\mid\boldsymbol\theta) = \sum_{k=1}^{n}\ln p(\mathbf{x}_k\mid\boldsymbol\theta)
$$

$$
\hat{\boldsymbol\theta} = \arg\max_{\boldsymbol\theta}\, l(\boldsymbol\theta),\qquad
\text{必要条件：}\ \frac{\partial l(\boldsymbol\theta)}{\partial\boldsymbol\theta} = \sum_{k=1}^{n}\frac{\partial \ln p(\mathbf{x}_k\mid\boldsymbol\theta)}{\partial\boldsymbol\theta} = 0
$$

ln 单调递增，所以最大化 l(**θ**) 和最大化似然是等价的。

**Case 1：只有 μ 未知**
$$
\begin{aligned}
\ln p(\mathbf{x}_k\mid\boldsymbol\mu) &= -\frac{1}{2}\ln\!\left[(2\pi)^d|\mathbf{C}|\right] - \frac{1}{2}(\mathbf{x}_k-\boldsymbol\mu)^T\mathbf{C}^{-1}(\mathbf{x}_k-\boldsymbol\mu) \\[4pt]
\frac{\partial \ln p(\mathbf{x}_k\mid\boldsymbol\mu)}{\partial\boldsymbol\mu} &= \mathbf{C}^{-1}(\mathbf{x}_k-\boldsymbol\mu) \\[4pt]
\sum_{k=1}^{n}\mathbf{C}^{-1}(\mathbf{x}_k-\hat{\boldsymbol\mu}) &= 0
\;\;\xrightarrow{\ \text{左乘 } \mathbf{C}\ }\;\;
\hat{\boldsymbol\mu} = \frac{1}{n}\sum_{k=1}^{n}\mathbf{x}_k
\end{aligned}
$$

**Case 2：μ 和 C 都未知**

$$
\hat{\boldsymbol\mu} = \frac{1}{n}\sum_{k=1}^{n}\mathbf{x}_k,\qquad
\hat{\mathbf{C}} = \frac{1}{n}\sum_{k=1}^{n}(\mathbf{x}_k-\hat{\boldsymbol\mu})(\mathbf{x}_k-\hat{\boldsymbol\mu})^T
$$

注意 Ĉ 的分母是 **n**，不是 n−1。



## 4. 高斯混合模型 GMM 与 EM 算法

### 4.1 为什么需要 GMM

有些类的数据是**多峰（multimodal）**的。例如课件中 class 2 由上下两团组成，用单个高斯拟合效果差。GMM 用多个高斯的加权和来建模：

$$
p(\mathbf{x}\mid\omega) = \sum_{i=1}^{m}\alpha_i\,N(\mathbf{x}\mid\boldsymbol\mu_i,\mathbf{C}_i),\qquad \sum_{i=1}^{m}\alpha_i = 1
$$

其中 m 是高斯分量个数，αi 是第 i 个分量的权重。

### 4.2 参数估计：为什么不能直接求闭式解

对数似然：

$$
l(\boldsymbol\theta) = \sum_{k=1}^{n}\ln p(\mathbf{x}_k\mid\boldsymbol\theta) = \sum_{k=1}^{n}\ln\sum_{i=1}^{m} p(\mathbf{x}_k\mid\alpha_i,\boldsymbol\mu_i,\mathbf{C}_i)
$$

定义**责任度** γik = p(oi | **x**k)，表示样本 **x**k 属于第 i 个分量 oi 的概率。由 Bayes 定理：

$$
\gamma_{ik} = p(o_i\mid\mathbf{x}_k) = \frac{p(\mathbf{x}_k\mid o_i)\,\alpha_i}{\sum_{l=1}^{m} p(\mathbf{x}_k\mid o_l)\,\alpha_l}
$$

令 l(**θ**) 对 **μ**i、**C**i、αi 的导数为 0，得到：

$$
\boldsymbol\mu_i = \frac{\sum_{k=1}^{n}\gamma_{ik}\,\mathbf{x}_k}{\sum_{k=1}^{n}\gamma_{ik}},\qquad
\mathbf{C}_i = \frac{\sum_{k=1}^{n}\gamma_{ik}(\mathbf{x}_k-\boldsymbol\mu_i)(\mathbf{x}_k-\boldsymbol\mu_i)^T}{\sum_{k=1}^{n}\gamma_{ik}},\qquad
\alpha_i = \frac{1}{n}\sum_{k=1}^{n}\gamma_{ik}
$$

**问题**：αi、**μ**i、**C**i 依赖于 γik，而 γik 又依赖于 αi、**μ**i、**C**i，两者相互耦合，**无法写出闭式解**，所以要用 **EM 算法**迭代求解。

### 4.3 EM 算法步骤

**(1) Initialization**：令 j = 0，随机初始化 α̂i(0)、**μ̂**i(0)、**Ĉ**i(0)。

**(2) Estimation（E 步）**：令 j = j + 1，用第 j−1 次的参数计算

$$
p(\mathbf{x}_k\mid o_i) = \frac{1}{(2\pi)^{d/2}\sqrt{|\hat{\mathbf{C}}_i(j-1)|}}\exp\!\left[-\frac12\big(\mathbf{x}_k-\hat{\boldsymbol\mu}_i(j-1)\big)^T\hat{\mathbf{C}}_i^{-1}(j-1)\big(\mathbf{x}_k-\hat{\boldsymbol\mu}_i(j-1)\big)\right]
$$

$$
\gamma_{ik}(j) = \frac{p(\mathbf{x}_k\mid o_i)\,\hat\alpha_i(j-1)}{\sum_{l=1}^{m}p(\mathbf{x}_k\mid o_l)\,\hat\alpha_l(j-1)}
$$

**(3) Maximization（M 步）**：用 γik(j) 更新参数
$$
\hat{\boldsymbol\mu}_i(j) = \frac{\sum_{k}\gamma_{ik}(j)\,\mathbf{x}_k}{\sum_{k}\gamma_{ik}(j)},\qquad
\hat{\mathbf{C}}_i(j) = \frac{\sum_{k}\gamma_{ik}(j)\,[\mathbf{x}_k-\hat{\boldsymbol\mu}_i(j)][\mathbf{x}_k-\hat{\boldsymbol\mu}_i(j)]^T}{\sum_{k}\gamma_{ik}(j)},\qquad
\hat\alpha_i(j) = \frac{1}{n}\sum_{k}\gamma_{ik}(j)
$$

**(4)** 回到 (2)，直到满足停止条件（例如达到最大迭代次数）。

### 4.4 分量个数选多少（第 46–52 页）

- 实际中常常不知道有几个分量（高维数据也画不出来看），只能先猜个数，再用 EM 求参数。
- 猜 3 个分量：α = [0.0523, 0.5040, 0.4437]，**第一个分量的权重很小**。
- 猜 5 个分量：α = [0.4670, 0.0333, 0.0564, 0.0206, 0.4227]，**有三个分量的权重很小**。
- class 1 用 2 个分量、class 2 用 5 个分量时，决策边界变得非常曲折。

**结论（Observations）**：

1. 分量太多 → 决策边界更复杂 → 训练集表现更好、测试集更差，即**过拟合**；
2. 分量过多会出现**一些很小的 α**。可以据此确定合适的分量个数，去掉权重很小的分量，从而缓解过拟合。
