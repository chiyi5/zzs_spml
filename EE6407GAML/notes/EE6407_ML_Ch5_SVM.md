# EE6407 ML 第 5 章：Support Vector Machines (SVM)

> **老师课上透露的考试信息**（第 5 讲录音）：
>
> - ★★★ 讲到**非线性可分时怎样求 b** 时，老师原话：“I think this is important. **In the past years I often use this part in the exam.** Maybe in this year.” 要点是**只用 0 < α < C 的支持向量求 b，再取平均**。见第 8.5 节和第 13 节。
>

---

## 1. 动机：分得对，还要分得有把握（第 1–5 页）

- 两类样本，类别标签 d 取 **+1 或 −1**（SVM 的惯例，和 LDA 的 ω1、ω2 对应）。
- 线性分类的目标：找一个**超平面**把两类分开。

**A、B、C 三个测试点（第 3–4 页）**：三个点都在 +1 一侧。

- A 离超平面很远，我们很有把握它是 +1；
- C 离超平面很近，虽然判为 +1，但超平面稍微动一下，C 就可能被判成 −1。

所以好的分类器要做到两点：

1. **correctly**：分类正确；
2. **confidently**：所有样本都**离超平面尽量远**。

**第 5 页的对比**：两条直线都能把训练样本全部分对，但 (b) 更好，因为样本离 (b) 的超平面更远。

> (a) 中有几个样本离边界很近，如果来一个和它们很像、只是某个特征稍有不同的新样本，就很可能被分错。这里用到的“离边界越远置信度越高”，就是上一章 LDA 讲过的 r = g(x)/‖w‖，**这一性质对所有线性分类器都成立**。

---

## 2. 问题表述：间隔与支持向量（第 6–14 页）

### 2.1 超平面与决策规则

$$
\mathbf w^T\mathbf x+b=0
$$

- **w** 是权向量，b 是偏置（和 LDA 的 w0 是同一个东西，SVM 习惯写成 b）；
- d = +1 的样本：**w**ᵀ**x** + b > 0；d = −1 的样本：**w**ᵀ**x** + b < 0。

### 2.2 间隔（margin of separation）

- **间隔**：超平面和**离它最近的样本点**之间的距离。
- **SVM 的目标**：找到**间隔最大**的那个超平面，称为**最优超平面（optimal hyperplane）**

### 2.3 点到超平面的距离

和 LDA 完全相同：

$$
\mathbf x=\mathbf x_p+r\frac{\mathbf w}{\|\mathbf w\|},\qquad
g(\mathbf x)=\mathbf w^T\mathbf x_p+b+r\frac{\mathbf w^T\mathbf w}{\|\mathbf w\|}=g(\mathbf x_p)+r\|\mathbf w\|,\qquad
r=\frac{g(\mathbf x)}{\|\mathbf w\|}
$$

### 2.4 缩放与支持向量

数据线性可分时，总可以**缩放 w 和 b**（同乘一个正数，超平面不变），使得：

$$
\mathbf w^T\mathbf x+b\ge 1\ \ (d=+1),\qquad \mathbf w^T\mathbf x+b\le -1\ \ (d=-1)
$$

- **支持向量（support vectors）**：使上式**取等号**的样本，也就是落在 **w**ᵀ**x** + b = +1 和 **w**ᵀ**x** + b = −1 这两条平行超平面上的点。
- 支持向量是**离决策面最近**、因而**最难分类**的样本。
- 这种分类器叫“支持向量机”，是因为最后的超平面**只由支持向量决定**。

### 2.5 间隔的大小

支持向量 **x**⁽ˢ⁾ 到最优超平面的代数距离：

$$
r=\frac{g(\mathbf x^{(s)})}{\|\mathbf w\|}=
\begin{cases}\dfrac{1}{\|\mathbf w\|}, & d^{(s)}=+1\\[8pt] \dfrac{-1}{\|\mathbf w\|}, & d^{(s)}=-1\end{cases}
\qquad\Rightarrow\qquad
\boxed{\,\rho=\frac{2}{\|\mathbf w\|}\,}
$$

**最大化间隔 ρ 等价于最小化 ‖w‖。**

同时要满足分类正确：

$$
d(i)\big[\mathbf w^T\mathbf x(i)+b\big]\ge 1,\qquad i=1,\dots,N
$$

d(i) = +1 时就是 ≥ 1；d(i) = −1 时两边乘 −1，变成 ≤ −1。这就是标签必须用 +1/−1 的原因。

