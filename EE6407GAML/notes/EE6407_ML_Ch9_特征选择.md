# EE6407 ML 第 9 章：用于降维和分类的特征选择（Feature Selection）

> **考试情况**：往年考过 3 次，都在 Q3，**全是简答题**，分值不小。
>
> | 考卷 | 考点 | 分值 |
>|---|---|---|
> | 23-S2 Q3(b) | 什么是峰值现象？它怎样指导训练数据收集和特征选择？ | 8 分 |
> | 23-S2 Q3(c) | 列出并简述三类特征子集选择方法，讨论各自的优缺点 | 9 分 |
> | 22-S2 Q3 | 特征子集选择方法 + 步骤 | — |
> | 21-S2 Q3 | 两种特征子集选择方法 + 优缺点 | — |
> 
> 22-S2 和 21-S2 的原题我没有，只知道考点。**特征子集选择是最高频考点**（3 年都考），一定要能写出 filter/wrapper/embedded 的区别和 SFS/SBE 的步骤。

---

## 1. 为什么要做特征选择（第 1–3 页）★

### 1.1 维数灾难（Curse of dimensionality）

前面各章设计分类器时都用了全部特征，高维数据会带来问题。和高维数据有关的困难统称为维数灾难，主要有两个方面：

1. **数据稀疏（data sparsity）**：在高维特征空间中，观测到的数据不够多；
2. **距离集中（distance concentration）**：在高维空间中，所有样本两两之间的距离可能趋于同一个值。

### 1.2 减少特征数的两个理由

1. **计算复杂度**：这是最明显的理由。
2. **泛化能力**：通常，训练样本数与分类器自由参数个数之比越大，分类器泛化性能越好。特征多直接意味着参数多。训练样本数有限时，特征越少越有利于泛化。

> 【课堂】线性分类器（LDA、SVM）有 l + 1 个参数，和特征数是线性关系。更复杂的模型参数随特征数**非线性增长**：例如贝叶斯分类器的协方差矩阵约有 l²/2 个参数，分类树、神经网络更多。

### 1.3 任务定义

> **Given a number of features, how can we select the most important ones so as to reduce their number and at the same time retain as much as possible of their class discriminatory information?**

这就是**特征选择**问题。这一步非常关键：

- 选出的特征区分能力弱 → 后面设计的分类器性能差；
- 选出的特征信息丰富 → 分类器性能好。

> 【课堂】特征选择直接决定后面分类器设计的效果。特征好，简单的分类器也能分得很好；特征不好，分类器设计得再用心也没用。收集数据时往往不知道哪些特征有用，所以先尽量多收集，再从中选出重要的。

---

## 2. 特征选择与特征提取（第 4–5 页）★

| | 特征选择（Feature selection） | 特征提取（Feature extraction） |
|---|---|---|
| 做法 | 从原始特征中**选出一个子集** | 从原始特征中**提取或推导**信息，构造**新的特征子空间** |
| 结果 | 例如 {x1, …, x5} → {x1, x2, x5} | 例如 v1 = f1(x1, …, x5)，v2 = f2(x1, …, x5) |
| 目的 | — | **压缩**数据，同时保留大部分相关信息 |
| 例子 | 本章的方法 | **主成分分析（PCA）** |

> 【课堂】
>
> - 特征选择**保留特征原来的含义**；特征提取产生的新特征是原始特征的线性或非线性组合，通常**失去了物理含义**。例如“0.2 × 性别 + 0.4 × 国籍 + 0.5 × GPA”没有任何意义。
> - 从**信息压缩**的角度看，特征提取**更高效**：它把所有原始特征的大部分信息压进少数几维。特征选择没选中的特征，它的信息就丢了。
> - 要建**可解释**的模型、希望特征有物理含义时，用特征选择。

---

## 3. 峰值现象（The Peaking Phenomenon）（第 6–8 页）★★（23-S2）

### 3.1 样本数要远大于参数个数

要设计泛化性能好的分类器，训练样本数 N 必须相对于特征数 l（特征空间的维数）**足够大**。以线性分类器为例：

