

**一、Text Classification**
Supervised：在给定类别集合C的前提下，建立从文档 $d$ 到类别 $c \in C$ 的预测映射。

**1. 朴素贝叶斯 (Naïve Bayes)**
基于BOW，利用**Bayes Theorem**计算给定文档 $d$ 时其属于类别 $c$ 的后验概率：$P(c|d) = \frac{P(d|c)P(c)}{P(d)}$

目标是寻找使后验概率最大化的类别：
$c^* = \arg\max_c P(c|d) = \arg\max_c \frac{P(d|c)P(c)}{P(d)} = \arg\max_c P(d|c)P(c)$
其中**$P(d)$**：文档 $d$ 的概率，对于所有类别 $c$ 都是相同的常数，因此可以省略

文档 $d$ 由多个词汇 $x_1, x_2, \dots, x_n$ 组合而成，在**朴素Naïve** Assumption条件下，各个词出现的概率相互独立：
$P(x_1, x_2, \dots, x_n \vert{} c) = \prod_{j=1}^n P(x_j \vert{} c)$， $c^* = \arg\max_c \left( P(c) \prod_{j=1}^n P(x_j|c) \right)$

maximum likelihood estimators（最大似然估计）：
Class Prior $P(c) = \frac{\text{count}(docs \text{ labelled } c)}{\text{count}(total\ docs)}$，不知道文档内容时某个类别出现的概率
词汇条件概率：$P(w_i|c) = \frac{\text{count}(w_i, c)}{\sum_{w \in V} \text{count}(w, c)}$

Zero Probability Problem 
零概率:若测试集包含在训练集类别中从未出现的词，会导致条件概率 $P(\text{"excellent"}|\text{positive}) = 0$，从而使得整个连乘积变为 0。
解决方案：**Laplace Smoothing**：$P(w_i|c) = \frac{\text{count}(w_i, c) + 1}{\sum_{w \in V} \text{count}(w, c) + |V|}$，V is the size of the vocabulary

```python
#传统机器学习算法（如 SVM、NB、ELM 等）无法直接接收非结构化的字符串文本，必须先将其转化为结构化的数值向量。
X_train, X_test, y_train, y_test = train_test_split(X, labels, test_size=0.5, stratify=labels, random_state=42)
#test_size=0.5：50% 的样本作为测试集。
#stratify=labels：分层抽样。让训练集和测试集中各类别的比例，和原始数据保持一致。

nb = MultinomialNB()
nb.fit(X_train, y_train)#训练
nb.predict(X_test)#预测结果对比y_test

```

**sklearn 中的其他朴素贝叶斯变体**

| 模型             | sklearn 类        | 适用场景                                          |
| ---------------- | ----------------- | ------------------------------------------------- |
| 高斯朴素贝叶斯   | `GaussianNB`      | 连续特征，假设每个类别下服从正态分布              |
| 多项式朴素贝叶斯 | `MultinomialNB`   | 词频、计数数据                                    |
| 伯努利朴素贝叶斯 | **`BernoulliNB`** | 二值特征（词是否出现）                            |
| 补集朴素贝叶斯   | `ComplementNB`    | 类别不平衡的文本分类，通常比 `MultinomialNB` 更稳 |
| 类别朴素贝叶斯   | `CategoricalNB`   | 离散的类别型特征                                  |

**2.支持向量机 (Support Vector Machines, SVM)**
**graphical图形** approach
**超平面hyperplanes**：最大化closest points的Margin
TF-IDF vectorisation

数学方程：$w \cdot x + b = 0$,$w$ 为超平面的法向量（方向），$b$ 为位移项（超平面与原点的距离)
距离为 $\frac{\vert{}w \cdot x + b\vert{}}{\Vert{}w\Vert{}}$，最大化这个距离，等同于求解 $\frac{1}{\Vert{}w\Vert{}}$ 的最大值

**Regularisation**（正则化):
增加一个“惩罚项”，不希望模型为了完美拟合训练数据而把参数 \(w\) 调得过于极端，从而减少过拟合overfitting：$${C∗\|w\|^2}$$
铰链损失**hinge** loss function：
$C= \begin{cases} 0, & \text{if } y \cdot f(x) \ge 1 \\ 1 - y \cdot f(x), & \text{otherwise} \end{cases}$
当样本分类正确且在 Margin 之外（$y \cdot f(x) \ge 1$）时，损失为 $0$；
当样本落在 Margin 内部或分类错误时，产生正比于距离的惩罚损失。