---

## 3. 线性可分情况的 primal 问题（第 15 页）★★

$$
\min_{\mathbf w,b}\ J(\mathbf w)=\frac12\mathbf w^T\mathbf w
\qquad\text{s.t.}\quad d(i)\big[\mathbf w^T\mathbf x(i)+b\big]\ge 1,\quad i=1,\dots,N
$$

- **目标函数**：ρ = 2/‖**w**‖，最大化间隔等价于最小化 ‖**w**‖，再等价于最小化 ½‖**w**‖²。用平方是为了可导、便于求解，前面的 ½ 是为了求导时和 2 约掉。
- **约束**：保证每个样本**都被正确分类**，而且离超平面至少有函数间隔 1。**每个训练样本对应一个约束**，N 个样本就有 N 个约束。
- **性质（第 16 页）**：J(**w**) 是 **w** 的**凸函数**，约束对 **w** 是**线性**的，所以是一个凸二次规划问题，可以用**拉格朗日乘子法**求解。

---

## 4. 拉格朗日函数与 KKT 条件（第 16–19 页）

### 4.1 拉格朗日函数

$$
L(\mathbf w,b,\alpha)=\frac12\mathbf w^T\mathbf w-\sum_{i=1}^{N}\alpha(i)\Big(d(i)\big[\mathbf w^T\mathbf x(i)+b\big]-1\Big),\qquad \alpha(i)\ge 0
$$

α(i) 是**拉格朗日乘子**，非负，**每个约束（即每个训练样本）对应一个**。

> 为什么是减号：标准形式的不等式约束写成 g(x) ≤ 0，拉格朗日函数是 f(x) + λg(x)。SVM 的约束 d(i)[wᵀx(i)+b] − 1 ≥ 0，改写成 −(d(i)[wᵀx(i)+b] − 1) ≤ 0。

### 4.2 两个最优条件

**条件 1**：对 **w** 求偏导

$$
\frac{\partial L}{\partial\mathbf w}=\frac12\times2\mathbf w-\sum_{i=1}^{N}\alpha(i)d(i)\mathbf x(i)=0
\quad\Rightarrow\quad
\boxed{\,\mathbf w=\sum_{i=1}^{N}\alpha(i)d(i)\mathbf x(i)\,}
$$

**条件 2**：对 b 求偏导

$$
\frac{\partial L}{\partial b}=-\sum_{i=1}^{N}\alpha(i)d(i)=0
\quad\Rightarrow\quad
\boxed{\,\sum_{i=1}^{N}\alpha(i)d(i)=0\,}
$$

- **w 是训练样本的加权和**，样本 i 的权重是 α(i)d(i)。只要求出 α，**w** 就能直接算出来。
- 条件 2 的含义：**正类支持向量的 α 之和 = 负类支持向量的 α 之和**。所以**两类都必须有支持向量**（只有一类的话，和不可能为 0）；但两类支持向量的**个数不一定相等**。

### 4.3 KKT 条件（第 18–19 页）

最优解处必须满足：

$$
\alpha(i)\Big\{d(i)\big[\mathbf w^T\mathbf x(i)+b\big]-1\Big\}=0,\qquad \alpha(i)\ge 0
$$

这叫**互补松弛条件**：两个因子至少有一个为 0。

- 若样本**不在**间隔边界上，即 d(i)[**w**ᵀ**x**(i)+b] > 1，则必须 **α(i) = 0**；
- 只有**在间隔边界上**的样本（取等号的点）才可能 **α(i) > 0**，这些就是**支持向量**。

所以绝大多数样本的 α = 0，对 **w** 没有贡献，**超平面只由支持向量决定**。

---

> 

---

## 6. 求出 w 和 b（第 23–24 页）★★★ 计算题核心

**求 w**：只有支持向量的 α > 0，所以

$$
\mathbf w^*=\sum_{i=1}^{N}\alpha(i)d(i)\mathbf x(i)=\sum_{\alpha(i)>0}\alpha(i)d(i)\mathbf x(i)
$$

**求 b**：支持向量满足 d(i)[**w**ᵀ**x**(i) + b] = 1，且 d(i)² = 1，所以

$$
b^*=\frac{1}{d(i)}-(\mathbf w^*)^T\mathbf x(i)=d(i)-(\mathbf w^*)^T\mathbf x(i)
$$

理论上用一个支持向量就够了【课堂】。实际中由于计算误差，**每个支持向量都算一个 b，再取平均**：