$$
y=\mathbf w^T\mathbf x+w_0
$$

未知参数有 l + 1 个。要估计好这些参数，样本数 N 必须大于 l + 1。**N 越大，估计越好**，因为可以滤掉噪声的影响，也能减小离群点的影响。

### 3.2 峰值现象

第 7 页的图：横轴是特征数 l，纵轴是错误概率 Pe，两条曲线分别对应训练样本数 N = N1 和 N = N2。

- 增加特征数，**一开始**性能会提高（错误率下降）；
- 超过某个**临界值**后，**继续增加特征数反而使错误率上升**。
- 这种现象叫**峰值现象（peaking phenomenon）**。

### 3.3 样本数的影响

- 当 **N2 ≫ N1** 时，N2 对应的错误率**更低**，而且峰值出现在**更大的特征数** l2 > l1 处；
- 对每个 N，错误率都是先随 l 增加而下降，到临界值后开始上升。

**实践中的结论**：

- **训练数据少时，必须用较少的特征**；
- **训练数据多时，可以用更多的特征来获得更好的性能**。

> 【课堂】
>
> - 峰值现象说明了**为什么要做特征选择**：训练样本数固定时，用的特征比需要的多，性能反而更差。
> - **对数据收集的指导**：要尽可能多地收集训练样本。收集和标注数据（有时要请医生等专家标注）很费时间和金钱，但样本越多，后面就能用越多的特征，性能也越好，这个代价是值得的。
> - **注意**：这条曲线指的是**测试（或验证）数据**上的性能。要观察到它，必须**重复实验很多次取平均**（重复留出法、重复 k 折交叉验证）。只做一次实验，结果是随机的，曲线会上下跳动，看不出这个规律。
> - **训练数据**上的错误率随特征数增加通常是**单调下降**的，这和峰值现象不同。

---

## 4. 单个特征评估（Individual Feature Evaluation）（第 9–13 页）

**思路**：特征选择的第一步，是逐个、单独地考察每个特征，测试它对当前问题的区分能力。

- 单独考察特征**不是最优的**，但它能帮我们**识别并剔除“坏”特征**，这样可以减轻后面基于集合的特征评估和选择的计算负担。

两种方法，对应对“好特征”的**两种理解**：**类别可分性**（class separability）和**相关性**（relevance）。

### 4.1 Fisher 比（Fisher's ratio）

好特征应该在不同类别中取**不同的值**。设两类样本在这个特征上的均值为 m1、m2，标准差为 σ1、σ2：

$$
R=\frac{(m_1-m_2)^2}{\sigma_1^2+\sigma_2^2}
$$

- 分子是**类间**差异（between-class difference），分母是**类内**散度（within-class scatter）；
- 好特征应该类间差异大、类内方差小；
- Fisher 比越大，特征区分能力越强；
- Fisher 比通常用于连续变量。

> 和第 4 章 Fisher LDA 是同一个思想，只是 LDA 要先投影到 **w** 上，这里直接看**单个特征轴**。均值、方差只对连续（数值）特征有意义；名义特征的取值只表示“不同”，不能求均值和标准差，所以不能用 Fisher 比。

### 4.2 互信息（Mutual information）

好特征应该包含**足够多的信息来决定类别标签**。这种特征的**相关性**可以用特征和类别标签之间的**互信息**来评估。两个变量的互信息衡量它们之间的**相互依赖程度**：观察一个变量，能获得关于另一个变量多少信息。

特征 x 和类别标签 y 之间的互信息：

$$
MI(x,y)=E(x)+E(y)-E(x,y)
$$

E(x)、E(y) 是 x 和 y 的熵，E(x, y) 是 x 和 y 的联合熵：

$$
E(x)=-\sum_{u_j\in x}p(x=u_j)\log p(x=u_j),\qquad
E(y)=-\sum_{c_i\in y}p(y=c_i)\log p(y=c_i)
$$

$$
E(x,y)=-\sum_{c_i\in y}\sum_{u_j\in x}p(x=u_j,y=c_i)\log p(x=u_j,y=c_i)
$$

