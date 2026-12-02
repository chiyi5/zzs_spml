**一、 词权重方案 (Term Weighting Schemes)**

词权重方案旨在计算并赋予文档中每个词一个数值，用以评估该词对于区分特定文档的重要程度。

**1. TF-IDF (Term Frequency-Inverse Document Frequency)**

词频 (Term Frequency, TF)
衡量一个词 $t$ 在特定文档 $d$ 中出现的频率。常见计算方式包括：

| **词频公式类型**  | **计算公式**                      | **"Apple" 出现 5 次 / 总长 100 词时的计算结果** | **适用场景**                                   |
| ----------------- | --------------------------------- | ----------------------------------------------- | ---------------------------------------------- |
| **1. 原始计数**   | $tf_{t,d}$                        | **$5$**                                         | 文本长度几乎一致的小型语料库。                 |
| **2. 长度归一化** | $\frac{tf_{t,d}}{\text{n.words}}$ | **$0.05$**                                      | 长短不一的文本（最为常用）。                   |
| **3. 对数缩放**   | $1 + \log(tf_{t,d})$              | **$\approx 1.699$**                             | 平滑抑制高频词对比重的过度控制。               |
| **4. 布尔词频**   | $1$ 或 $0$                        | **$1$**                                         | 极短文本匹配或只需要“二元特征”的机器学习模型。 |

逆文档频率 (Inverse Document Frequency, IDF)
衡量一个词在整个文档集合 $D$ 中的稀缺程度。
$$idf(t, D) = \log\left(\frac{N}{\text{count}(d \in D : t \in d)}\right)$$，$$idf(t, D) = \log\left(\frac{1 + N}{1 + \text{count}(d \in D : t \in d)}\right) + 1$$

**TF-IDF 计算**：$\text{TF-IDF}(t,d) = tf(t,d) \times idf(t,d)$。分数越高表示重要性越高；若词在所有文档中广泛出现，得分趋近于 0。
**向量化与相似度**：为每个文档构建全词表的 TF-IDF 向量，可通过**余弦相似度 (Cosine Similarity)** 计算文档间语义相关度。

优先用 TF-IDF 的场景

| 场景                   | 原因                                      |
| ---------------------- | ----------------------------------------- |
| 文本分类（线性模型）   | 逻辑回归、线性 SVM 配 TF-IDF 通常是强基线 |
| 文本聚类（K-means 等） | 向量归一化后距离更有意义                  |

优先用 BOW 的场景

| 场景                              | 原因                                                     |
| --------------------------------- | -------------------------------------------------------- |
| **朴素贝叶斯**（`MultinomialNB`） | 模型假设特征是**计数**，直接用计数最自然，效果常常更好   |
| **主题模型 LDA**                  | 模型的生成过程基于词的出现次数，需要整数计数输入         |
| **语料很小或不断更新**            | IDF 估计不稳定；BOW 不需要全局统计，新数据不影响已有特征 |

```python
# Create TF-IDF vectorizer
tfidf_vectorizer = TfidfVectorizer()#稀疏矩阵只记录非零元素：每行 (行号, 列号) 值。
tfidf_matrix = tfidf_vectorizer.fit_transform(corpus)

# Print TF-IDF weights for each word in the corpus
df = pd.DataFrame(tfidf_matrix.toarray().transpose(), columns=['First_Para', 'Second_Para', 'Third_Para'], index=tfidf_vectorizer.get_feature_names_out())
```

优点：快；语言无关 (Language **Agnostic**)；无监督（Unsupervised无需标注数据训练）。
缺点：缺乏语义理解（**Semantics**，视为独立单元）；词频偏置（Bias过度强调高频词）；词汇表膨胀

**2. BM25 (Best Match 25)**

BM25 基于概率检索框架 (**Probabilistic Retrieval**)，在 TF-IDF 的基础上引入了**词频饱和度saturation**与**文档长度归一化**。

$$\text{BM25}(D, q) = \sum_{i=1}^{n} \text{IDF}(q_i) \cdot \frac{\text{TF}(q_i, D) \cdot (k_1 + 1)}{\text{TF}(q_i, D) + k_1 \cdot \left(1 - b + b \cdot \frac{|D|}{\text{avgdl}}\right)}$$