$$
b^*=\frac{1}{N_s}\sum_{\alpha(i)>0}\Big[d(i)-(\mathbf w^*)^T\mathbf x(i)\Big]
$$

Ns 是支持向量的个数。

**结论（第 24 页）**：大多数 α(i) 为 0；α(i) ≠ 0 的样本就是支持向量；**最优超平面只由支持向量决定**。

---

## 7. 课件例子与讨论（第 25–30 页）

- **例 1（第 25–26 页）**：两团分得很开的数据，只有 **2 个支持向量**，每类各一个，超平面在两团正中间。
- **例 2（第 27–30 页）**：多了一个靠近对方的 +1 样本。
  - **第 29 页**的超平面：间隔较大，但有 **1 个训练样本被分错**；
  - **第 30 页**的超平面：**训练样本全部分对**，但有些样本离边界很近，间隔很小。

**讨论题：哪个更好？为什么？（第 28 页）**

> 【课堂】老师倾向于**间隔大、但有 1 个训练误差**的那个。理由是分类器最终是给**测试数据**用的：间隔越大，未来数据被分错的风险越小，**最大化间隔就是最小化测试数据的误分类风险**。全部分对但间隔很小的超平面，泛化能力反而差。
>
> 但如果坚持“每个样本都分对”的约束，那个样本的约束 d(i)[wᵀx(i)+b] ≥ 1 就无法满足，硬间隔 SVM 求不出第 29 页那样的解。这就引出了**软间隔**（第 8 节）。

---

## 8. 非线性可分：软间隔（第 31–40 页）

### 8.1 软间隔与两种违反情况（第 31–33 页）

实际数据几乎不可能 100% 分对（两类在某个区域混在一起），总有样本违反 d(i)[**w**ᵀ**x**(i)+b] ≥ 1。此时称间隔是 **soft** 的。违反有两种：

- **(a)** 样本落在**间隔区域内**，但仍在超平面**正确的一侧**（能分对）；
- **(b)** 样本落在超平面**错误的一侧**（会分错）。

### 8.2 松弛变量 ξ（第 34 页）

给每个样本引入**非负**的松弛变量 ξ(i)，把约束放宽成：

$$
d(i)\big[\mathbf w^T\mathbf x(i)+b\big]\ge 1-\xi(i),\qquad \xi(i)\ge 0
$$

ξ(i) 衡量样本 i 偏离“理想可分”条件的程度：

| ξ(i) | 样本位置 | 分类结果 |
|---|---|---|
| ξ(i) = 0 | 在间隔外，或正好在间隔边界上 | 正确 |
| 0 < ξ(i) ≤ 1 | 在间隔区域内，**正确的一侧** | 正确 |
| ξ(i) > 1 | 超平面**错误的一侧** | 错误 |

### 8.3 primal 问题（第 35 页）★★

$$
\min_{\mathbf w,b,\xi}\ J(\mathbf w,b,\xi)=\frac12\mathbf w^T\mathbf w+C\sum_{i=1}^{N}\xi(i)
$$

$$
\text{s.t.}\quad d(i)\big[\mathbf w^T\mathbf x(i)+b\big]\ge 1-\xi(i),\qquad \xi(i)\ge 0,\qquad i=1,\dots,N
$$

- **C 是超参数**，由用户给定，或用验证数据确定。
- C 是松弛变量项的**权重**：把两个目标（间隔大、违反少）合成一个目标函数时，要用权重平衡。工具箱里如果不设，**默认 C = 1**。

### 8.4 拉格朗日函数、KKT 与对偶问题（第 36–37 页）

两类约束各配一组乘子：α(i) 对应修改后的约束，β(i) 对应 ξ(i) ≥ 0。

$$
L=\frac12\mathbf w^T\mathbf w+C\sum_{i=1}^{N}\xi(i)-\sum_{i=1}^{N}\beta(i)\xi(i)-\sum_{i=1}^{N}\alpha(i)\Big\{d(i)\big[\mathbf w^T\mathbf x(i)+b\big]-1+\xi(i)\Big\}
$$

KKT 条件：

$$
\alpha(i)\Big\{d(i)\big[\mathbf w^T\mathbf x(i)+b\big]-1+\xi(i)\Big\}=0,\qquad \beta(i)\xi(i)=0,\qquad \alpha(i)\ge0,\qquad \beta(i)\ge0
$$

对偶问题（推导和可分情况类似，课件略去）：

