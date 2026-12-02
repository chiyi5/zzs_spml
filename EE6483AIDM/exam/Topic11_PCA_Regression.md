# EE6483 降维（PCA）与回归（Linear Regression）

> **考试定位**：这一讲在往年卷里**基本在 Q4**，主要考 **PCA 的概念 + 小计算 + 画图**，回归一般作为 PCA 的**对比对象**出现，4–8 分。
>
> | 卷子 | 考法 |
> |---|---|
> | 24-S2 | 第一主成分能不能和线性回归（最小化 MSE）学到的方向**一样**？能的话举例（Q2(a)(ii)） |
> | 24-S1 | PCA 的主要目标、怎么实现；第一主成分代表什么、和其他主成分什么关系；**PCA 和线性回归至少 2 点区别**（6 分） |
> | 23-S1 | 解释 PCA 在降维中的作用：解决什么问题、怎么在降维的同时保留最重要的信息（4 分） |
> | 22-S1 | 两组二维散点图，**画出第一、第二主成分**并说明理由（6 分） |
> | 21-S1 | 3 个点 (1,1)、(2,2)、(3,3)：求**第一主成分**和投影后的**方差**（6 分） |
> | **25-S1** | 4 个点，**手算线性回归** $y = \theta_0 + \theta_1 x$（Q4(c)，4 分，见 §18） |
>
> 25-S2 没有考这一讲。**最新的 25-S1 开始考回归的计算**，所以 §9.5 的一维最小二乘公式一定要会用。
>
> 课件里标了 **"Derivation (Optional / Not Examed)"** 的部分（PCA 的 SVD 推导、线性回归的矩阵推导）**不考推导过程**，但结论（正规方程、SVD 求主方向）知道了做小计算更方便。
>
> 课件每部分开头的 **Carry-on Questions** 最后都给了答案，很可能直接出成简答题，§5 和 §10 里原样整理了。

---

# Part A：降维与 PCA

## 1. 无监督学习的两种"概括数据"的方式

| | 聚类（Clustering） | 降维（Dimensionality Reduction） |
|---|---|---|
| 做什么 | 利用数据之间的相似结构，把很多点归成几类 | 把复杂的高维数据简化 |
| 用什么概括一个数据点 | 一个**类别变量**（属于哪个簇，用簇中心代表） | 一个**更低维的实数向量** |

两者都是**无监督**的：不需要标签 y。

## 2. 降维的目标

**Goal**：为数据 $\{\mathbf x_i\}_{i=1}^N$ 找一个**最合适的低维子空间**来表示它们：

- 原来是 d 维的点
- 变成 r 维的点（$r<d$）
- **信息损失尽量小**

直观例子（课件）：
- **2D → 1D**：用一条直线拟合二维数据。课件例子是同一个长度分别用厘米（$x_1$）和英寸（$x_2$）记录，两个特征几乎完全相关（只差一个比例），点几乎排在一条直线上。把每个点投影到这条线上，用线上的坐标 $z^{(i)}$ 代替原来的 $(x_1, x_2)$，信息几乎不丢。
- **3D → 2D**：用一个平面近似三维点云，再把点投影到平面上，得到二维坐标 $(z_1, z_2)$。

## 3. 为什么要降维

**高维有什么问题**：高维 = 特征很多
- 系统复杂、处理困难
- **算法效率低**
- 容易**过拟合**噪声或其他数据损坏

**降维的好处**（课件原话整理）：
1. **去除特征冗余和噪声**（Remove Feature Redundancy + Noise）
2. **防止过拟合**：降低模型复杂度，简化数据分布
3. **更好的可视化**（降到 2D、3D 就能画出来）

---

## 4. 主成分分析（PCA）⭐⭐

### 4.1 PCA 是什么

- **无监督**方法
- 学习一个**"最好"的低维子空间**，把数据投影上去

### 4.2 "最好"的两种解释（必背）

1. **投影数据的均方误差（MSE）最小**
2. **投影数据的方差最大**

> **PCA 同时实现了这两个目标**：两者是等价的。

### 4.3 符号与图示（课件 17–19 页）

设 $\mathbf v$ 是单位向量（$\|\mathbf v\|=1$），代表 PCA 子空间（一条过原点的直线）：

| 课件颜色 | 含义 | 表达式 |
|---|---|---|
| **黑色** | 原始数据点 | $\mathbf x_i$ |
| **红色** | PCA 子空间（方向） | $\mathbf v$ |
| **蓝色** | 投影后的数据（在直线上的部分） | $(\mathbf v^T\mathbf x_i)\,\mathbf v$ |
| **绿色** | 投影误差，即**垂直距离**（perpendicular offset） | $\mathbf x_i - (\mathbf v^T\mathbf x_i)\mathbf v$ |

