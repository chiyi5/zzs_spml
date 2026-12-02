# EE6407 ML 第 4 章：Linear Discriminant Analysis (LDA)

---

## 1. 线性判别函数与几何意义（第 1–12 页）

**目标**：设计一个线性判别函数（二维时是一条直线，高维时是超平面），把两类样本分开。
$$
g(\mathbf x)=\mathbf w^T\mathbf x+w_0
$$

其中 **w** 是权向量，w0 是偏置（threshold weight）。决策规则：

$$
\text{Decide }\omega_1\text{ if } g(\mathbf x)>0;\qquad \text{Decide }\omega_2\text{ if } g(\mathbf x)<0;\qquad \text{on the decision boundary if } g(\mathbf x)=0
$$

（1）w 是超平面的法向量：

设 **x**1、**x**2 都在决策面 H 上：

$$
\mathbf w^T\mathbf x_1+w_0=\mathbf w^T\mathbf x_2+w_0\ \Rightarrow\ \mathbf w^T(\mathbf x_1-\mathbf x_2)=0
$$

所以 **w** 与超平面上的任何向量都垂直，**w** 是 H 的法向量。

（2） 两个半空间：

超平面 H 把特征空间分成两个区域：R1 对应 ω1，R2 对应 ω2。R1 中的点满足 g(**x**) > 0，所以 **w** 指向 R1，称 R1 在 H 的**正侧**，R2 在**负侧**。

### （3）点到超平面的距离 （第 9–11 页，置信度题要用）

把 **x** （向量）分解为它在 H 上的投影 **x**p，加上沿法向的一段距离 r ：

$$
\mathbf x=\mathbf x_p+r\,\frac{\mathbf w}{\|\mathbf w\|}
$$

代入 g(**x**)，并利用 g(**x**p) = 0：

$$
\begin{aligned}
g(\mathbf x)&=\mathbf w^T\!\left(\mathbf x_p+r\frac{\mathbf w}{\|\mathbf w\|}\right)+w_0
=\mathbf w^T\mathbf x_p+w_0+r\,\frac{\mathbf w^T\mathbf w}{\|\mathbf w\|}
=g(\mathbf x_p)+r\|\mathbf w\| = r\|\mathbf w\|
\end{aligned}
$$

$$
\boxed{\,r=\frac{g(\mathbf x)}{\|\mathbf w\|}\,}
$$

r > 0 表示 **x** 在正侧（ω1），r < 0 表示在负侧（ω2）。|r| 越大，离边界越远。

**这个距离就是置信度的度量**：

- 样本离决策边界越远，分类的置信度越高；离边界很近，即使分对了，置信度也低。
- **不能只看 g(x) 的大小**：**w** 只有方向重要，缩放不重要；必须除以 ‖**w**‖，得到的才是真正的距离。
- 用 r 算出测试点到边界的距离，再和**类均值到边界的距离** r(**m**i) = g(**m**i)/‖**w**‖ 比较：

  - |r(**x**)| 接近或超过 |r(**m**i)| → 离边界远，**置信度高**；
  - |r(**x**)| 远小于 |r(**m**i)| → 贴近边界，处在两类重叠区域，**置信度低**。

（4） 原点到超平面的距离（第 12 页）
$$
r_0=\frac{g(\mathbf 0)}{\|\mathbf w\|}=\frac{w_0}{\|\mathbf w\|}
$$

- w0 > 0：原点在正侧；w0 < 0：原点在负侧；w0 = 0：超平面经过原点。
- **为什么判别函数里必须有 w0**：如果不加 w0，就等于强加了“决策边界必须经过原点”这个约束。但边界该不该过原点应该由数据决定。

---

## 2. Fisher 线性判别 （第 13–25 页）

### 2.1 思路

- wᵀ**x** 是样本 **x** 在 **w** 方向上的投影。**w** 的长度不重要，它只是把 g(**x**) 整体缩放；**w** 的**方向**才重要。
- 希望两类样本的投影**分得开**，而不是混在一起。

### 2.2 准则的推导（第 15–19 页）

各类的样本均值，以及投影后的均值：

$$
\mathbf m_i=\frac{1}{n_i}\sum_{\mathbf x\in D_i}\mathbf x,\qquad
\tilde m_i=\frac{1}{n_i}\sum_{\mathbf x\in D_i}\mathbf w^T\mathbf x=\mathbf w^T\mathbf m_i
$$

投影均值的距离 |m̃1 − m̃2| = |wᵀ(m1 − m2)|，用来衡量“分得多开”。但这个距离必须**相对于各类自身的分散程度**来看，所以定义投影后的类内散度：