$$
\max_{\alpha}\ Q(\alpha)=\sum_{i=1}^{N}\alpha(i)-\frac12\sum_{i=1}^{N}\sum_{j=1}^{N}\alpha(i)\alpha(j)d(i)d(j)\mathbf x^T(i)\mathbf x(j)
\qquad\text{s.t.}\quad \sum_{i=1}^{N}\alpha(i)d(i)=0,\quad \boxed{0\le\alpha(i)\le C}
$$

**和可分情况唯一的区别**：α 多了一个**上界 C**。C 从目标函数“搬”到了约束里【课堂】。

### 8.5 求 w 和 b ★★★（老师：往年经常考）

**求 w**：和可分情况相同

$$
\mathbf w^*=\sum_{\alpha(i)>0}\alpha(i)d(i)\mathbf x(i)
$$

**求 b**：这一步和可分情况**不同**。先推出哪些支持向量能用。

对 ξ(i) 求偏导：

$$
\frac{\partial L}{\partial\xi(i)}=C-\beta(i)-\alpha(i)=0\quad\Rightarrow\quad \beta(i)=C-\alpha(i)
$$

代入 KKT 条件 β(i)ξ(i) = 0：

$$
\big[C-\alpha(i)\big]\,\xi(i)=0
$$

对 α(i) > 0 的支持向量，分两种情况：

1. 若 **ξ(i) > 0**，则 C − α(i) = 0，即 **α(i) = C**。这类样本在间隔内，甚至在错误一侧；
2. 若 **α(i) < C**，则 C − α(i) > 0，必有 **ξ(i) = 0**。这类样本**正好在间隔边界上**。

只有第 2 类满足 d(i)[**w**ᵀ**x**(i) + b] = 1，所以**只能用 0 < α(i) < C 的支持向量**求 b：

$$
b^*=d(i)-(\mathbf w^*)^T\mathbf x(i),\qquad
\boxed{\,b^*=\frac{1}{N_s}\sum_{0<\alpha(i)<C}\Big[d(i)-(\mathbf w^*)^T\mathbf x(i)\Big]\,}
$$

这里的 Ns 是 **0 < α(i) < C 的支持向量个数**，不是全部支持向量的个数。

> 【课堂】老师原话：“I think this is important. **In the past years I often use this part in the exam.** … Use all the support vectors whose alpha value is less than C … then take the average.”
>
> 可分情况下，所有支持向量都在间隔边界上，直接用就行；不可分情况下，大部分支持向量的 α = C，不在边界上，**用它们求 b 会出错**。

### 8.6 α 与样本位置的对应关系 ★（判断题、简答题常用）【课件 p.18、38–39】

| α(i) | ξ(i) | 样本位置 | 是否支持向量 | 能否用来求 b |
|---|---|---|---|---|
| α = 0 | 0 | 在间隔外，分类正确 | 否 | 否 |
| 0 < α < C | 0 | **正好在间隔边界上**，d·g = 1 | 是 | **能** |
| α = C | 0 < ξ ≤ 1 | 在间隔内，正确的一侧 | 是 | 否 |
| α = C | ξ > 1 | 错误的一侧（被分错） | 是 | 否 |

（α = C 且 ξ 恰好为 0 的边界情况理论上可能出现，考试不会涉及。）

---

## 12. 简答题素材（英文模板）

### 12.1 线性可分 SVM 的 primal 问题与理由（23-S2 Q2(a)，8 分）

**题目**：For a two-class problem where the samples are linearly separable, describe the primal problem of the linear SVM and explain its rationale.

$$
\min_{\mathbf w,b}\ \frac12\mathbf w^T\mathbf w\qquad\text{s.t.}\quad d(i)\big[\mathbf w^T\mathbf x(i)+b\big]\ge 1,\quad i=1,\dots,N
$$

> **Rationale.** A good classifier should classify the training samples not only correctly but also confidently, i.e. all samples should be as far as possible from the decision boundary. The distance from a sample to the hyperplane is g(**x**)/‖**w**‖. By scaling **w** and b so that the closest samples (the support vectors) satisfy |**w**ᵀ**x** + b| = 1, the margin of separation becomes ρ = 2/‖**w**‖.
>
> - **Objective function**: maximising the margin ρ = 2/‖**w**‖ is equivalent to minimising ‖**w**‖, or ½**w**ᵀ**w**, which is convex and differentiable (the ½ simplifies the derivative). A larger margin means less risk of misclassifying future test samples, i.e. better generalisation.
> - **Constraints**: d(i)[**w**ᵀ**x**(i) + b] ≥ 1 requires every training sample to be classified correctly and to lie on or outside the margin. Using labels ±1 combines the two class-specific conditions (≥ 1 for d = +1, ≤ −1 for d = −1) into one. There is one constraint per training sample.
> - The problem is a convex quadratic programme with linear constraints and is solved with Lagrange multipliers. The solution depends only on the support vectors.