- **目标 1（最小化 MSE）**：让所有点的**绿色长度的平方**平均起来最小。注意是**垂直于直线**的距离。
- **目标 2（最大化方差）**：让**蓝色长度**（投影坐标 $\mathbf v^T\mathbf x_i$）的方差最大。

### 4.4 为什么两个目标等价（勾股定理）

蓝色、绿色、黑色构成直角三角形：

$$
\underbrace{\|\mathbf x_i\|^2}_{\text{黑}^2} = \underbrace{(\mathbf v^T\mathbf x_i)^2}_{\text{蓝}^2} + \underbrace{\|\mathbf x_i - (\mathbf v^T\mathbf x_i)\mathbf v\|^2}_{\text{绿}^2}
$$

- **黑色是固定的**（数据给定，不随 $\mathbf v$ 变化）
- 所以**蓝色越大，绿色就越小**
- **最大化投影方差 ⇔ 最小化投影 MSE**

（这里假设数据已经中心化，即均值为 0。这样"蓝色的平方和"就等于投影数据的方差乘以 N。）

### 4.5 投影方差怎么算（课件 21 页）

1. 找出投影后的**均值点** $\mathbf u$
2. 算每个投影点到均值的距离 $d_i$
3. 投影方差：

$$
\text{var} = \frac1N\sum_{i=1}^N d_i^2
$$

### 4.6 课件例题：哪个 $\mathbf v$ 更好（20–24 页）

课件给了同一组点和两个候选方向：
- **左图**：$\mathbf v$ 沿着点分布最"长"的方向（从左下到右上）
- **右图**：$\mathbf v$ 和这个方向垂直（从左上到右下）

**问题 1：哪个 $\mathbf v$ 的投影方差更大？**
答：**左边**。点投影到左边的直线上后分布得很开，离均值远，$d_i$ 大；投影到右边的直线上后都挤在一起，$d_i$ 小。

**问题 2：哪个 $\mathbf v$ 的投影 MSE 更小？**
答：**也是左边**。点离左边的直线很近，垂直距离（绿色）短；离右边的直线远，垂直距离长。

> **结论**：方差最大的方向 = 垂直误差最小的方向 = 第一主成分。这正好验证了 §4.4 的等价性。

### 4.7 PCA 应用例子

**例 1：MNIST 手写数字**
- 同一个数字的写法有旋转、缩放等变化（Sample Variance）
- PCA 提供**更鲁棒、更不变的特征**
- 用前 k 个主成分重建数字 "3"：k = 2 很模糊；k = 10、50 越来越清楚；k = 200 几乎和原图一样

**例 2：图像压缩**
- 把一张 372 × 492 的图像切成 12 × 12 的小块，每块看成一个 **144 维向量**
- PCA 压缩：144D → 60D 几乎看不出差别；→ 16D 仍然清楚；→ 1D 只剩块状的明暗
- 课件还展示了 **16 个最重要的特征向量**（每个画成 12 × 12 的小图）：它们就是用来组合出每个小块的"基本图案"，排在前面的比较平滑（整体亮度、水平 / 竖直渐变），后面的越来越细碎

---

## 5. Carry-on Questions（PCA 部分，课件给的答案）

**Q：为什么需要降维？**
> To remove redundancy, prevent overfitting, remove noise, etc.

**Q：PCA 实现了哪两个目标？**
> Minimizing MSE and Maximizing Projected Variance.

---

## 6. PCA 的数学推导（课件标 Optional，不考推导过程）

### 6.1 问题形式化

主成分：$\mathbf z_i = (\mathbf v^T\mathbf x_i)\,\mathbf v$

MSE：

$$
\text{MSE} = \frac1N\sum_{i=1}^N \|\mathbf z_i - \mathbf x_i\|^2
$$

投影方差（$\bar{\mathbf z}$ 是 $\mathbf z_i$ 的均值）：

$$
\text{Var} = \frac1N\sum_{i=1}^N \|\mathbf z_i - \bar{\mathbf z}\|^2
$$

**对零均值数据**，$\bar{\mathbf z}=\mathbf 0$：

$$
\text{Var} = \frac1N\sum_{i=1}^N (\mathbf v^T\mathbf x_i)^2
$$

> ⚠️ 课件特别提醒：这里的 variance 是**数据的方差**，和过拟合分析里的 **bias / variance 不是一回事**。

### 6.2 第一主方向