`rank_bm25` 使用：$$\text{IDF}(q)=\ln\frac{N-n(q)+0.5}{n(q)+0.5}$$

- $|D|$：当前文档长度；$\text{avgdl}$：语料库平均文档长度；$b$：调节文档长度惩罚强度的可调参数。
- $k_1$：调节词频饱和度的可调参数（控制词频增加时权重的增长上限）。

```python
BM250kapi(tokenized_corpus).get_scores(tokenized_query)
```

优点：信息检索 (IR) ；解决词频饱和,长文档中高频词支配问题；
缺点：仍无语义理解能力；在极稀疏**sparse**文本/超短文本上效果受限。

**二、 主题建模 (Topic Modeling)**

无监督学习方法，分析词语共现模式 (Word Co-occurrence Patterns)，提取隐藏的主题结构**thematic** structures。

**1. LDA (Latent Dirichlet Allocation, 潜在狄利克雷分配)**

find the **representative words** to classify a document

基于**词袋模型 (Bag-of-Words)** 假定，
文档表示为主题的混合，主题表示为**词的概率分布**；需要predetermined $k$。

**算法更新流程**：

1. 随机将文档中的每个词分配到 $k$ 个主题之一。
2. 迭代计算两个条件概率：
   - $p(\text{topic } t \mid \text{doc } d)$：文档 $d$ 中分配给主题 $t$ 的词比例。
   - $p(\text{word } w \mid \text{topic } t)$：所有文档主题 $t$ 中词 $w$ 的分配比例。
3. 更新词 $w$ 属于主题 $t$ 的概率：
   $$p(\text{word } w \in \text{topic } t) = p(\text{topic } t \mid \text{doc } d) \times p(\text{word } w \mid \text{topic } t)$$

- **优缺点**：降维，可解释**Interpretability**；但忽略词序与语义，且对停用词过滤等预处理高度敏感。

```python
from sklearn.decomposition import LatentDirichletAllocation

lda = LatentDirichletAllocation(n_components=2, random_state=42)
lda.fit(dt_matrix)#训练得到：主题—词分布

for idx, topic in enumerate(lda.components_):#lda.components_
    print(f"Topic {idx + 1}:")
    print([vectorizer.get_feature_names_out()[i] for i in topic.argsort()[-5:]])#取最后5个  
doc_topic_distributions = lda.transform(dt_matrix)#得到文档—主题矩阵
#可视化
import matplotlib.pyplot as plt
# Plot topic distributions for each document
for i, topic_dist in enumerate(doc_topic_distributions):
    plt.subplot(1, len(doc_topic_distributions), i+1)#子图：行，列，现在所在格
    plt.bar(range(len(topic_dist)), topic_dist)#柱状图：横轴上的位置，高度
    plt.xlabel("Topic")
    plt.ylabel("Probability")
    plt.title(f"Document #{i + 1}")
    
lda_vis = pyLDAvis.lda_model.prepare(lda, dt_matrix, vectorizer)#主题—词分布，文档—词矩阵，词表
pyLDAvis.display(lda_vis)
#计算主题之间的距离（相似）；每个主题里各词的重要程度

```

**2. LSA (Latent Semantic Analysis, 潜在语义分析)**

基于线奇异值分解 (**SVD**)，可能会有**负数**
只保留$\Sigma$里**最大的 k 个奇异值**把其余的直接丢弃(截断**Truncated** )

```python
from sklearn.decomposition import TruncatedSVD
lsa = TruncatedSVD(n_components=2, random_state=42)
lsa_matrix = lsa.fit_transform(dt_matrix)
for idx, topic in enumerate(lsa.components_):
    print(f"Topic {idx + 1}:")
    print([vectorizer.get_feature_names_out()[i] for i in topic.argsort()[-5:]])
```

优缺点：降维，语义；不能解释，也对停用词过滤等预处理高度敏感。

**pLSA (Probabilistic Latent Semantic Analysis)**

$$P(w, d) = P(d) \sum_{t} P(w \mid t) P(t \mid d)$$

