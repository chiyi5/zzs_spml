**文本预处理技术 (Preprocessing Techniques)**

1.Noise Reduction (数据降噪)：去除特殊字符、标点符号及无关噪音。

**正则表达式 (RegEx - Regular Expressions)**：

用于在文本中查找、匹配、定位和替换特定模式的字符序列。

* 元字符 (Metacharacters)：
  * `[]` 字符集 | `.` 任意单字符 | `^` 匹配开头 | `$` 匹配结尾 | `|` 逻辑或
  * `*` 0或多次 | `+` 1或多次 | `?` 0或1次 | `{n}` 精确指定n次 | `()` 分组/精准匹配
* 特殊序列 (Special Sequences)：
  * `\d` 数字 (`0-9`) | `\D` 非数字
  * `\s` 空白字符 | `\S` 非空白字符
  * `\w` 单词字符 (字母、数字、下划线) | `\W` 非单词字符
  * `\b` 词边界 | `\B` 非词边界 | `\A` 字符串开头 | `\Z` 字符串结尾
* 常用 Python 函数 (`re` 库)：
  * `findall()`：返回所有匹配的列表 | `search()`：搜索匹配对象
  * `split()`：按匹配切割字符串 | `sub()`：正则替换模式串

2.Tokenization (分词)：将文本拆分为更小的基本单元（Words / **Subwords** / sentences）。

sent_tokenize, word_tokenize

3.Stop word removal(停用词过滤)：剔除无实际语义价值的高频词。包括冠词（the, a, an）、代词（he, she, it）、连词（and, or, but）、介词（in, on, at）、be / have / do

stop_words = set(stopwords.words('english'))；if word.lower() not in stop_words（停用词都是**小写的**）

4.Normalization (文本规范化)：

统一小写lower，Expanding Contractions（缩写）**fix**

stemmer = PorterStemmer() 默认把结果转成小写
去复数、-ed、-ing、y→i；把长后缀换成短后缀（ization → ize）；继续简化（-ful、-ness 去掉）；**删掉最后的后缀（-al、-ance、-ment…）**；收尾，去掉多余的 e 和双 l

running, runs, runner→ run
was → wa 
tudies → studi（结果不是真词） 
university / universe → univers（过度归并） 
data / datum → data / datum（归并不足）

lemmatizer = WordNetLemmatizer()，
lemmatizer.lemmatize(word, pos=" ")//必须告诉词性，默认把每个词当**名词**
自动获取词性：先用 `pos_tag` 标注词性，再映射成 WordNet 的格式
**先小写再还原**：WordNet 对大小写敏感

使用 BERT 等预训练模型时spaCy 在处理文本时已经完成词性标注，可以直接lemmatizer 

**Stemming vs. Lemmatization**：
暴力切除词尾字符以提取词干 (Stem)，可能不合法，快；
结合词性 (POS) 还原为字典标准原形 (Lemma)，必须合法，慢效率

Subword 分词的核心思想是：常见词整体保留，罕见词拆成更小的、常见的片段**，这样词表大小可控，也基本不会出现 OOV。不需要做词干提取。**例如 `unhappiness` 可能被拆成 `un` + `##happi` + `##ness`，即使整个词没见过，各个片段也都在词表里。

**传统方法（词袋、TF-IDF、朴素贝叶斯）把每个词当成一个孤立的符号，所以需要**



Handling OOV Words (处理未登录词)：将字典外词（Out-Of-Vocabulary）替换为未定义标记 `<UNK>` 或采用子词分词。
	WordPiece



**Bag-of-Words (BOW, 词袋模型)**

仅统计**词频 (Word Counts)**，完全丢弃语法细节（Grammar）与单词顺序（Word order）。

```python
from sklearn.feature_extraction.text import CountVectorizer

vec = CountVectorizer() #预处理：分词 、转小写、去标点punctuation 及停用词。
X = vec.fit_transform(docs)            # 建立词表；得到文档—词矩阵
print(vec.get_feature_names_out()) 
print(X.toarray())
```

向量相似度度量 (Cosine Similarity)：
衡量两段 BOW 文本向量 $A$ 与 $B$ 之间的夹角余弦值：$$\text{similarity} = \cos(\theta) = \frac{A \cdot B}{\|A\|\|B\|} = \frac{\sum_{i=1}^{n} A_i B_i}{\sqrt{\sum_{i=1}^{n} A_i^2} \sqrt{\sum_{i=1}^{n} B_i^2}}$$

**2. N-grams 概率语言模型**

* **概念**：从文本语料库**corpus**中收集的连续 $N$ 个 Token 的序列（Unigram=1, Bigram=2, Trigram=3）。
* **概率推导与联合概率**：
  用于计算一个句子或序列出现的概率 $P(W) = P(w_1, w_2, \dots, w_n)$ 或预测下一个词 $P(w_n | w_1, w_2, \dots, w_{n-1})$。基于概率链式法则（Chain Rule）：
  $$P(A, B, C, D) = P(A) P(B|A) P(C|A,B) P(D|A,B,C)$$
* **马尔可夫假设 (Markov Assumption)**：
  由于长序列概率计算极其困难，马尔可夫假设认为**下一个词出现的概率仅取决于其前面的 $k$ 个词**：
  * **Unigram**：$P(w_n | w_1 \dots w_{n-1}) \approx P(w_n)$
  * **Bigram**：$P(w_n | w_1 \dots w_{n-1}) \approx P(w_n | w_{n-1})$
  * **$k$-gram**：$P(w_n | w_1 \dots w_{n-1}) \approx P(w_n | w_{n-k} \dots w_{n-1})$
* **Bigram 条件概率计算公式**：
  $$P(w_i | w{i-1}) = \frac{c(w_{i-1}, w_i)}{c(w_{i-1})}$$
  （即连续序列 $(w_{i-1}, w_i)$ 的出现频次，除以前字 $w_{i-1}$ 的单独出现总频次）
* 代码：ngrams = zip(*[words[i:] for i in range(n)])



**Word Embeddings**