把数据排成矩阵 $\mathbf X\in\mathbb R^{N\times d}$，每一**行**是一个样本 $\mathbf x_i^T$。第一主方向 $\mathbf v^*$ 满足：

$$
\max_{\|\mathbf v\|_2=1}\ \frac1N\sum_{i=1}^N(\mathbf v^T\mathbf x_i)^2 = \max_{\|\mathbf v\|_2=1}\ \frac1N\,\mathbf v^T\mathbf X^T\mathbf X\,\mathbf v
$$

- $\frac1N\mathbf v^T\mathbf X^T\mathbf X\mathbf v$ 就是投影数据的方差
- 最优的 $\mathbf v^*$ 是**第一个单位权重向量**（first unit weight vector）
- **第一主成分**：$\mathbf z_i = (\mathbf v^{*T}\mathbf x_i)\,\mathbf v^*$

**其他主成分**可以逐个求：把 $\mathbf x_i$ 换成残差 $\mathbf x_i - \mathbf z_i$，再求下一个单位权重向量和主成分。所以**后面的主方向都和前面的正交**，各自解释剩下的最大方差。

### 6.3 用 SVD 求解（课件算法）

1. 对数据矩阵做 SVD：$\mathbf X = \mathbf U\begin{bmatrix}\boldsymbol\Sigma\\ \mathbf 0\end{bmatrix}\mathbf V^T$
2. $\mathbf V = [\mathbf v_1, \mathbf v_2, \dots, \mathbf v_d]$，$\mathbf v_k$ 是第 k 个 PCA 单位权重向量
3. $\mathbf x_i$ 的第 k 个主成分：$(\mathbf v_k^T\mathbf x_i)\,\mathbf v_k$
4. 投影到 k 维子空间 $\mathbf V_k=[\mathbf v_1,\dots,\mathbf v_k]$：

$$
\mathbf V_k^T\mathbf x_i = \begin{bmatrix}\mathbf v_1^T\mathbf x_i\\ \vdots\\ \mathbf v_k^T\mathbf x_i\end{bmatrix}
$$

> **补充（课件没写，但手算 2D 题会用到）**：$\mathbf V$ 的各列也就是**协方差矩阵** $\mathbf C=\frac1N\mathbf X^T\mathbf X$（中心化后）的**特征向量**，按特征值从大到小排列。**特征值 $\lambda_k$ 就是投影到 $\mathbf v_k$ 上的方差**（和奇异值的关系：$\lambda_k=\sigma_k^2/N$）。
>
> Summary Lecture 里写的标准流程是：**先减去训练集均值 $\boldsymbol\mu$，再投影**：
> $$\mathbf z = \mathbf V_k^T(\mathbf x - \boldsymbol\mu)$$

### 6.4 课件例题 ⭐：三个三维点

**题目**：$\mathbf x_1=(4,6,10)$，$\mathbf x_2=(3,10,13)$，$\mathbf x_3=(-2,-6,-8)$。求第一个单位权重向量和第一主成分。

**① 数据矩阵**

$$
\mathbf X = \begin{bmatrix}4&6&10\\3&10&13\\-2&-6&-8\end{bmatrix}
$$

**② SVD**：$\mathbf X=\mathbf U\boldsymbol\Sigma\mathbf V^T$。奇异值约为 23.03、1.89、0。

**③ 右奇异向量**

$$
\mathbf V = \begin{bmatrix}-0.22&0.78&-0.58\\-0.57&-0.59&-0.58\\-0.79&0.20&0.58\end{bmatrix},\qquad
\mathbf v_1 = \begin{bmatrix}-0.22\\-0.57\\-0.79\end{bmatrix}
$$

**④ 第一主成分**（课件只给到 $\mathbf v_1$，下面是我补算的）：$\mathbf z_{i,1}=(\mathbf v_1^T\mathbf x_i)\,\mathbf v_1$

| 点 | 投影坐标 $\mathbf v_1^T\mathbf x_i$ | 第一主成分 $\mathbf z_{i,1}$ |
|---|---|---|
| $\mathbf x_1=(4,6,10)$ | $-0.225(4)-0.567(6)-0.792(10)=-12.23$ | $(2.75,\ 6.94,\ 9.68)$ |
| $\mathbf x_2=(3,10,13)$ | $-16.65$ | $(3.74,\ 9.45,\ 13.19)$ |
| $\mathbf x_3=(-2,-6,-8)$ | $+10.19$ | $(-2.29,\ -5.78,\ -8.07)$ |

可以看到 $\mathbf z_{i,1}$ 和原来的点很接近，一维就保留了大部分信息。