$$
\tilde s_i^2=\sum_{\mathbf x\in D_i}\big[g(\mathbf x)-\tilde m_i\big]^2,\qquad \tilde s^2=\tilde s_1^2+\tilde s_2^2\ \ (\text{total within-class scatter})
$$

**Fisher 准则**：

$$
J(\mathbf w)=\frac{|\tilde m_1-\tilde m_2|^2}{\tilde s_1^2+\tilde s_2^2}
$$

为了把 J 写成 **w** 的显式函数，定义散度矩阵：

$$
\mathbf S_i=\sum_{\mathbf x\in D_i}(\mathbf x-\mathbf m_i)(\mathbf x-\mathbf m_i)^T,\qquad \mathbf S_W=\mathbf S_1+\mathbf S_2
$$

**分母**：
$$
\tilde s_i^2=\sum_{\mathbf x\in D_i}(\mathbf w^T\mathbf x-\mathbf w^T\mathbf m_i)^2=\sum_{\mathbf x\in D_i}\mathbf w^T(\mathbf x-\mathbf m_i)(\mathbf x-\mathbf m_i)^T\mathbf w=\mathbf w^T\mathbf S_i\mathbf w
\quad\Rightarrow\quad \tilde s_1^2+\tilde s_2^2=\mathbf w^T\mathbf S_W\mathbf w
$$

**分子**：

$$
(\tilde m_1-\tilde m_2)^2=(\mathbf w^T\mathbf m_1-\mathbf w^T\mathbf m_2)^2=\mathbf w^T(\mathbf m_1-\mathbf m_2)(\mathbf m_1-\mathbf m_2)^T\mathbf w=\mathbf w^T\mathbf S_B\mathbf w
$$

其中 **S**B = (m1 − m2)(m1 − m2)ᵀ 是**类间散度矩阵**。于是：

$$
\boxed{\,J(\mathbf w)=\frac{\mathbf w^T\mathbf S_B\mathbf w}{\mathbf w^T\mathbf S_W\mathbf w}\,}
$$

### 2.3 求解（第 20–23 页）

J(**w**) 称为**广义瑞利商**（generalized Rayleigh quotient）。使它最大的 **w** 满足**广义特征值问题**：

$$
\mathbf S_B\mathbf w=\lambda\,\mathbf S_W\mathbf w
$$

若 **S**W 非奇异，可化为普通特征值问题：

$$
\mathbf S_W^{-1}\mathbf S_B\mathbf w=\lambda\,\mathbf w
$$

两者的区别（第 21 页）：普通特征值问题是 **Ax** = λ**x**；广义特征值问题是 **Ax** = λ**Bx**。

**其实不必解特征值问题**（第 22–23 页）：

$$
\mathbf S_B\mathbf w=(\mathbf m_1-\mathbf m_2)\underbrace{(\mathbf m_1-\mathbf m_2)^T\mathbf w}_{\rho\ (\text{一个标量})}=(\mathbf m_1-\mathbf m_2)\,\rho
$$

代入 **S**B**w** = λ**S**W**w** 得 (m1 − m2)ρ = λ**S**W**w**。ρ 和 λ 都只是缩放因子，而我们只关心 **w** 的方向，所以：

$$
\boxed{\,\mathbf w=\mathbf S_W^{-1}(\mathbf m_1-\mathbf m_2)\,}
$$

记忆：

- (m1 − m2) 代表类间分离，希望它大；
- SW 代表类内分散，希望它小，本应放在分母上。但矩阵不能做除数，所以用它的逆；
- 注意是 SW 的逆，不是 SB 的逆。SB 和 (m1 − m2) 都是类间的量，用 SB 的逆就没考虑类内了。

★**S**W 奇异（|**S**W| ≈ 0）时，用**正则化**（regularization technique）**25-S2 Q2(c)**：
$$
\mathbf w=(\mathbf S_W+\beta\mathbf I)^{-1}(\mathbf m_1-\mathbf m_2)
$$

β 是一个小的正数（例如 0.001），**I** 是单位矩阵。

- **为什么会奇异**：特征维数很高而样本数有限时，**S**W 很可能奇异或接近奇异。
- **β 的作用**：相当于给 **S**W 所有对角元素都加上一个小正数，避免奇异。这是机器学习里的**正则化**，作用是减轻**过拟合**。
  **即使 S**W **不奇异，也可以加 β**：正则化能减轻过拟合，从而在测试数据上表现更好。

### 2.4 偏置 w0（第 24–25 页）

