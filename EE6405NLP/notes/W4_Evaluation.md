一、评估指标 (Evaluation Metrics)

指导Objective Comparisons、Model 、Hyperparameter Tuning 
模型主要分为两大类：**预测型**（分类/回归）与**生成型**（翻译/摘要/对话）。

**1. 预测型模型评估 (Predictive Models)**

**混淆矩阵 (Confusion Matrix)**$N \times N$ 的矩阵（$N$ 为类别数）。对于二分类问题，为一个 $2 \times 2$ 矩阵：

| | 预测：Positive (1) | 预测：Negative (0) |
|---|---|---|
| **实际：Positive (1)** | TP (True Positive, 真阳性) | FN (False Negative, 伪阴性 / Type 2 Error) |
| **实际：Negative (0)** | FP (False Positive, 伪阳性 / **Type 1 Error**) | TN (True Negative, 真阴性) |

基础衍生指标

|                       |              | **Target（真实）**                            |                           |                                                     |
| --------------------- | ------------ | --------------------------------------------- | ------------------------- | --------------------------------------------------- |
|                       |              | **Positive**                                  | **Negative**              |                                                     |
| **Model（模型预测）** | **Positive** | a                                             | b                         | **Positive Predictive Value** = a/(a+b)误报成本极高 |
|                       | **Negative** | c                                             | d                         | **Negative Predictive Value** = d/(c+d)             |
|                       |              | **Sensitivity/Recall** = a/(a+c) 漏报成本极高 | **Specificity** = d/(b+d) | **Accuracy** = (a+d)/(a+b+c+d) inbalanced           |

微平均与宏平均 **(Micro vs Macro Metrics)**
Micro Metrics：将所有类别的 TP、FP 汇总累加后再计算指标。
$\text{Micro Precision} = \frac{\sum TP_i}{\sum TP_i + \sum FP_i}$，赋予**每个样本（Instance）**相同的权重。在存在类别不平衡时，能反映**整体样本**上的真实效果。

Macro Metrics ：先单独计算每个类别的指标，再直接求算术平均值。
$\text{Macro Precision} = \frac{\sum \text{Precision}_i}{N}$赋予**每个类别（Class）**相同的权重。适合评估模型所有类别的均衡性/公平性。

F1 分数(F1 Score)：Precision 和 Recall 的**调和平均数 (Harmonic Mean)**：
$$\text{F1 Score} = 2 \cdot \frac{\text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}$$
调和平均数：极大**惩罚极端偏科的指标**，要求 Precision和Recall均衡，而arithmetic mean可以掩盖短板，看似中等。

AUC-ROC 曲线
**ROC 曲线 (Receiver Operating Characteristic)**：
横轴：假阳性率 FPR $= \frac{FP}{FP + TN}$，纵轴：召回率（$\text{TPR} = \frac{TP}{TP + FN}$）
它体现了"找出正例"和"误报负例"之间的权衡：想多抓出正例（TPR 高），通常就要容忍更多误报（FPR 高）。

分类通过**决策阈值**（Decision Boundary/threshold value)）

**AUC (Area Under Curve)**：ROC 曲线下的面积（范围 0 ~ 1）
$\text{AUC} = 0.5$：等同于随机猜测（随机掷硬币）；$\text{AUC} > 0.5$：优于随机猜测；$\text{AUC} = 1.0$：完美的分类器，无任何混淆。

```python
from sklearn.metrics import accuracy_score, precision_score, recall_score, confusion_matrix
import seaborn as sns#visualisation

# confusion matrix 
def getConfMatrix(pred_data, actual):
    conf_mat = confusion_matrix(actual, pred_data, labels=[0,1])
    sns.heatmap(conf_mat, annot = True, fmt=".0f", annot_kws={"size": 18})#annot显示数值，size18
getConfMatrix(svm_pred/(lr_pred > 0.5).astype(int), test_sent)
# 其他指标
    accuracy = accuracy_score(actual, pred_data)
    precision = precision_score(actual, pred_data, average='micro')
    recall = recall_score(actual, pred_data, average='micro')

#f1_score
micro = f1_score(y_true, y_pred, average='micro') 

#AUCROC先roc得到真假阳性率，再roc_auc得到auc面积
fpr, tpr, _ = metrics.roc_curve(test_sent,lr_pred)##_ ，阈值数组（thresholds）
auc = metrics.roc_auc_score(test_sent, lr_pred)
#create ROC curve
plt.plot(fpr,tpr,label="AUC="+str(auc))
plt.ylabel('True Positive Rate')
plt.xlabel('False Positive Rate')
plt.legend(loc=4)#显示label内容，在右下角4
plt.show()

```