对比 LSA：词上的概率分布，比 LSA 更具可解释性；但计算复杂度高，可扩展性**scalable**不及基于 SVD 的 LSA。

**3. NMF (Non-negative Matrix Factorisation, 非负矩阵分解)**

文档-词矩阵**因数分解factorise** 为：词-主题矩阵 和 主题-文档矩阵。

**核心损失函数 (Cost Functions)**：
Frobenius 范数：$\|A\|_F = \sqrt{\sum_{i=1}^{m}\sum_{j=1}^{n}|a_{ij}|^2}$
广义 KL 散度 (Generalised Kullback-Leibler Divergence) $$d(x,y)=x\log\frac{x}{y}-x+y$$ 更偏向“概率/相对比例差异”

优缺点：基于部分 (**Parts-based)**的特性:由几个有意义的部分组合**+**起来，抗噪性强：保存主要结构；但非凸**Non-convex**优化（损失函数同时对 W和H优化）时易陷入局部local minima，对 *初始化* 高度敏感。

**三、 向量降维 (Vector Dimensionality Reduction)**
high-dimensional, **sparse（稀疏）** and complex

**1. PCA (Principal Component Analysis, 主成分分析)**

finds **orthogonal axes（正交轴）** in the data that capture the most **variance（方差）**=
minimize the mean **perpendicular垂直** distance from the PC line

实现步骤：

​	1.中心化数据Standardization:把每个特征减去均值,让数据以原点为中心

​	2.计算**协方差矩阵Covariance Matrix**:衡量各个特征之间怎么共同变化
$$
\text{Var}(X) = \frac{1}{n-1} \sum_{i=1}^{n} (x_i - \bar{x})^2
$$

$$
\text{Cov}(X, Y) = \frac{1}{n-1} \sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})
$$

$$
C= \begin{bmatrix} Var(X)&Cov(X,Y)\\ Cov(Y,X)&Var(Y) \end{bmatrix}
$$



​	3.对协方差矩阵做特征值分解(**Eigen**-decomposition):得到一组特征向量**Eigenvectors**(方向)和对应的特征值**Eigenvalues** (这个方向上的方差大小)

​	4.按特征值从大到小排序,选取前k个特征向量作为主成分**principal components (PCs)**

​	5.把原始数据投影到这k个主成分方向上,完成降维$$u_1^Tx_i$$

```python
PCA(n_components=2).fit_transform(tfidf_data)#没指定默认不降维
sum(pca.explained_variance_ratio_)#方差值
```

- **优缺点**：高维数据可视化；但特征为线性组合combinations，缺乏明确语义解释；无法捕捉非线性non-linear关系。

  vs **LDA（线性判别分析Linear Discriminant Analysis）**

  - 目的：**有监督**降维，找到能让**不同类别之间区分度最大**的方向
  - 做法：计算类内散度矩阵（within-class scatter）和类间散度矩阵（between-class scatter），然后对这两者的**广义特征值问题**求解，同样会用到特征向量


**2. SVD (Singular Value Decomposition, 奇异值分解)**
term-document matrix：
$U$：左奇异矩阵（词与主题的关系）
$\Sigma$：对角**Diagonal**奇异值矩阵（主题重要程度/权重）
$V^T$：右奇异矩阵（文档与主题的关系）

解特征方程 $\vert{}A^T A - \lambda I\vert{} = 0$，得到矩阵的**特征值 (Eigenvalues)**，取非零特征值的平方根，得到**奇异值 (Singular Values)；**
求 $A A^T$ 的归一化特征向量，得到 $U$ 矩阵；通过公式 $v_i = \frac{1}{\sigma_i} A^T u_i$ 计算得到 $V^T$ 矩阵；

Truncated SVD (k-SVD)：仅保留前 $k$ 个最大的奇异值来近似表示原始数据，达到降维效果。

优缺点：隐层语义结构；但对特征缩放极其敏感；且截取维度 $k$ 的选择具有主观性。

```python
from scipy.linalg import svd
from sklearn.decomposition import TruncatedSVD
svd(tfidf_matrix.toarray()),U,S,VT
```