核技巧 (**Kernel Trick**)：
map the data into a **higher-dimensiona**l feature space to be linearly separable
**dot products** without ever computing the transformation explicitly显式计算
$K(x_1, x_2) = \phi(x_1)^T \phi(x_2)$
常见核函数对比：

| 核函数类型 | 数学表达式 $K(x_1, x_2)$ | 应用与特点 |
| :--- | :--- | :--- |
| **线性核 (Linear)** | $x_1^T x_2$ | **最适合文本分类**（高维稀疏特征下计算快且不易过拟合） |
| **径向基核 (RBF)** | $\exp\left(-\frac{\|x_1 - x_2\|^2}{2\sigma^2}\right)$ | 也常叫 **Gaussian Kernel**。衡量$$x_1 $$和$$x_2 $$有多相似，超参数 $\sigma$ 控制核宽度。适合复杂的非线性数据映射。 |
| **多项式核 (Polynomial)** | $(x_1^T x_2 + 1)^p$ | $p$ 为多项式的阶数 |
| **Sigmoid 核** | $\tanh(\beta_0 x_1^T x_2 + \beta_1)$ | **不是任意参数组合都能构成合法的 Mercer kernel**。 |

```python
from sklearn import svm
# Train SVC model
svm = svm.SVC(kernel='linear'，C=1.0)
svm.fit(X_train, y_train)

# Predict
predictions = svm.predict(X_test)
print("Predictions:", predictions)
print("Labels:", y_test)
```

**3. 极限学习机 (Extreme Learning Machines, ELM)**
摒弃传统的神经网络使用 **反向传播算法（Backpropagation, BP）**,使用 **单隐层前馈神经网络（SLFNs, shallow feedforward）**

求解机制：
**隐藏层输出矩阵 $H$**：
$$H = \begin{bmatrix} g(w_1 \cdot x_1 + b_1) & \dots & g(w_L \cdot x_1 + b_L) \\ \vdots & \ddots & \vdots \\ g(w_1 \cdot x_N + b_1) & \dots & g(w_L \cdot x_N + b_L) \end{bmatrix}_{N \times L}$$，其中权重矩阵 $W$ 和偏置 $b$ 在初始化时**随机设定，且在训练过程中固定**。

求解隐藏层到输出层的权重矩阵 $\beta$，使 $H\beta$ 和 T 的误差最小：
根据线性代数的**最小二乘法（Least Squares）**，利用 **Moore-Penrose 伪逆（Pseudoinverse，记作 $H^+=(H^T H)^{-1} H^T$）**直	接得出最小二乘解：$$\beta = H^+ T$$。
在实际工程中（如 Python 的 `skelm` 库），$H^+$ 可以通过 **奇异值分解（SVD）** 等标准数值线性代数算法在分秒之间算出来  

```python
from hpelm import ELM 

elm = ELM(X_train.shape[1], 1)#输入维度，输出维度
elm.add_neurons(10, 'sigm') #10个sigmoid隐藏神经元，激活函数g是sigmoid。此时库内部随机生成W和b。
elm.train(X_train, y_train) #训练：计算H，再用伪逆（最小二乘）求 β。没有迭代、没有反向传播。
predictions = elm.predict(X_test).round().flatten()#round()四舍五入得到类别；flatten()把(N,1)的二维数组拉成一维。
print("Predictions:", predictions)
print("Labels:", y_test)

from skelm import ELMClassifier#使用默认参数
ELMClassifier().fit(train_review_tfidf, train_sent).predict(test_review_tfidf)
```

**4. 高斯过程 (Gaussian Processes, GP)**
假设预测函数 $f(x)$ 本身就是一个随机变量，**联合服从 Gaussian distribution**。

$ \begin{bmatrix} f(x_1)\\ f(x_2)\\ f(x_3) \end{bmatrix} \sim \mathcal N \left( \begin{bmatrix} \mu(x_1)\\ \mu(x_2)\\ \mu(x_3) \end{bmatrix}, K \right) $
均值函数（Mean Function）$$E[f(x_i)]=\mu(x_i)$$
协方差函数 / 核函数（Covariance / Kernel Function）
$$\text{cov}(f(x_i), f(x_j))=k(x_i, x_j)$$：相似度。结果组成矩阵（Gram/Kernel  Matrix）$$(K_X)_{ij} = k(x_i, x_j)$$
	合法的 covariance matrix 必须是 对称 — **positive semidefinite**。
最常用的核函数是 **RBF 核**：  $$k_{\text{RBF}}(x_i, x_j) = \sigma^2 \exp\left(-\frac{\Vert{}x_i - x_j\Vert{}^2}{2l^2}\right)$$
	其中，$$\sigma^2$$控制上下波动幅度， $l^2$ 控制着函数的平滑程度，纵向变化程度  