**2. 生成型模型评估 (Generative Models)**

生成模型无法用二分类矩阵衡量，需要对比**模型生成文本（Candidate / Prediction）与标准参考文本（Reference / Target）。**

(1) **BLEU (Bilingual Evaluation Understudy)**

常用于机器翻译评估，核心思想是计算生成文本与参考文本的 $n$-gram 精确率。
① **截断精确率 (Clipped Precision)**：防止通过repetitions刷分
限制为该单词在所有目标句子中出现的最大次数
示例：预测 `"He He He eats tasty fruit"`，参考 `"He ate an apple"`，截断后 `"He"` 仅能算 1 次匹配，截断精确率为 $\frac{1}{6}$。
②**多阶 $n$-gram 重叠**：
1-gram 评估词汇召回与精准性；n-gram 评估短语表达与流畅度。
③**简短惩罚 (Brevity Penalty, BP)**:防止模型故意生成极短的句子来获取畸高的 Precision：
$$\text{BP} = \begin{cases} 1 & \text{if } c > r \\ e^{1 - \frac{r}{c}} & \text{if } c \le r \end{cases}$$，其中 $c$ 为预测文本长度，$r$ 为参考文本长度。
$$\text{BLEU} = \text{BP} \cdot \exp \left( \sum_{n=1}^{N} w_n \log p_n \right)$$，默认权重通常为 $w_n = 0.25$（$N=4$）。

**(2) ROUGE (Recall-Oriented Understudy for Gisting摘要 Evaluation)**
常用于**文本摘要**评估，以**召回率 (Recall)** 为核心，衡量参考文本中的信息被覆盖overlap了多少。
①ROUGE-N（连续 $n$-gram 匹配）：
$$\text{Recall} = \frac{\text{生成文本与参考文本重叠的 } n\text{-gram 数量}}{\text{参考文本中的 } n\text{-gram 总数}}$$
$$\text{Precision} = \frac{\text{生成文本与参考文本重叠的 } n\text{-gram 数量}}{\text{生成文本中的 } n\text{-gram 总数}}$$
②ROUGE-L（基于**最长公共子序列 Longest Common Subsequence, LCS**）：
不要求单词严格连续，但要求保持相对顺序
$$\text{Recall} = \frac{\text{LCS 的长度}}{\text{参考文本单词总数}}, \quad \text{Precision} = \frac{\text{LCS 的长度}}{\text{生成文本单词总数}}$$
③ROUGE-S（基于**跳字二元组 Skip-bigram**）：
允许在保持顺序的前提下，元组之间插入**最多**1个其他词，用于评估**局部连贯性**
$\text{Recall} = \frac{\text{重叠数}}{\text{参考句跳字对总数}}$
$\text{Precision} = \frac{\text{重叠数}}{\text{候选句跳字对总数}}$

(3) **METEOR (Metric for Evaluation of Translation with Explicit Ordering)**
①词干匹配：synonymous，借助 **WordNet 同义词词典**
②词序 (Word Order)：**块惩罚 (Chunk Penalty, $p$)**：
将匹配到的单词序列按照顺序划分为最少数量的连续块（Chunks）。如果词序越乱，划分出来的块数 $c$ 就越多，惩罚越大：$p = 0.5 \left( \frac{c}{u_m} \right)^3$，其中 $c$ 为块的数量，$u_m$ 为匹配到的单字 (unigram) 总数。
最终得分：
$$M = F_{\text{mean}} \cdot (1 - p)$$，其中 $F_{mean} = \frac{P \times R}{\alpha \times P + (1-\alpha) \times R}$,默认 α=0.9(偏向召回率)

| **BLEU**   | 生成型 | 机器翻译 (Precision 导向) | $n$-gram 重合率 + 截断 + 简短惩罚 (BP)                       |
| ---------- | ------ | ------------------------- | ------------------------------------------------------------ |
| **ROUGE**  | 生成型 | 文本摘要 (Recall 导向)    | ROUGE-N ($n$-gram) / ROUGE-L (最长公共子序列) / ROUGE-S (Skip-bigram) |
| **METEOR** | 生成型 | 机器翻译 (**综合评估**)   | 考虑同义词/词干 + 块惩罚 (Chunk Penalty)                     |