### 12.2 不可分 SVM 的 primal 问题与理由（24-S2 Q2(a)，10 分）

**题目**：For a two-class classification problem where samples are non-separable, describe the primal problem of linear SVM, and explain the rationale of the objective function and the constraints.

$$
\min_{\mathbf w,b,\xi}\ \frac12\mathbf w^T\mathbf w+C\sum_{i=1}^{N}\xi(i)
\qquad\text{s.t.}\quad d(i)\big[\mathbf w^T\mathbf x(i)+b\big]\ge 1-\xi(i),\quad \xi(i)\ge 0
$$

> **Rationale of the objective function.**
>
> - ½**w**ᵀ**w**: the margin of separation is ρ = 2/‖**w**‖, so minimising ½**w**ᵀ**w** maximises the margin, keeping samples far from the decision boundary (confident classification and good generalisation).
> - C Σξ(i): penalises the total violation of the margin. Since Σξ(i) is an upper bound on the number of training errors (each misclassified sample has ξ(i) > 1), this term keeps the training error small.
> - C is a hyperparameter (set by the user or by validation) that weights the two goals: a large C penalises violations heavily (narrow margin, fewer training errors, risk of overfitting); a small C allows more violations in exchange for a wider margin (smoother boundary, risk of underfitting).
>
> **Rationale of the constraints.**
>
> - For non-separable data, the hard-margin constraint d(i)[**w**ᵀ**x**(i) + b] ≥ 1 cannot be satisfied by all samples, so a non-negative slack variable ξ(i) is introduced for each sample to relax it.
> - ξ(i) = 0: the sample satisfies the original condition (outside or on the margin). 0 < ξ(i) ≤ 1: inside the margin but on the correct side. ξ(i) > 1: on the wrong side, i.e. misclassified.
> - ξ(i) ≥ 0 ensures that the slack can only relax, not tighten, the constraint.

### 12.3 ξ(i) 和 C 的作用（25-S2 Q3(a)，7 分）

> **Role of ξ(i).** ξ(i) is a non-negative slack variable that measures how much sample i deviates from the ideal condition of pattern separability, d(i)[**w**ᵀ**x**(i) + b] ≥ 1. It allows the constraint to be violated so that the SVM can be trained on non-separable data (soft margin):
>
> - ξ(i) = 0: sample on or outside the margin, correctly classified;
> - 0 < ξ(i) ≤ 1: inside the margin, still on the correct side;
> - ξ(i) > 1: on the wrong side of the hyperplane, misclassified.
>
> **Role of C.** C is a hyperparameter that weights the slack term C Σξ(i) against the margin term ½**w**ᵀ**w**, i.e. it controls the trade-off between a large margin and few margin violations / training errors.
>
> - Large C: violations are heavily penalised, so the margin becomes narrow and the classifier tries to fit every training sample (approaches the hard margin), with a risk of overfitting.
> - Small C: more violations are tolerated, giving a wider margin and a smoother, more robust boundary, but possibly more training errors (underfitting).
> - In the dual problem, C becomes the upper bound on the Lagrange multipliers, 0 ≤ α(i) ≤ C. C is chosen by the user or by validation data.

### 12.4 Fisher LDA 与线性 SVM 的主要区别（23-S2 Q2(c)，7 分）

| | Fisher LDA | 线性 SVM |
|---|---|---|
| 什么是好分类器【课堂】 | 投影后类间分离大、类内分散小 | 间隔最大 |
| 优化问题 | 无约束，最大化比值 J(w) = wᵀS\_B w / wᵀS\_W w | 带约束，min ½wᵀw（+ CΣξ）s.t. d(i)[wᵀx(i)+b] ≥ 1（− ξ(i)） |
| 求解 | 闭式解 w = S\_W⁻¹(m1 − m2) | 二次规划（QP），常用 SMO |
| 依赖哪些样本 | **全部样本**（通过均值和散度） | **只依赖支持向量** |
| 偏置 | 两类均值中点：w0 = −wᵀ(m1+m2)/2 | 由间隔边界上的支持向量求 b，再取平均 |
| 分布假设 | 各类单峰、两类分散程度相近时最好（高斯、协方差相同时最优） | 不需要分布假设 |
| 离群点 | 均值和散度对离群点敏感 | 软间隔较鲁棒（但 C 太大时也会受影响） |
| 超参数 | 无（S\_W 奇异时有正则化系数 β） | C |
| 非线性推广 | 本课不涉及 | 核 SVM |