**两个观察**：
- **第三个奇异值是 0**：因为每个点都满足 $x_3=x_1+x_2$（4+6=10，3+10=13，−2−6=−8），三个点其实落在一个**二维平面**上，第三个方向上完全没有方差。第三个主方向 $\mathbf v_3\propto(-1,-1,1)$ 正好是这个平面的法向量。
- **$\mathbf v$ 的符号**：$\mathbf v_1$ 和 $-\mathbf v_1$ 代表同一条直线，主成分 $\mathbf z$ 也完全一样，所以写正号版本 $(0.22, 0.57, 0.79)$ 也对。

> 注意：课件这个例子**没有先减均值**（均值是 $(1.67, 3.33, 5)$，不是 0）。如果先中心化再做 SVD，得到 $\mathbf v_1\approx(-0.21,-0.58,-0.79)$，和上面几乎一样。考试里如果题目没要求，按课件的做法就行；自己做 2D 小题时建议**先中心化**（§7）。

---

## 7. 手算 2D PCA 的方法（往年题需要）

**步骤**：
1. **中心化**：每个点减去均值 $\boldsymbol\mu$
2. **协方差矩阵**：

$$
\mathbf C = \frac1N\sum_i(\mathbf x_i-\boldsymbol\mu)(\mathbf x_i-\boldsymbol\mu)^T = \begin{bmatrix}\text{var}(x_1)&\text{cov}(x_1,x_2)\\ \text{cov}(x_1,x_2)&\text{var}(x_2)\end{bmatrix}
$$

3. **特征值分解**：特征值最大的特征向量 = 第一主方向，其特征值 = 投影方差
4. **投影**：$z_i = \mathbf v_1^T(\mathbf x_i-\boldsymbol\mu)$

**捷径**：
- 点**完全共线** → 第一主方向就是这条线的方向，第二主方向方差为 0
- 2D 里**第二主方向一定垂直于第一主方向**
- 协方差为 0（$\text{cov}=0$）→ 主方向就是坐标轴，方差大的那个轴是第一主方向

---

# Part B：回归

## 8. 回归 vs 分类

| | 分类（Classification） | 回归（Regression） |
|---|---|---|
| 预测什么 | **离散**的类别标签 | **连续**的数值 |
| 例子 | 图里有没有猫：有 / 没有 | 图里有猫的可能性：0.9213 |
| 输出可以是 | 连续值，以类别**概率**的形式 | 离散值，以**整数**数量的形式 |
| 评价指标 | **Accuracy**：分对的比例 | **均方根误差（RMSE）** |

## 9. 线性回归 ⭐

### 9.1 模型

- 回归器：从数据点 $\mathbf x\in\mathbb R^d$（向量或标量）预测输出 $y\in\mathbb R$（标量）
- 线性回归：$y$ 由 $\mathbf w^T\mathbf x + b$ 决定
- **训练**：根据训练数据 $(\mathbf x_1,y_1),\dots,(\mathbf x_N,y_N)$ 找最好的 $\mathbf w$ 和 $b$

### 9.2 损失函数：$\ell_2$ 损失（MSE）

$$
\min_{\mathbf w,b}\ \hat L(f_{\mathbf w,b}) = \min_{\mathbf w,b}\ \frac1N\sum_{i=1}^N(\mathbf w^T\mathbf x_i + b - y_i)^2
$$

- **损失函数**：预测值 $\mathbf w^T\mathbf x_i+b$ 和真值 $y_i$ 之间的**均方误差**
- 几何意义：最小化**竖直方向的偏差**（vertical offset），即每个点到直线在 **y 方向**上的距离

### 9.3 课件例题 ⭐：一维线性回归

| x | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| y | 1.00 | 2.00 | 1.30 | 3.75 | 2.25 |

课件只画了拟合直线和竖直误差，没有给数字。下面用 §9.5 的公式补算：

**① 均值**

$$
\bar x = \frac{1+2+3+4+5}{5} = 3,\qquad \bar y = \frac{1+2+1.3+3.75+2.25}{5} = \frac{10.3}{5} = 2.06
$$

**② 斜率**

| $x_i$ | $y_i$ | $x_i-\bar x$ | $y_i-\bar y$ | $(x_i-\bar x)(y_i-\bar y)$ | $(x_i-\bar x)^2$ |
|---|---|---|---|---|---|
| 1 | 1.00 | −2 | −1.06 | 2.12 | 4 |
| 2 | 2.00 | −1 | −0.06 | 0.06 | 1 |
| 3 | 1.30 | 0 | −0.76 | 0 | 0 |
| 4 | 3.75 | 1 | 1.69 | 1.69 | 1 |
| 5 | 2.25 | 2 | 0.19 | 0.38 | 4 |
| **合计** | | | | **4.25** | **10** |