- **互信息越大，特征和类别越相关**；
- **互信息通常用于离散特征**。

> - 熵的概念和第 6 章分类树里的熵不纯度是同一个。

---

## 5. 特征子集选择（Feature Subset Selection）（第 14–17 页）

### 5.1 问题定义

给定全部特征集

$$
X=\{x_1,x_2,\dots,x_n\}
$$

选出一个子集

$$
Z=\{z_1,z_2,\dots,z_m\},\qquad z_i\in X,\quad m<n
$$

使它产生**最好的分类性能**。

### 5.2 为什么不能直接选排名靠前的特征

由于峰值现象，应该只选一部分特征作为分类模型的输入。那么，能不能把单个特征评估后**排名最高的几个**直接选出来？

**答案是不能**，因为：

- 排名靠前的特征之间可能**高度相关**，这样选出的子集会有严重的**冗余**；
- 好的特征子集应该**相关性最大、冗余最小（maximum relevance and minimum redundancy）**。

### 5.3 两个组成部分

特征子集选择算法由两部分组成：

1. **搜索算法（search algorithm）**：生成**候选特征子集**；
2. **评估准则（evaluation criterion）**：评估搜索算法生成的候选子集的**好坏**。

流程（第 17 页）：全部特征集 → 搜索算法 → 候选特征子集 → 评估准则 → 选出的特征子集；评估结果反馈给搜索算法，循环进行。

注意：这里评估的是**整个子集**，不是单个特征。

---

## 6. 搜索算法（第 18–20 页）

### 6.1 穷举搜索（Exhaustive search）

穷举所有可能的子集，即生成 n 个特征的所有组合：

$$
\{x_1\},\dots,\{x_n\},\ \{x_1,x_2\},\dots,\{x_1,x_n\},\ \dots,\ \{x_1,x_2,\dots,x_n\}
$$

- 优点：一定不会漏掉最优特征子集（最优方法）；
- 缺点：n 大时计算量大到无法承受。实际中只在 n 很小时使用。

【补充】子集总数是 2ⁿ − 1。n = 10 时有 1023 个；n = 50 时约 10¹⁵ 个。

> 【课堂】用 wrapper 方式评估时，**每个候选子集都要训练一个分类器**。特征有成千上万个时，候选子集多得无法想象；深度模型训练一次就要几天，根本不可能。所以实际中常用**次优（sub-optimal）**的顺序选择方法。

**sub-optimal**

### 6.2 顺序前向选择（Sequential Forward Selection, SFS）

- 自底向上（bottom-up）的方法；
- 从空集开始，一步一步加入特征；
- 每一步按某个准则，从未选的特征中选出最好的一个加入；
- 特征子集不断增大，直到满足停止准则。

### 6.3 顺序后向剔除（Sequential Backward Elimination, SBE）

- 自顶向下（top-down）的方法；
- 从全部特征开始，每次去掉一个；
- 每次按某个准则，去掉最不重要的那个特征；
- 特征集不断缩小，直到满足停止准则。

> 【课堂】SFS 和 SBE 都是**次优**方法。也可以把两者结合：先加几个，再去掉几个，再加……；两种方法还各有一些变体，课上只讲基本原理。

---

## 7. 评估准则（第 21–25 页）

要选出好的特征子集，需要衡量一个特征子集**准确区分两类或多类的能力**。有两种方式：

### 7.1 分类器的分类性能（第 21 页）

- 在特征子集上**训练一个分类器**，用**分类性能**作为评估准则；
- 选出的特征子集**和分类器匹配**：**不同分类器可能选出不同的特征子集**。

> 【课堂】**优点**：选出的子集和这个分类器最匹配，用这个分类器时性能最好。**缺点**：每个候选子集都要训练一个分类器，**计算量很大**；分类器训练慢时就不现实。性能通常在**验证集**上评估。

### 7.2 可分性度量（Separability measures）（第 22 页）