> 英文要点：Both are linear classifiers with g(**x**) = **w**ᵀ**x** + b, but they define a good classifier differently. LDA maximises the ratio of between-class separation to within-class scatter of the projected data and has a closed-form solution that depends on all samples through the class means and scatter matrices. SVM maximises the margin of separation subject to classification constraints; it is solved as a quadratic programme and the solution depends only on the support vectors. LDA works best for unimodal classes with similar spread, while SVM makes no distributional assumption, handles overlap via slack variables and the hyperparameter C, and extends to nonlinear problems via kernels.

---

## 13. 往年 SVM 计算题（逐题完整解答）

**解题步骤（四道题完全相同）**：

1. **检查** Σα(i)d(i) = 0（顺便发现抄错的数字）；
2. **求 w**：**w** = Σα(i)d(i)**s**(i)，先把每一项 α(i)d(i)**s**(i) 列出来，再相加；
3. **选出能求 b 的支持向量**：没给 C 的（硬间隔）全部都能用；给了 C 的，**只用 0 < α(i) < C 的**；
4. **求 b**：每个能用的支持向量算 b = d(i) − **w**ᵀ**s**(i)，再取平均；
5. **分类**：g(**x**) = **w**ᵀ**x** + b，正判为 +1，负判为 −1；
6. **置信度**：r = g(**x**)/‖**w**‖，和半间隔 1/‖**w**‖ 比较。|g(**x**)| ≥ 1 说明点在间隔以外，置信度高；|g(**x**)| < 1 说明点在间隔以内，置信度低。

### 13.1 24-S1 Q3(b)：硬间隔 SVM，求分类器并分类（13 分）

**题目**：线性 SVM 用于两类分类，得到以下支持向量和拉格朗日乘子，类别标签依次为 1, 1, −1, −1。求线性 SVM 分类器 y = **w**ᵀ**x** + w0，并分类测试样本 **x**3 = [0.225, 2.252, −2.613]ᵀ。
$$
\mathbf s_1=\begin{bmatrix}0.287\\0.0421\\0.821\end{bmatrix},\
\mathbf s_2=\begin{bmatrix}4.32\\-0.572\\3.45\end{bmatrix},\
\mathbf s_3=\begin{bmatrix}3.922\\-1.421\\-2.721\end{bmatrix},\
\mathbf s_4=\begin{bmatrix}0.324\\-2.234\\1.122\end{bmatrix};\qquad
\alpha_1=0.3784,\ \alpha_2=0.051,\ \alpha_3=0.0505,\ \alpha_4=0.3789
$$

**第 1 步：检查**

$$
\sum\alpha_i d_i=0.3784+0.051-0.0505-0.3789=0\ \checkmark
$$

**第 2 步：求 w**
$$
\begin{aligned}
\alpha_1d_1\mathbf s_1&=+0.3784\,\mathbf s_1=[0.1086,\ 0.0159,\ 0.3107]^T\\
\alpha_2d_2\mathbf s_2&=+0.051\,\mathbf s_2=[0.2203,\ -0.0292,\ 0.1760]^T\\
\alpha_3d_3\mathbf s_3&=-0.0505\,\mathbf s_3=[-0.1981,\ 0.0718,\ 0.1374]^T\\
\alpha_4d_4\mathbf s_4&=-0.3789\,\mathbf s_4=[-0.1228,\ 0.8465,\ -0.4251]^T\\[4pt]
\mathbf w&=[0.0081,\ 0.9050,\ 0.1989]^T
\end{aligned}
$$

**第 3–4 步：求 w0**。题目没给 C，是硬间隔，**4 个支持向量都能用**：

$$
\begin{aligned}
w_0^{(1)}&=1-\mathbf w^T\mathbf s_1=1-0.2037=0.7963,\qquad &w_0^{(2)}&=1-0.2035=0.7965\\
w_0^{(3)}&=-1-\mathbf w^T\mathbf s_3=-1-(-1.7954)=0.7954,\qquad &w_0^{(4)}&=-1-(-1.7959)=0.7959\\[4pt]
w_0&=\frac{0.7963+0.7965+0.7954+0.7959}{4}=0.7960
\end{aligned}
$$