$$
w_1 = \frac{\sum(x_i-\bar x)(y_i-\bar y)}{\sum(x_i-\bar x)^2} = \frac{4.25}{10} = 0.425
$$

**③ 截距**

$$
w_2 = \bar y - w_1\bar x = 2.06 - 0.425\times3 = 0.785
$$

**④ 结果**

$$
\hat y = 0.425\,x + 0.785
$$

| x | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 预测 $\hat y$ | 1.210 | 1.635 | 2.060 | 2.485 | 2.910 |
| 残差 $y-\hat y$ | −0.210 | 0.365 | −0.760 | 1.265 | −0.660 |

$$
\text{MSE} = \frac{0.210^2+0.365^2+0.760^2+1.265^2+0.660^2}{5} \approx 0.558
$$

（残差之和为 0，这是最小二乘带截距时的性质，可以用来检查计算。）

### 9.4 推导（课件标 Not Examed）

**简化记号**：把 b 并进 $\mathbf w$，

$$
\mathbf w^T\mathbf x + b = [\mathbf w^T\,|\,b]\begin{bmatrix}\mathbf x\\1\end{bmatrix}
$$

令新的 $\mathbf x\in\mathbb R^{d+1}$（末尾补 1）、$\mathbf w\in\mathbb R^{d+1}$，则 $y$ 由 $\mathbf w^T\mathbf x$ 决定。

**矩阵形式**：把 $\mathbf x_i^T$ 排成行得到 $\mathbf X\in\mathbb R^{N\times(d+1)}$，$y_i$ 排成 $\mathbf y\in\mathbb R^N$：

$$
\hat L(f_{\mathbf w}) = \frac1N\sum_{i=1}^N(\mathbf w^T\mathbf x_i - y_i)^2 = \frac1N\|\mathbf X\mathbf w-\mathbf y\|_2^2
$$

**求梯度**：

$$
\nabla_{\mathbf w}\|\mathbf X\mathbf w-\mathbf y\|_2^2 = \nabla_{\mathbf w}\big(\mathbf w^T\mathbf X^T\mathbf X\mathbf w - 2\mathbf w^T\mathbf X^T\mathbf y\big) = 2\mathbf X^T\mathbf X\mathbf w - 2\mathbf X^T\mathbf y
$$

**令梯度为 0**（正规方程）：

$$
\mathbf X^T\mathbf X\mathbf w = \mathbf X^T\mathbf y \quad\Rightarrow\quad \boxed{\mathbf w = (\mathbf X^T\mathbf X)^{-1}\mathbf X^T\mathbf y}
$$

（假设 $(\mathbf X^T\mathbf X)^{-1}$ 存在。）因为最小化的是均方误差，这个解叫**最小二乘（Least Square, LS）估计**。

### 9.5 简单情形：d = 1

参数 $\mathbf w=[w_1, w_2]^T$，$\hat y = w_1x + w_2$。代入 LS 公式得到：

$$
w_1 = \frac{\sum(x_i-\bar x)(y_i-\bar y)}{\sum(x_i-\bar x)^2},\qquad w_2 = \bar y - w_1\bar x
$$

$\mathbf w$ 唯一确定 x–y 平面上的一条直线。

> 用 §9.3 的数据验证矩阵形式：$\mathbf X^T\mathbf X=\begin{bmatrix}55&15\\15&5\end{bmatrix}$，$\mathbf X^T\mathbf y=\begin{bmatrix}35.15\\10.3\end{bmatrix}$，解出来同样是 $w_1=0.425$，$w_2=0.785$。

### 9.6 线性不够用怎么办

- 有时候**线性拟合不够好**（数据本身是弯曲的）
- **多项式拟合？** 课件说 "No, thanks…"：高阶多项式会穿过每个点、在点之间剧烈振荡，**过拟合**
- **解决办法**：把 $\mathbf x_i$ 换成**更好的特征** $\phi(\mathbf x_i)$，即**特征学习**（Feature Learning）。比如用神经网络学出特征，再在上面做线性回归。

---

## 10. Carry-on Questions（回归部分，课件给的答案）

**Q：回归和分类有什么区别？**
> Classification is to predict **discrete class labels**. Regression is to predict **continuous quantities**.