- 估计数据所来自的各类分布之间的**重叠程度**，**重叠最小**（即**可分性最大**）的子集最好；
- 选出的特征子集**与最终使用的分类器无关**；
- **不需要训练大量分类器**，所以**计算效率更高**；
- 但估计分布重叠时所做的**假设可能和真实分布不符**。

**(i) 基于马氏距离的可分性度量**

m1、m2 是两类的均值向量，**C** 是协方差矩阵。在特征子集张成的空间里，用两个均值向量之间的**马氏距离**衡量可分性：

$$
J_{1,2}=(\mathbf m_1-\mathbf m_2)^T\mathbf C^{-1}(\mathbf m_1-\mathbf m_2)
$$

多类问题用两两可分性之和：

$$
J=\sum_i\sum_{j\neq i}J_{i,j}
$$

> 【课堂】为什么用**马氏距离**而不用欧氏距离：特征选择的目标之一是**去掉冗余（相关性）**，所以算距离时要考虑特征之间的相关。欧氏距离相当于假设 **C** = I（特征之间不相关）；马氏距离用 **C**⁻¹ 把相关性考虑进去。距离越大，两类在这个子空间里分得越开。多类时也可以再除以组合数取平均，只是一个缩放系数，不影响比较。

**(ii) 基于散度矩阵的可分性度量**

**S**\_B 和 **S**\_W 是类间和类内散度矩阵（第 4 章 LDA 里的同一组矩阵），Tr(**A**) 是矩阵 **A** 的迹（主对角线元素之和）。可分性度量为：
$$
J=\mathrm{Tr}(\mathbf S_W^{-1}\mathbf S_B)\qquad\text{或}\qquad J=\frac{\mathrm{Tr}(\mathbf S_B)}{\mathrm{Tr}(\mathbf S_W)}
$$

> 【课堂】评估准则必须是一个**标量**才能比较大小，所以要对矩阵取迹。类间散度越大越好，类内散度越小越好，所以 J 越大越好。

---

## 8. 三类特征子集选择算法：Filter、Wrapper、Embedded（第 26–28、35 页）★★★

按**评估准则**的不同，特征选择算法通常分为三类（第 26 页）：

### 8.1 过滤法（Filter method）

- **循环中不包含分类器**，用**类别可分性度量**作为特征子集的评估准则。
- 流程：全部特征 → 搜索算法 → 子集 → **可分性度量** → 停止？否则回到搜索算法。
- **停止准则**：(i) 达到要选的特征数；(ii) 可分性度量不再提高；(iii) 其他。

### 8.2 包装法（Wrapper method）

- **循环中包含分类器**，用**分类性能**（如准确率或错误率）作为特征子集的评估准则。
- 流程：全部特征 → 搜索算法 → 子集 → **模式分类器** → 停止？否则回到搜索算法。
- **停止准则**：(i) 达到要选的特征数；(ii) **（验证集上的）**分类准确率达到最优；(iii) 其他。

> 【课堂】停止准则举例：有 100 个特征，想选 50 个，一个一个加（或减）到 50 个就停；或者继续加特征时评估准则的提高已经微不足道；或者继续加特征时验证集上的性能开始下降。

### 8.3 嵌入法（Embedded method）

- 由**自带特征选择机制**的算法实现，有**内置机制惩罚模型中的特征个数**；
- **最常见的例子是 Lasso**（第 8 章）：

$$
J_{lasso}(\boldsymbol\theta)=\frac12\Big\{\sum_{i=1}^{N}(\hat y_i-y_i)^2+\lambda\sum_{j=0}^{m}|\theta_j|\Big\}
$$

- **Lasso 把最不重要的特征对应的系数压缩到 0**，相当于把这些特征从模型中去掉。

> 【课堂】Lasso 是在回归里讲的，但也能用于分类：分类可以看成目标变量是离散值的特殊回归。

### 8.4 三类方法的比较