$$
y=\mathbf w^T\mathbf x+w_0=0.0081x_1+0.9050x_2+0.1989x_3+0.7960
$$

**第 5 步：分类 x3**

$$
y(\mathbf x_3)=0.0081(0.225)+0.9050(2.252)+0.1989(-2.613)+0.7960=1.5201+0.7960=2.316>0\ \Rightarrow\ \text{class }+1
$$

**第 6 步：置信度**（题目没问，补充）

$$
\|\mathbf w\|=0.9266,\qquad r=\frac{2.316}{0.9266}=2.50,\qquad \text{半间隔}\ \frac{1}{\|\mathbf w\|}=1.08
$$

|y| = 2.32 > 1，点在间隔以外，离边界的距离是半间隔的两倍多，置信度高。

### 13.2 24-S2 Q2(b)：软间隔 SVM（C = 1），求分类器（15 分）

**题目**：线性 SVM 用于欺诈检测，松弛变量的权重 C = 1。得到以下 6 个支持向量和拉格朗日乘子，类别标签依次为 1, 1, −1, −1, −1, −1。求线性 SVM 分类器 g(**x**) = **w**ᵀ**x** + b。

$$
\begin{aligned}
&\mathbf s_1=[1.3244,\ 0.7174,\ 1.9122]^T,\quad \mathbf s_2=[1.9085,\ 0.5411,\ 0.4364]^T,\quad \mathbf s_3=[2.9791,\ 0.3140,\ 2.3165]^T\\
&\mathbf s_4=[2.4393,\ 1.1730,\ 0.6571]^T,\quad \mathbf s_5=[2.7117,\ 1.5130,\ -0.1935]^T,\quad \mathbf s_6=[1.3011,\ 1.7629,\ 2.1803]^T\\
&\alpha_1=1,\ \alpha_2=1,\ \alpha_3=0.297,\ \alpha_4=1,\ \alpha_5=0.0194,\ \alpha_6=0.6836
\end{aligned}
$$

**第 1 步：检查**

$$
\sum\alpha_i d_i=(1+1)-(0.297+1+0.0194+0.6836)=2-2=0\ \checkmark
$$

**第 2 步：求 w**

$$
\begin{aligned}
+1\cdot\mathbf s_1&=[1.3244,\ 0.7174,\ 1.9122]^T\\
+1\cdot\mathbf s_2&=[1.9085,\ 0.5411,\ 0.4364]^T\\
-0.297\,\mathbf s_3&=[-0.8848,\ -0.0933,\ -0.6880]^T\\
-1\cdot\mathbf s_4&=[-2.4393,\ -1.1730,\ -0.6571]^T\\
-0.0194\,\mathbf s_5&=[-0.0526,\ -0.0294,\ 0.0038]^T\\
-0.6836\,\mathbf s_6&=[-0.8894,\ -1.2051,\ -1.4905]^T\\[4pt]
\mathbf w&=[-1.0332,\ -1.2422,\ -0.4832]^T
\end{aligned}
$$

**第 3 步：选出能求 b 的支持向量** ★

- α1 = α2 = α4 = 1 = C → **不能用**（在间隔内或错误一侧）；
- α3 = 0.297、α5 = 0.0194、α6 = 0.6836 都满足 0 < α < C → **只用 s3、s5、s6**。

**第 4 步：求 b**

$$
\begin{aligned}
b^{(3)}&=-1-\mathbf w^T\mathbf s_3=-1-(-4.5875)=3.5875\\
b^{(5)}&=-1-\mathbf w^T\mathbf s_5=-1-(-4.5878)=3.5878\\
b^{(6)}&=-1-\mathbf w^T\mathbf s_6=-1-(-4.5878)=3.5878\\[4pt]
b&=\frac{3.5875+3.5878+3.5878}{3}=3.5877
\end{aligned}
$$

$$
g(\mathbf x)=-1.0332x_1-1.2422x_2-0.4832x_3+3.5877
$$

**验证（说明为什么不能用 α = C 的点）**：如果用 s1 算 b，得到 1 − **w**ᵀ**s**1 = 4.1836，和 3.5877 差很多。代入最终的 g 检查：