**Q：训练线性回归器的损失函数是什么？**
> Mean squared error between $\mathbf w^T\mathbf x_i+b$ and $y_i$; it minimizes the **vertical offsets**.

---

# Part C：PCA vs 线性回归 ⭐⭐（24-S1、24-S2 考过）

## 11. 两者的区别

| | PCA | 线性回归 |
|---|---|---|
| 学习类型 | **无监督**：没有目标变量 | **有监督**：要有目标值 $y_i$ |
| 目的 | **降维 / 表示数据**：找最能代表数据的低维子空间 | **预测**：从 $\mathbf x$ 预测连续的 y |
| 优化目标 | **最大化投影方差** ⇔ 最小化**垂直（正交）**重建误差 | 最小化**竖直方向**的残差平方和（MSE） |
| 误差怎么量 | 点到直线的**垂直距离**（perpendicular offset），在 $\mathbf x$ 空间里 | 点到直线在 **y 方向**的距离（vertical offset） |
| 变量的地位 | 所有特征**对称**，没有输入输出之分 | **不对称**：x 是输入，y 是输出；交换 x 和 y 会得到不同的直线 |
| 输出 | 一组正交的主方向 + 每个点的低维坐标 | 一组权重 $\mathbf w, b$（一个预测函数） |

> Summary Lecture 的原话：**Least squares minimizes squared vertical errors in y. PCA minimizes squared orthogonal reconstruction errors in x.**

## 12. 第一主成分能不能和回归方向一样？（24-S2）

**答：能，但只在特殊情况下。**

**一般情况不一样**：回归最小化竖直误差，PCA 最小化垂直误差，两个目标不同。数据有噪声时，回归直线的斜率是 $\text{cov}(x,y)/\text{var}(x)$，通常比 PCA 的主方向**更平缓**。

**例子 1（最典型）**：所有点**正好落在一条直线上**（非竖直），比如 (1,1)、(2,2)、(3,3)。
- 线性回归：$\hat y=x$ 能让所有残差为 0，MSE = 0 是最小值，所以学到的方向是 (1,1)
- PCA：所有点都在 $y=x$ 上，沿这个方向投影没有任何垂直误差，投影方差最大，第一主方向也是 $(1,1)/\sqrt2$
- **两者重合**：因为两种误差（竖直的、垂直的）都可以同时降到 0

**例子 2（补充）**：x 和 y **不相关**（$\text{cov}(x,y)=0$）且 $\text{var}(x)>\text{var}(y)$，比如 (−2,0)、(2,0)、(0,1)、(0,−1)。
- 回归斜率 $=\text{cov}/\text{var}(x)=0$，回归直线是水平的
- 协方差矩阵是对角阵，x 方向方差更大，第一主方向也是水平的 (1,0)

> 考试写例子 1 就够了：**When all data points lie exactly on a (non-vertical) straight line, both the vertical errors (regression) and the perpendicular errors (PCA) are zero for that line, so the first principal component coincides with the regression direction.**

---

# Part D：往年题解答

## 13. 21-S1：三个点的 PCA

**题目**：对 (1,1)、(2,2)、(3,3) 做 PCA。(i) 第一主成分是什么？(ii) 投影到第一主成分上（1D），投影数据的方差是多少？

**(i)**

① 均值：$\boldsymbol\mu=(2,2)$。中心化后：$(-1,-1)$、$(0,0)$、$(1,1)$。

② 协方差矩阵（按课件用 $1/N$）：

$$
\mathbf C = \frac13\big[(-1)(-1)+0+1\cdot1\big]\begin{bmatrix}1&1\\1&1\end{bmatrix} = \begin{bmatrix}2/3&2/3\\2/3&2/3\end{bmatrix}
$$

③ 特征值：$\lambda_1=4/3$，$\lambda_2=0$。$\lambda_1$ 对应的特征向量：

$$
\mathbf v_1 = \frac{1}{\sqrt2}\begin{bmatrix}1\\1\end{bmatrix}
$$

**第一主方向是 $(1,1)/\sqrt2$**，也就是直线 $y=x$ 的方向。（三个点完全共线，一眼就能看出来。）

**(ii)** 投影坐标 $z_i=\mathbf v_1^T(\mathbf x_i-\boldsymbol\mu)$：

$$
z_1=\frac{-1-1}{\sqrt2}=-\sqrt2,\qquad z_2=0,\qquad z_3=\frac{1+1}{\sqrt2}=\sqrt2
$$

均值为 0，所以：

$$
\text{Var} = \frac13\big[(-\sqrt2)^2+0^2+(\sqrt2)^2\big] = \frac43 \approx 1.33
$$