| | Filter | Wrapper | Embedded |
|---|---|---|---|
| 评估准则 | 可分性度量（马氏距离、Tr(S\_W⁻¹S\_B) 等） | 分类器的性能（准确率、错误率） | 模型训练本身（如 Lasso 的 L1 惩罚） |
| 循环中是否有分类器 | 否 | **是** | 选择和训练在同一步完成 |
| 计算量 | **小**（不用训练分类器） | **大**（每个候选子集都要训练分类器） | 中等（只训练一次，但可能要调 λ） |
| 和分类器的关系 | **与分类器无关**，选出的子集通用 | 和所用分类器**匹配**，换分类器可能要重选 | 和该模型绑定 |
| 性能 | 不一定最适合最终的分类器 | 对所用分类器**通常最好** | 取决于模型和 λ |
| 主要缺点 | 估计分布重叠时的**假设可能和真实分布不符** | 计算量大；【补充】样本少时容易对验证集过拟合 | 只适用于有内置机制的模型；λ 的选择很关键 |

实践建议：
可以**把单个特征评估和子集选择结合起来**：先用单个特征评估（Fisher 比或互信息）剔除明显没用的特征，再在剩下的特征上做子集选择，这样能降低子集选择的计算量。

---

## 9. 顺序前向选择算法（SFS）的详细步骤（第 29–31 页）★★★

把顺序前向搜索和评估准则结合起来，得到特征选择算法。filter 和 wrapper 的**搜索过程完全相同**，只是评估准则不同。

**第 1 步**：把**每个特征**都当作候选：

$$
F^{(i)}=\{x_i\},\qquad i=1,2,\dots,n
$$

计算可分性度量（filter）：

$$
J^{F(i)}=\frac{\mathrm{Tr}\big(\mathbf S_B^{F(i)}\big)}{\mathrm{Tr}\big(\mathbf S_W^{F(i)}\big)}
$$

或者训练分类器，计算分类准确率（wrapper）：

$$
C^{F(i)}=\text{Classifier trained on }F(i),\qquad J^{F(i)}=\mathrm{Accuracy}\big(C^{F(i)}\big)
$$

**可分性最大**（filter）或**分类性能最好**（wrapper）的特征被选为第一个特征：

$$
k=\arg\max_i J^{F(i)},\qquad z_1=x_k
$$

**第 2 步**：把剩下的 n − 1 个特征分别当作第二个特征的候选：
$$
F^{(i)}=\{z_1,x_i\},\qquad i\neq k
$$

同样计算每个候选子集的 J（filter 或 wrapper），使 J 最大的那个特征被选为第二个特征。

**第 3 步**：继续这个过程，直到满足停止准则。

> 【课堂】**和单个特征评估的关键区别**：选第 2 个、第 3 个特征时，评估的是**它和已选特征组成的子集**，考虑了已经选中的特征。所以和已选特征冗余的特征不会被选上，得到的子集**冗余小、可分性大**。

【补充】计算量：第 1 步评估 n 个子集，第 2 步 n − 1 个……选 m 个特征共评估约 n + (n − 1) + ⋯ + (n − m + 1) 个子集，远少于穷举的 2ⁿ − 1。

---

## 10. 顺序后向剔除算法（SBE）的详细步骤（第 32–34 页）★★★

**第 1 步**：把每个特征都当作**要去掉的候选**：

$$
F^{(i)}=\{x_1,x_2,\dots,x_n\}-x_i,\qquad i=1,2,\dots,n
$$

计算每个 F(i) 的可分性度量（filter）或分类准确率（wrapper）。找出**去掉后对可分性或分类性能影响最小**的那个特征，作为**第一个被去掉的特征**：

$$
k=\arg\max_i J^{F(i)},\qquad z_1=x_k
$$

**第 2 步**：把剩下的 n − 1 个特征分别当作第二个要去掉的候选：
$$
F^{(i)}=\{x_1,x_2,\dots,x_n\}-z_1-x_i,\qquad i\neq k
$$

同样计算 J，对 J 影响最小的特征被选为第二个要去掉的特征。

**第 3 步**：继续剔除，直到满足停止准则。

> 【课堂】为什么是 arg **max**：去掉 x\_k 后剩下的子集 J 最大，说明 x\_k 对性能影响最小，即**最不重要**，所以去掉它。