让两类均值的**中点**落在决策面上：

$$
\mathbf w^T\frac{\mathbf m_1+\mathbf m_2}{2}+w_0=0\quad\Rightarrow\quad \boxed{\,w_0=-\frac{\mathbf w^T(\mathbf m_1+\mathbf m_2)}{2}\,}
$$

**注意（第 25 页）**：这种取法假设两类投影的**分散程度相同**。如果不满足，可以调整 w0 来获得更好的性能。
**实际中怎么调整 w0**：
	先用公式算出 w0 作为基准（例如 1.2），再在附近试几个值（如 1.0、1.1、1.15、1.25、1.3、1.4），看哪个在训练集或验证集上效果最好，就用哪个。

### 2.5 Fisher LDA 计算步骤总结（第 26–27 页）

1. 计算两类的均值向量 **m**1、**m**2；
2. 计算类内散度矩阵 **S**i，以及 **S**W = **S**1 + **S**2；
3. 计算 **w** = **S**W⁻¹(**m**1 − **m**2) 和 w0 = −wᵀ(**m**1 + **m**2)/2；
4. 构造 g(**x**) = **w**ᵀ**x** + w0，g > 0 判为 ω1，g < 0 判为 ω2，g = 0 在决策面上；
5. 如果要分析置信度，算 r = g(**x**)/‖**w**‖：值大说明离边界远、置信度高；值小说明离边界近、置信度低【课件 p.27 + 课堂】。

---

## 3. 【例题 1】两类 Fisher LDA（第 28–37 页）

**题目**：两类各 100 个二维样本（class 1 与 class −1），已求得：

$$
\mathbf m_1=\begin{bmatrix}0.1083\\-0.0653\end{bmatrix},\quad
\mathbf m_2=\begin{bmatrix}1.8945\\2.9026\end{bmatrix},\quad
\mathbf S_W=\begin{bmatrix}228.9365&10.9883\\10.9883&189.216\end{bmatrix}
$$

### 方法一：直接计算（考试用这个）

**第 1 步：求 S\_W 的逆**

$$
\begin{aligned}
|\mathbf S_W|&=228.9365\times189.216-10.9883^2=43197.71\\[4pt]
\mathbf S_W^{-1}&=\frac{1}{43197.71}\begin{bmatrix}189.216&-10.9883\\-10.9883&228.9365\end{bmatrix}=\begin{bmatrix}0.004380&-0.000254\\-0.000254&0.005300\end{bmatrix}
\end{aligned}
$$

**第 2 步：求 w**

$$
\mathbf m_1-\mathbf m_2=\begin{bmatrix}0.1083-1.8945\\-0.0653-2.9026\end{bmatrix}=\begin{bmatrix}-1.7862\\-2.9679\end{bmatrix}
$$

$$
\mathbf w=\mathbf S_W^{-1}(\mathbf m_1-\mathbf m_2)=\begin{bmatrix}0.004380(-1.7862)+(-0.000254)(-2.9679)\\(-0.000254)(-1.7862)+0.005300(-2.9679)\end{bmatrix}=\begin{bmatrix}-0.0071\\-0.0153\end{bmatrix}
$$

**第 3 步：求 w0**

$$
\mathbf m_1+\mathbf m_2=\begin{bmatrix}2.0028\\2.8373\end{bmatrix},\qquad
w_0=-\frac{(-0.0071)(2.0028)+(-0.0153)(2.8373)}{2}=-\frac{-0.0142-0.0434}{2}=0.0288
$$

**第 4 步：判别函数**

$$
g(\mathbf x)=[-0.0071\ \ -0.0153]\,\mathbf x+0.0288=-0.0071x_1-0.0153x_2+0.0288
$$

**第五步：分类 x = [1, 1]ᵀ，并判断置信度**。

$$g=-0.0071-0.0153+0.0288=0.0064>0\ \Rightarrow\ \omega_1;\qquad r=\frac{0.0064}{0.01683}=0.38$$

均值到边界的距离是 1.72，0.38 远小于它，所以置信度低。

---

## 5 LDA 在什么条件下效果最好（25-S2 Q2(a)(ii)）

- A linear decision boundary → the classes should be (nearly) linearly separable，线性可分
- The threshold is placed at the midpoint of the projected means → the two classes should have similar **spread** after projection，otherwise，adjust w0
- The solution requires S_W⁻¹, estimated from training data → there should be sufficient training samples **relative to the dimension**
- The means and scatter matrices are sensitive to outliers, which can distort both **w** and w0 →  no severe **outliers**，