| 支持向量 | α | d·g(s) | ξ = 1 − d·g | 位置 |
|---|---|---|---|---|
| s1 | 1 = C | 0.404 | 0.596 | 间隔内，正确一侧 |
| s2 | 1 = C | 0.733 | 0.267 | 间隔内，正确一侧 |
| s3 | 0.297 | 1.000 | 0 | 间隔边界上 |
| s4 | 1 = C | 0.707 | 0.293 | 间隔内，正确一侧 |
| s5 | 0.0194 | 1.000 | 0 | 间隔边界上 |
| s6 | 0.6836 | 1.000 | 0 | 间隔边界上 |

和 8.6 节的表格完全吻合。







## 5. 对偶问题（第 19–22 页）

### 5.1 推导

把 L 展开：

$$
L=\frac12\mathbf w^T\mathbf w-\sum_{i=1}^{N}\alpha(i)d(i)\mathbf w^T\mathbf x(i)-b\sum_{i=1}^{N}\alpha(i)d(i)+\sum_{i=1}^{N}\alpha(i)
$$

- 第三项：由条件 2，Σα(i)d(i) = 0，所以**为 0**。
- 第二项：用条件 1 代入 **w**：

$$
\sum_{i=1}^{N}\alpha(i)d(i)\mathbf w^T\mathbf x(i)=\sum_{i=1}^{N}\alpha(i)d(i)\sum_{j=1}^{N}\alpha(j)d(j)\mathbf x^T(j)\mathbf x(i)=\sum_{i=1}^{N}\sum_{j=1}^{N}\alpha(i)d(i)\alpha(j)d(j)\mathbf x^T(j)\mathbf x(i)
$$

- 第一项：同样代入 **w**：

$$
\mathbf w^T\mathbf w=\sum_{i=1}^{N}\sum_{j=1}^{N}\alpha(i)d(i)\alpha(j)d(j)\mathbf x^T(i)\mathbf x(j)
$$

合起来，**w** 和 b 都消掉了，只剩 α：

$$
L=\sum_{i=1}^{N}\alpha(i)-\frac12\sum_{i=1}^{N}\sum_{j=1}^{N}\alpha(i)\alpha(j)d(i)d(j)\mathbf x^T(i)\mathbf x(j)
$$

### 5.2 对偶问题

$$
\max_{\alpha}\ Q(\alpha)=\sum_{i=1}^{N}\alpha(i)-\frac12\sum_{i=1}^{N}\sum_{j=1}^{N}\alpha(i)\alpha(j)d(i)d(j)\mathbf x^T(i)\mathbf x(j)
$$

$$
\text{s.t.}\quad \text{(a)}\ \sum_{i=1}^{N}\alpha(i)d(i)=0,\qquad \text{(b)}\ \alpha(i)\ge 0
$$

- primal 问题有 **w**、b、α 三类未知数，对偶问题**只有 α 一类**【课堂】；
- 对偶问题的解与 primal 问题的解相同；
- 两者都是**二次规划（QP）**问题，用 QP 求解器求出 α。

> 【课堂】QP 的约束个数等于训练样本数，样本多时（成千上万甚至上百万）很难解，所以 SVM 提出后很长时间都不流行。直到 **SMO（Sequential Minimal Optimisation）** 出现：把大 QP 拆成许多只含**两个 α** 的小 QP，每个都有解析解，非常高效。之后 SVM 才流行起来，在深度学习之前是最流行的机器学习方法。现在调用工具箱，求解器默认就是 SMO。

## 9. Matlab 例子：支持向量的三种位置

- 数据：两类各 100 个样本，有重叠，线性 SVM，**C = 1**。
- 输出：**36 个支持向量**（α > 0），偏置 **b = 3.2861**，求解器是 **SMO**。
- α 的分布（第 44 页）：36 个 α 中，大部分等于 C = 1，**只有 3 个满足 0 < α < C**，只有这 3 个能用来求 b。
- 不可分情况的支持向量包括三类样本：**在间隔边界上的、在间隔内部的、在错误一侧的**。课件第 48–49 页中，支持向量都集中在两类混在一起的区域。

---

## 10. 核 SVM（第 50–52 页）

- 数据呈同心圆分布时（内圈一类、外圈一类），任何直线都分不开，需要非线性分类器。
- 核 SVM 在许多能分开数据的曲线中，找**间隔最大**的那一条
- 很多实际问题是这种分布，例如血压：只有中间一段是正常，过高或过低都异常。