上面只在有限个点上成立。**Kolmogorov** 扩展定理保证：只要这些有限维分布一致，就可以扩展成对整个函数的概率分布。
	
本质上就是**利用贝叶斯法则进行概率推断**的过程
1.建立先验分布（Prior）
在还没有观察到任何训练数据时，我们根据选择的核函数定义了一个先验分布。此时从高斯过程里抽样出来的函数曲线是极其随机的。
2.引入观察数据（Training Data）
3.计算后验分布（**Posterior**）
把先验中**不符合观测数据的函数排除掉**，只保留穿过（或接近）观测点的那些。结果仍是一个高斯过程。

```python
from sklearn.gaussian_process import GaussianProcessClassifier
from sklearn.gaussian_process.kernels import RBF

kernel = 1.0 * RBF(1.0) 
gpc = GaussianProcessClassifier(kernel=kernel)
#gpc = GaussianProcessClassifier(kernel=RBF((length_scale=1.0, length_scale_bounds=(1e-2, 1e2)))   
#length_scale,控制"样本相似度随距离衰减的快慢"，默认值是1.0；
#length_scale_bounds，边际似然最大化自动优化核参数，可调的范围内模型训练时会自动寻找较优值
gpc.fit(X_train, y_train)
# Predict
predictions = gpc.predict(X_test)
print("Predictions:", predictions)
print("Labels:", y_test)
```

5.线性回归与梯度下降 (Linear Regression & Gradient Descent)

线性模型：$$y = w \cdot x + b$$

损失函数：$L(y, t) = \frac{1}{2}(y - t)^2$,$\frac{1}{2}$求导方便
总代价= $$\frac{1}{2N}\sum_{i=1}^N (wx^i + b - t^i)^2$$

梯度下降算法（Gradient Descent）
**优化目标**：寻找一组最优的权重 $w$ 和偏置 $b$，使得整体代价函数 $J(w, b)$ 的数值最小，利用梯度下降沿最陡下降方向更新权重：
	$$w_j \leftarrow w_j - \alpha \frac{\partial J}{\partial w_j}$$，其中**$\alpha$（学习率 Learning Rate）**：控制每次下山迈出的**步长大小**。 

```python
from sklearn.linear_model import LinearRegression
lr = LinearRegression()
lr.fit(X_train, y_train)
predictions = lr.predict(X_test)
#如果真要拿线性回归的输出做分类判断,通常需要额外设一个阈值把连续值转成 0/1:
predicted_labels = (predictions >= 0.5).astype(int)
```

二、聚类**Clustering**
Unsupervised没有人工标注标签的情况下，仅依赖样本间的距离或相似度指标自动发现数据的隐性结构与聚合模式。

**1. K-均值聚类 (K-Means) **
算法流程：
初始化：随机选取 $k$ 个数据点作为初始质心 (Centroids)；
分配：计算到各质心的距离，将数据点划分至最近的簇。
重定质心 (Refitting)：计算每个簇内所有成员点的算术平均值，更新质心坐标。
循环收敛：直到质心坐标不再变化。

局限性：
**贪心策略（局部优化的 EM 算法）**，算法最终只能收敛到**局部最优解（Local Optima）**。

```python
#去噪并捕捉语义（LSA）
lsa = make_pipeline(TruncatedSVD(n_components=100),Normalizer(copy=False))
train_review_lsa = lsa.fit_transform(train_review_tfidf)
explained_variance =lsa[0].explained_variance_ratio_.sum()
    
kmeans = KMeans(
    n_clusters=2,#两类 
    max_iter=100,#最多迭代100次
    n_init=5,#5组不同centroid，避免local Optima
    random_state=seed
).fit(train_review_lsa)

original_space_centroids = lsa[0].inverse_transform(kmeans.cluster_centers_)
#kmeans.cluster_centers_形状 (簇数, n_components=100)，中心。
#inverse_transform映射回原始词空间，得到形状 (簇数, 词表大小) 的矩阵，每个值表示该词对这个簇中心的贡献大小。
order_centroids = original_space_centroids.argsort()[:, ::-1]#-1逆序
terms = tv.get_feature_names_out()#词表

for i in range(2):
    print(f"Cluster {i}: ", end="")
    for ind in order_centroids[i, :10]:
        print(f"{terms[ind]} ", end="")
```

2. 层次聚类 (Hierarchical Clustering)

