1.信息抽取IE
从非结构化或半结构化自然语言文本中，定位、理解并提取出特定的**pertinent**关键片段（实体、属性、关系），并将其转化为结构化的表征形式。**semantically** precise form语义精确的形式

2.命名实体识别 (Named Entity Recognition, NER)
标准类型：`PERSON`（人名）、`ORG`（组织机构）、`LOC`/`GPE`（地理政治位置）、`DATE`（日期）、`EVENT`（事件）
应用：**情感分析**

.ents.text();ents.label_()   **spaCy 的命名约定：带下划线的属性返回字符串，不带下划线的返回整数 ID。**

spacy.explain(' ');
displacy.render(doc, style='ent', jupyter=True)style 的三种取值

| style    | 显示内容                                     | 用到的信息                 |
| -------- | -------------------------------------------- | -------------------------- |
| `"ent"`  | 命名实体高亮                                 | `doc.ents`                 |
| `"dep"`  | 依存句法图：词下方显示词性，词之间用弧线连接 | `token.pos_`、`token.dep_` |
| `"span"` | 自定义的 span 标注（如 `doc.spans`）         | `doc.spans`                |

3.词性标注 (Part-Of-Speech Tagging, POS Tagging)
应用：**文本分类（结合情感分析）**

**隐马尔可夫模型 (Hidden Markov Model) **
HMM 是一种概率**stochastic**统计模型，用于预测已知观察序列（Observations）下的隐藏状态（States POS 标签）  。
发射概率 (Emission Probability)：某个 POS 标签生成特定单词的概率
转移概率 (Transition Probability)：从一个 POS 标签转移到另一个 POS 标签的概率
start and end tags as <s> and <e>
$$\begin{aligned}    P(\text{Sequence}) = & P(t_1 \mid \text{<s>}) \times P(w_1 \mid t_1)\times P(t_2 \mid t_1) \times P(w_2 \mid t_2) \dots \times P(\text{<e>} \mid t_n)   \end{aligned}$$

**维特比算法优化 (Viterbi Algorithm)**：
保存每个状态转移的 *中间最大概率*。
在到达句尾 `<e>` 节点后，反向回溯（Backtrace）出全局最高概率的路径  。

spacy.load("en_core_web_sm")，加载小型英文模型，里面包含分词器、词性标注器、依存分析器、命名实体识别器等组件。
pipe批量处理，.**has_annotation('DEP')**:有**依存分析**的标注才继续往下取结果。

| 粗粒度            | 细粒度(Penn Treebank)                                        |
| ----------------- | ------------------------------------------------------------ |
| NOUN              | NN(单数名词)、NNS(复数名词)、NNP(单数专有名词)、NNPS(复数专有名词) |
| VERB              | VB(原形)、VBD(过去式)、VBG(现在分词/动名词)、VBN(过去分词)、VBP(非第三人称单数现在时)、VBZ(第三人称单数现在时) |
| ADJ               | JJ(形容词)、JJR(比较级)、JJS(最高级)                         |
| ADV               | RB(副词)、RBR(比较级)、RBS(最高级)                           |
| PRT               | RP小品词：up，to                                             |
| CONJ              | CC(并列连词)                                                 |
| PRON              | PRP人称代词，PRP$所有格代词，WPwh- 代词                      |
| **DET**           | DT限定词，PDT前位限定词                                      |
| **ADP**           | IN 介词或从属连词                                            |
| **.**/punctuation | **标点符号**, . ; :                                          |



```python
from nltk import Tree

def tok_format(tok, coarse=False):
    if coarse:
        return "[".join([tok.orth_, tok.pos_]) + "]"
    return "[".join([tok.orth_, tok.tag_]) + "]"

def to_nltk_tree(node, coarse=False):
    if node.n_lefts + node.n_rights > 0:
        return Tree(tok_format(node), [to_nltk_tree(child, coarse=coarse) for child in node.children])
    else:
        return tok_format(node, coarse=coarse)

[to_nltk_tree(sent.root, coarse=True).pretty_print() for sent in doc.sents];
[to_nltk_tree(sent.root).pretty_print() for sent in doc.sents];
```

4. 句法依存分析 (Dependency Parsing)
   指出哪个词是核心主导词（Head），哪个词是依附修饰词（Dependent/**Modifier**）  。

| 标签       | 含义           | 例子(中心词 → 依存词) |
| ---------- | -------------- | --------------------- |
| nsubj      | 名词性主语     | jumped → fox          |
| obj        | 宾语           | gave → book           |
| det        | 限定词         | fox → The             |
| amod       | 形容词修饰名词 | fox → quick           |
| aux        | 助动词         | running → is          |
| prep/agent | 介词           | sat → on              |
| cc         | 并列连词       | dogs → and            |
| conj       | 并列的后一项   | cats → dogs           |
| compound   | 复合词         | stop → bus            |
| punct      | 标点           | jumped → .            |

```python
.format(str(token.text), str(token.dep_), str(token.head.text), str([child for child in token.children])))
```