```python
#BLEU
from nltk.translate.bleu_score import SmoothingFunction
ref = 'A fast brown dog jumps over a sleeping fox'，cand = 'A quick brown dog jumps over the fox'
smoothie = SmoothingFunction().method1
reference = word_tokenize(ref)，candidate = word_tokenize(cand)
for i in range(2, 6):#[2,6)生成的是2,3,4,5
    weights = [1/i for _ in range(i)] #生成一个长度为 i、每个元素都是 1/i 的列表
    BLEUscore = nltk.translate.bleu_score.sentence_bleu([reference], candidate, weights, smoothing_function=smoothie)
 	#标准BLEU（默认不传weights时）用的是weights=(0.25,0.25,0.25,0.25)，即1-gram到4-gram各占25%权重，即"BLEU-4"。
    #sentence_bleu的第一个参数必须是"列表的列表"，可能有多个参考答案时[ref1, ref2]
    print(f"BLEU score with {i}-grams: {BLEUscore}, input weight: {weights}")
    print(BLEUscore)
```

平滑方法:给精确率为0的 n-gram 加一个小的修正值"，避免直接归零。

| 方法      | 特点                                         |
| --------- | -------------------------------------------- |
| `method0` | 不做平滑（原始 BLEU，容易出现0分）           |
| `method1` | 给零精确率加一个小的常数值（较常用、简单）   |
| `method2` | 给所有 n-gram 计数都加 1（类似拉普拉斯平滑） |
| `method4` | 根据句子长度动态调整平滑程度（更精细）       |
| `method7` | 结合了多种平滑思路，效果较稳健               |

```python
#ROUGE
import evaluate
rouge = evaluate.load('rouge')
references = ['', ''], predictions = ['']
results = rouge.compute(predictions=predictions, references=references)#计算候选文本相对参考文本的ROUGE分数

#ROUGE-S 手工实现
from nltk import skipgrams
def rouge_s(reference, candidate):
    def skip_bigrams(sentence):
        words = sentence.split()
        return set(skipgrams(words, 2, 1))
    	#生成"跳字二元组"，2：生成二元组（bigram，每次取2个词的组合）；1：最多允许跳过1个词（跳跃距离，也叫skip distance）
    cand_bigrams = skip_bigrams(candidate)
    max_f1_score = 0
    for ref in reference:
        ref_bigrams = skip_bigrams(ref)
        common_bigrams = ref_bigrams.intersection(cand_bigrams)#intersection两边共有的跳字对
        precision = len(common_bigrams) / len(cand_bigrams) if cand_bigrams else 0
        recall = len(common_bigrams) / len(ref_bigrams) if ref_bigrams else 0  
        f1_score = (2 * precision * recall / (precision + recall)) if (precision + recall) else 0
        max_f1_score = max(max_f1_score, f1_score)
    return max_f1_score


#METEOR
from nltk.translate import meteor
score = round(meteor([word_tokenize('A fast brown dog jumps over a sleeping fox')],
                      word_tokenize('The quick brown fox jumps over the lazy dog')), 4)
#meteor:第一个参数是参考句列表[],说明支持传入多个参考句；第二个参数是候选句
#round(..., 4):结果保留 4 位小数。
```

**二、词嵌入 (Word Embeddings)**

传统文本表示方法（如 Bag of Words, TF-IDF）存在两大严重缺陷：
**无法捕捉语义**：无法体现 `"king"` 与 `"queen"` 之间的语义关联。
**维度灾难与稀疏性**：词表过大时向量维度极高且极其稀疏。

词嵌入将高维稀疏的词汇映射到低维、稠密的连续向量空间中。
**1. Word2Vec**
（1） 两种模型架构
**CBOW (Continuous Bag of Words，连续词袋模型)**：
目标：根据上下文词 (Context) 预测目标词 (Target)。
特点：训练速度快，计算效率高，适合小数据集。
**Skip-gram**：
目标：根据目标词 (Target) 预测周围的上下文词 (Context)。
特点：对稀有词（低频词）捕捉效果更好，适合大规模数据集；**滑动窗口更多。**

（2）neural network 训练过程-以skip-gram为例
在大语料上用滑动窗口，每次移动一个词，得到（目标词，上下文词）
真实上下文词为正例（target=1），随机抽的词为负例（target=0）
建立 Embedding 和 Context 两个矩阵：随机初始化

取一个正例和它对应的几个负例；
在 Embedding 矩阵里查输入词的向量，在Context矩阵里查对应输出词的向量。
用**点积**衡量输入向量与输出向量的相似度；用 sigmoid转成 0 到 1 的概率；计算误差。

误差用来调整向量：正例的两个向量被拉得更相似（点积变大），负例被推得更不相似（点积变小）。
下一次再算，结果就会更接近目标。
对语料中每一个输入词反复进行，遍历语料很多遍。
训练完成后丢弃 Context 矩阵，只保留 Embedding 矩阵作为最终词向量。