正好等于 $\lambda_1$。第二主方向 $(1,-1)/\sqrt2$ 上的方差是 0，所以降到 1D **没有丢失任何信息**。

> 如果用样本方差（除以 $N-1$），答案是 2。课件用的是 $1/N$，答 **4/3**，可以注明用的是哪种。

## 14. 22-S1：在散点图上画主成分

**题目**：Figure 5 给了两组二维点，画出第一、第二主成分并说明理由。

**上图（X 形 / 两条交叉的"手臂"）**
- 两条手臂分别沿左下—右上和左上—右下延伸，大致对称
- 看坐标轴的**实际数值**：横轴（Dimension 1）范围只有 −0.3 到 0.35，纵轴（Dimension 2）范围是 −0.7 到 0.6。两条手臂在实际单位下都比较"竖"（斜率约 ±2），而且左右对称，倾斜的部分互相抵消（协方差 ≈ 0）
- **第一主成分：竖直方向（Dimension 2）**，因为这个方向的分布范围最大
- **第二主成分：水平方向（Dimension 1）**，和第一主成分垂直
- **要点**：PCA 只能找**正交**的方向，找不到两条手臂各自的方向（它们不正交，结构也不是单一线性的）。这说明 PCA 对这种数据效果有限

**下图（沿一条斜线分布）**
- 点从左上 (−0.07, 0.37) 延伸到右下 (0.09, −0.46)，几乎在一条直线上
- **第一主成分：沿着这条斜线**（实际单位下斜率约 −5，方向约为 $(1,-5)/\sqrt{26}$），因为这个方向方差最大、点到线的垂直距离最小
- **第二主成分：垂直于第一主成分**，即沿着点的"厚度"方向，方差很小
- 这组数据用第一主成分降到 1D 几乎不丢信息

> **画图提醒**：两张图的横纵轴**比例不一样**。题目只要求画出来，按图上看起来的方向画、标出 PC1 沿最长的分布方向、PC2 与之垂直即可；说明理由时写 "PC1 = direction of maximum variance; PC2 is orthogonal to PC1 and captures the remaining variance"。

## 15. 23-S1：解释 PCA 在降维中的作用

> **Problem**: high-dimensional data contain many redundant / correlated features and noise, which makes processing inefficient, increases the risk of overfitting, and makes the data hard to visualize.
>
> **How PCA solves it**: PCA is an unsupervised method that finds a new set of orthogonal directions (principal components) ordered by how much variance of the data they capture. The first principal component is the direction of maximum variance; each subsequent one captures the largest remaining variance while being orthogonal to the previous ones. By projecting the (centred) data onto only the first k principal components, we reduce the dimension from d to k.
>
> **Why the important information is preserved**: maximizing the projected variance is equivalent to minimizing the mean squared (perpendicular) reconstruction error, so the k-dimensional subspace keeps as much of the data's variation as possible, while the discarded directions mostly contain small variations such as noise or redundancy.

## 16. 24-S1：PCA 的目标、第一主成分、PCA vs 回归

**(i) PCA 的主要目标是什么，怎么实现？**
> To find the best low-dimensional subspace to represent the data with minimal loss of information, i.e. **maximize the variance of the projected data**, equivalently **minimize the mean squared projection (reconstruction) error**. It is achieved by centring the data and computing the eigenvectors of the covariance matrix (or the SVD of the data matrix); the data are projected onto the leading k eigenvectors (those with the largest eigenvalues).

**(ii) 第一主成分代表什么？和其他主成分什么关系？**
> The first principal component is the direction along which the projected data have the **largest variance** (the eigenvector with the largest eigenvalue). The other principal components are **orthogonal** to it (and to each other); each one captures the **greatest remaining variance** not explained by the previous components, in decreasing order.

**(iii) PCA 和线性回归至少 2 点区别**：从 §11 的表里挑 2–3 条写，推荐：
1. **Unsupervised vs supervised**：PCA has no target variable; linear regression needs labelled targets y.
2. **Different error / objective**：PCA minimizes the **perpendicular (orthogonal)** distances to the subspace (equivalently maximizes projected variance); linear regression minimizes the **vertical** squared errors in y.
3. **Different purpose**：PCA is for dimensionality reduction / representation and treats all variables symmetrically; regression is for predicting y from x, and swapping x and y gives a different line.

## 17. 24-S2：第一主成分能不能等于回归方向