### 10.1 SFS 与 SBE 比较

| | SFS（前向） | SBE（后向） |
|---|---|---|
| 方向 | 自底向上：空集 → 逐个加入 | 自顶向下：全集 → 逐个去掉 |
| 每步做什么 | 加入使 J 增加最多的特征 | 去掉使 J 下降最少的特征 |
| 优点 | 前几步子集小，计算快；适合最终只选少数特征 | 一开始就考虑了全部特征之间的相互作用 |
| 缺点 | 早期选入的特征不能再去掉（**嵌套效应 nesting effect**）；单独弱但组合强的特征可能选不上 | 前几步子集大，计算量大（wrapper 时尤其明显）；去掉的特征不能再加回 |
| 共同点 | 都是**次优**方法，比穷举快得多，但不保证找到最优子集 | 同左 |

---

## 11. 简答题素材（英文模板）

### 11.2 三类特征子集选择方法及优缺点（23-S2 Q3(c)，9 分）

> Feature subset selection combines a search algorithm, which generates candidate subsets, with an evaluation criterion, which measures their goodness. By the evaluation criterion, methods fall into three categories:
>
> 1. **Filter method.** No classifier is included in the loop; candidate subsets are evaluated by class separability measures such as the Mahalanobis distance between class means, J = (**m**1 − **m**2)ᵀ**C**⁻¹(**m**1 − **m**2), or scatter-based measures J = Tr(**S**\_W⁻¹**S**\_B). *Advantages*: computationally efficient since no classifiers are trained; the selected subset is independent of the classifier. *Disadvantages*: the assumptions made in estimating the class distribution overlap may not match the true distributions, so the subset may not be optimal for the final classifier.
> 2. **Wrapper method.** A classifier is included in the loop; each candidate subset is used to train a classifier and its classification performance (e.g. accuracy on validation data) is the criterion. *Advantages*: the subset is matched to the classifier and usually gives the best performance for it. *Disadvantages*: a large number of classifiers must be trained, so it is computationally expensive; different classifiers may select different subsets.
> 3. **Embedded method.** Feature selection is built into model training through a mechanism that penalises the number of features, e.g. Lasso, whose L1 penalty shrinks the coefficients of the least important features to zero. *Advantages*: selection and training are done together, with no separate search over subsets. *Disadvantages*: only applicable to models with such a mechanism; the regularisation parameter λ must be chosen carefully (too large removes important features, too small keeps irrelevant ones).
>
> Search strategies used with filter and wrapper methods include exhaustive search (optimal but prohibitive for large n), sequential forward selection and sequential backward elimination (sub-optimal but efficient).

### 11.3 SFS / SBE 的步骤（22-S2 Q3 考过“方法 + 步骤”）

> **Sequential forward selection** (bottom-up). Start with an empty set.
>
> 1. For each feature x\_i, form the candidate subset F(i) = {x\_i} and evaluate J(F(i)) — a separability measure such as Tr(**S**\_B)/Tr(**S**\_W) (filter), or the accuracy of a classifier trained on F(i) (wrapper). Select z1 = x\_k with k = argmax J(F(i)).
> 2. For each remaining feature x\_i, form F(i) = {z1, x\_i}, evaluate J, and select the feature giving the largest J as z2.
> 3. Continue adding one feature at a time, always evaluating it together with the features already selected, until the stopping criterion is met (required number of features reached, J no longer improves, or validation accuracy is optimal).
>
> **Sequential backward elimination** (top-down). Start with the full set.
>
> 1. For each feature x\_i, form F(i) = X − {x\_i}, evaluate J, and remove the feature whose removal least affects J (k = argmax J(F(i))).
> 2. Repeat on the remaining features, removing one feature at a time, until the stopping criterion is met.
>
> Both are sub-optimal: a feature added (SFS) or removed (SBE) cannot be reconsidered later (nesting effect). SFS is cheaper when few features are to be selected; SBE considers feature interactions from the start but is expensive in the early steps.

### 