（3）数学表示
目标:最大化上下文词出现概率${\frac{1}{T} \sum_{t=1}^{T} \sum_{\substack{-c\le j\le c\\j\neq0}} \log p(w_{t+j}\mid w_t) }$
其中：$${ p(w_O|w_I) = \frac{ \exp({v'_{w_O}}^T v_{w_I}) }{ \sum_{w=1}^{W} \exp({v'_w}^T v_{w_I}) } } $$是一个softmax函数，基于假设：拥有相似上下文的词，其语义(向量表示)也相似。

**Negative Sampling**：
不再比较整个词表的所有词，改成只做 **1 个正例 + k 个负例**的二分类:
${ \log\sigma({v'_{w_O}}^T v_{w_I}) }$+${ \sum_{i=1}^{k} E_{w_i\sim P_n(w)} [ \log\sigma(-{v'_{w_i}}^Tv_{w_I}) ]} $

其中sigmoid:$\sigma(x)=\frac{1}{1+e^{-x}}$,
$w_i$ 是随机抽出来的负样本, 服从**noise distribution（噪声分布）**${ P_n(w)=\frac{U(w)^{3/4}}{Z} }$, U(w)为词频，Z是 归一化常数
k 通常取 2 到 20；**数据集小用大的 k，数据集大用小的 k**。

CBOW：
样本（多个上下文词，目标词）；
在 Embedding 矩阵里查每个上下文词的向量，**取平均或求和**的结果作为输入词

**2.GloVe**
基于**global count-based matrix factorisation**全局计数矩阵分解
(1) **共现矩阵 (Co-occurrence Matrix $X$)**
构建全局词共现矩阵 $X$，其中 $X_{ij}$ 表示词 $i$ 出现在词 $j$ 上下文中的频次
(2) 损失函数：
GloVe 拟合的目标是**词向量点积**等于共现概率的对数值：$$w_i^T \tilde{w}_j + b_i + \tilde{b}_j \approx \log(X_{ij})$$
	两个词向量的点积 $w_i^T \tilde{w}_j$ 代表它们的**语义相似度**：
	**偏置项 $b_i$ 和 $\tilde{b}_j$**吸收词本身的频率效应（常见词与谁都共现多），让向量 w 专心表达词与词之间的关系。
为了优化该目标，定义损失函数$$J = \sum_{i,j=1}^{V} f(X_{ij}) \left( w_i^T \tilde{w}_j + b_i + \tilde{b}_j - \log X_{ij} \right)^2$$
	其中，权重截断函数 $f(x)$高频词对主导，也不被低频噪声干扰。
	$$f(x) = \begin{cases} \left( \frac{x}{x_{\max}} \right)^\alpha & \text{if } x < x_{\max} \\ 1 & \text{otherwise} \end{cases}$$，典型设置：$x_{\max} = 100$, $\alpha = 0.75$。

### 3. Word2Vec vs GloVe

| 维度 | Word2Vec | GloVe |
|---|---|---|
| **核心思想** | 基于浅层神经网络预测上下文 | 基于全局词共现矩阵进行因子分解 |
| **数据利用** | 局部上下文窗口 (Local Context) | 窗口内全局共现统计信息 (Global Statistics) |
| **计算优化** | 负采样 (Negative Sampling) / 层次 Softmax | 加权函数 $f(X_{ij})$ 惩罚超高频词 |
| **典型应用场景** | 适合大规模流式文本训练 | 适合一次性构建全语料库表示 |

```python
from gensim.models import Word2Vec
model = Word2Vec(tokenized_sentences, vector_size=100, window=5, min_count=1, sg=0)
#vector_size=100:每个词向量的维度;
#window=5:上下文窗口;
#min_count=1:词频低于 1 次的词会被忽略(这里语料很小,设成 1 保留所有词);
#sg=0:选择训练算法,sg=0 是 CBOW(用上下文预测中心词),sg=1 是 Skip-gram(用中心词预测上下文)。

model.save("word2vec.model")#保存到本地文件,训练:Word2Vec.load("word2vec.model")
word = "word"
if word in model.wv:#model.wv，得到的Embedding矩阵
    embedding = model.wv[word]
    print(f"Embedding for '{word}': {embedding}")
else:
    print(f"'{word}' is not in the vocabulary.")
model.wv.similarity("word", "embedding")
#计算两个词向量的余弦相似度。这里训练语料只有3句话,数据量极小,输出的相似度-0.069基本没有参考意义。

import gensim.downloader as api
glove_model = api.load("glove-wiki-gigaword-100")
embedding = glove_model["nero"]
similar_words = glove_model.most_similar("nero")
#预训练好的GloVe词向量(在维基百科+Gigaword语料上训练,100维)
#most_similar("nero"):找出向量空间里离"nero"(尼禄,罗马皇帝)
```