**树状图/谱系图 Dendrogram**，无需事先设定簇的个数，可通过在指定高度**“剪枝”**获得目标级别的分类结果。
两种构建路线
**凝聚法 (Agglomerative, bottom-up)**：merge

**分裂法 (Divisive, top-down)**：split 
distance **metric（度量）** ：

| **距离度量方式**         | **物理特点**                                                 |
| ------------------------ | ------------------------------------------------------------ |
| 最小距离Min Linkage      | 容易产生“**链式效应**”，将噪声串联。                         |
| 最大距离Max Linkage      | 生成的簇较紧凑，解决链式效应，但对**离群点敏感**(一票否决)。 |
| 质心距离Centroid Linkage | 简单直观，但可能发生**倒置**现象。                           |
| 平均距离Average Linkage  | 性能均衡，对噪点较鲁棒。                                     |
| Ward's Linkage           | 评估合并两簇后带来的**簇内平方误差和 (SSE) 的增加量$$\Delta \text{SSE} = \frac{\vert{}A\vert{}\vert{}B\vert{}}{\vert{}A\vert{} + \vert{}B\vert{}} \Vert{}\mu_A - \mu_B\Vert{}^2$$**，$\mu_A$ 与 $\mu_B$：分别代表簇 A和簇B的质心。<br />**最推荐使用**，生成的簇大小均匀，抗噪能力强。 |

```python
from scipy.cluster.hierarchy import linkage, dendrogram, fcluster
import matplotlib.pyplot as plt

# 'single'、'complete'、'average'、'ward'
linkage_matrix = linkage(X, method='ward')

# 'distance'距离阈值
clusters = fcluster(linkage_matrix, t=2, criterion='maxclust')，最多t簇
print("Cluster Assignments:", clusters-1)

#truncate_mode='lastp'：按合并次数截断，保留最后 p 次合并;'level'：按树的层数截断，只显示从顶部往下 p 层
dendrogram(linkage_matrix)#横轴是样本，纵轴是合并距离。竖线越长，说明那次合并的两个簇相距越远，在那附近切一刀就是合理的簇数。
plt.show()
```

**3. 模糊聚类 (Fuzzy Clustering)**

 **软划分**（Soft Clustering）：一个数据点同时归属于多个簇。 
每个数据点 $x_i$ 对各个簇 $k$ 都拥有一个介于 0 到 1 之间的数值——**隶属度系数 (Membership Coefficient $u_{ik}$)**，且满足对所有簇的隶属度之和为 1（$\sum_{k=1}^C u_{ik} = 1$）。
质心更新方式：簇的质心不是算术平均值，而是所有样本点按照其对该簇的隶属度系数加权算出的质心。
$$v_k = \frac{\sum_{i=1}^N u_{ik}^m x_i}{\sum_{i=1}^N u_{ik}^m}$$，其中 $m > 1$ 为模糊加权指数。

```python
from fuzzycmeans import FCM 
fcm = FCM(n_clusters=2, max_iter=5)#创建模糊C均值模型,分2类,最多迭代5次。
fcm.fit(X_train, y_train)
predictions = fcm.predict(X_test)
predictions[:, 1].round()#取"属于簇1"的概率这一列,近似转换成硬聚类结果
```



| **算法名称**            | **划分方式**      | **是否需要预设簇数 k**         | **核心运作机制**                                             | **优势与适用场景**                                           | **劣势与注意事项**                                           |
| ----------------------- | ----------------- | ------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| K-均值聚类 (K-Means)    | 硬划分            | 需要预先指定 $k$               | “分配 - 重定质心”迭代收敛 (EM 思想)。                        | 计算**速度快**，适合大规模文本聚类；常结合 LSA 降维使用。    | **对初始质心极度敏感**（容易陷入局部最优）；强制死板划分。   |
| 层次聚类 (Hierarchical) | 硬划分 (树状嵌套) | **不需要**（可随时按高度剪枝） | 构建谱系图，依靠 Linkage 方法合并/分裂。                     | **可视化**直观；适合探索数据的多层级主题包含关系。           | 计算与空间复杂度高；使用 Min/Max/Centroid 易受噪音或反常颠倒影响。 |
| 模糊聚类 (Fuzzy / FCM)  | **软划分**        | 需要预先指定 $k$               | 计算数据对各簇的隶属度系数 ($u_{ik} \in [0,1]$)，进行加权质心更新。 | **非常适合边缘/交叉文本**（如一篇文章既属于科技又属于财经）。 | 计算量大于传统 K-Means；对加权指数 $m$ 的选择较为敏感。      |