见 §12：**能**。例子：所有点正好在一条直线上，比如 (1,1)、(2,2)、(3,3)。这时回归直线 $y=x$ 的竖直误差为 0，PCA 在方向 $(1,1)/\sqrt2$ 上的垂直误差也为 0、投影方差最大，所以两者方向相同。一般有噪声时，两者优化的误差不同（竖直 vs 垂直），方向就不一样。

## 18. 25-S1：手算线性回归 ⭐

**题目**：给定 4 个点，求线性回归 $y = \theta_0 + \theta_1 x$。

| x | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| y | 2 | 3 | 5 | 4 |

（OCR 出来的题目里符号丢了，参数按 $\theta_0$（截距）、$\theta_1$（斜率）写；表头应该就是 x 和 y。）

**① 均值**

$$
\bar x = \frac{1+2+3+4}{4} = 2.5,\qquad \bar y = \frac{2+3+5+4}{4} = 3.5
$$

**② 斜率**

| $x_i$ | $y_i$ | $x_i-\bar x$ | $y_i-\bar y$ | $(x_i-\bar x)(y_i-\bar y)$ | $(x_i-\bar x)^2$ |
|---|---|---|---|---|---|
| 1 | 2 | −1.5 | −1.5 | 2.25 | 2.25 |
| 2 | 3 | −0.5 | −0.5 | 0.25 | 0.25 |
| 3 | 5 | 0.5 | 1.5 | 0.75 | 0.25 |
| 4 | 4 | 1.5 | 0.5 | 0.75 | 2.25 |
| **合计** | | | | **4** | **5** |

$$
\theta_1 = \frac{4}{5} = 0.8
$$

**③ 截距**

$$
\theta_0 = \bar y - \theta_1\bar x = 3.5 - 0.8\times2.5 = 1.5
$$

**④ 结果**

$$
\boxed{\hat y = 1.5 + 0.8\,x}
$$

**用正规方程验证**：$\mathbf X=\begin{bmatrix}1&1\\1&2\\1&3\\1&4\end{bmatrix}$（第一列是 1，对应 $\theta_0$），

$$
\mathbf X^T\mathbf X=\begin{bmatrix}4&10\\10&30\end{bmatrix},\qquad \mathbf X^T\mathbf y=\begin{bmatrix}14\\39\end{bmatrix}
$$

$$
\begin{bmatrix}4&10\\10&30\end{bmatrix}\begin{bmatrix}\theta_0\\\theta_1\end{bmatrix}=\begin{bmatrix}14\\39\end{bmatrix}
\;\Rightarrow\; \theta_0 = 1.5,\ \theta_1 = 0.8
$$

（$\det = 4\times30-10\times10 = 20$；$\theta_0 = (30\times14-10\times39)/20 = 30/20 = 1.5$；$\theta_1 = (4\times39-10\times14)/20 = 16/20 = 0.8$。）

**检查**：残差 $y-\hat y$ = −0.3、−0.1、1.1、−0.7，加起来是 0 ✓。MSE = 0.45。

> 4 分的题，写出**公式 + 均值 + 表格 + 结果**就能拿满。两种方法任选一种，一维用"均值 + 求和表"最快。

---

## 19. 考前速记 & 易错点

1. **PCA 两个等价目标**：投影**方差最大** ⇔ 投影 **MSE 最小**。原因是勾股定理：黑² = 蓝² + 绿²，黑是固定的。
2. **PCA 的误差是垂直距离**（perpendicular），**回归的误差是竖直距离**（vertical）。
3. **PCA 无监督，回归有监督。**
4. **主方向是单位向量，互相正交**；按方差从大到小排列。第 k 个主方向的特征值 = 投影到该方向上的方差。
5. **先中心化再做 PCA**（Summary Lecture：$\mathbf z=\mathbf V_k^T(\mathbf x-\boldsymbol\mu)$）。
6. **$\mathbf v$ 和 $-\mathbf v$ 是同一个主方向。**
7. **点完全共线** → PC1 就是这条线，其余方向方差为 0；这时 PC1 和回归方向相同。
8. **PCA 的 "variance" ≠ 过拟合里的 bias/variance。**
9. **线性回归的 LS 解**：$\mathbf w=(\mathbf X^T\mathbf X)^{-1}\mathbf X^T\mathbf y$；一维时 $w_1=\frac{\sum(x-\bar x)(y-\bar y)}{\sum(x-\bar x)^2}$，$w_2=\bar y-w_1\bar x$。
10. **回归的评价指标是 RMSE，分类是 accuracy。**
11. **多项式回归阶数太高会过拟合**；更好的办法是换特征 $\phi(\mathbf x)$。
12. **降维的好处**：去冗余和噪声、防过拟合（降低模型复杂度）、可视化。
