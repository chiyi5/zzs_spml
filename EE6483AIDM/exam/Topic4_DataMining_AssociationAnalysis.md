# EE6483 Topic 4：数据挖掘与关联分析（Data Mining & Association Analysis）

> **考试定位**：关联规则（ARM）在 7 份卷子里出现了 6 次，通常是 Q1(b)/(c) 或 Q2(a)，约 8–15 分。
>
> | 卷子 | 考法 |
> |---|---|
> | 25-S2 | ARM 概念 + 计算 support |
> | 25-S1 | FP-Growth |
> | 24-S2 | **Apriori**：写出每次扫描的候选 / 频繁项集（minsup 50%）+ 从频繁 3 项集推强规则（conf 80%）+ 降低 support 的目的与影响 |
> | 24-S1 | **FP-Growth**：Head table + FP-tree + {A} 的条件模式基 / 条件 FP-tree + 判断 {A,C} 是否频繁 |
> | 23-S1 | 条件 FP-tree 是**单分支**时为什么可以直接枚举频繁模式 |
> | 22-S1 | ARM 的两个任务 + FP-Growth 为什么比 Apriori 快 + 选规则用什么指标（lift） |
>
> **计算题**：Apriori 逐层表格、FP-tree 构建、条件模式基、规则置信度。**概念题**：两个任务、Apriori 原理、FP-Growth 的优势、lift。
> 前半部分"数据挖掘简介"基本不考计算，看懂概念即可。

---

# Part A：数据挖掘简介（Introduction to Data Mining）

1.数据的基本概念

Attribute（属性），Object（对象）

常见的数据类型：
Data matrix；
Transaction data（事务数据）：一种特殊的记录数据，每条记录（transaction）包含一组 item。
Graph data（例如网页链接）

Data → Information（关系） → Knowledge（认识）（→ Wisdom）

2.什么是数据挖掘
Knowledge discovery from data (KDD)：从海量数据中提取有趣的知识，即非平凡的、隐含的、事先未知的、潜在有用的模式。

判断依据：简单查询、排序、计数、信号处理都不算；需要从数据中建立模型、发现模式的才算。

| 活动 | 是否数据挖掘 | 理由 |
|---|---|---|
| 按性别划分公司客户 | 否 | 简单的数据库查询 |
| 按学号给学生数据库排序 | 否 | 简单的排序操作 |
| 统计选修 IE4483 的 EEE 学生人数 | 否 | 简单计数 / 查询 |
| 用历史记录预测公司未来股价 | **是** | 预测建模 (predictive modelling) |
| 提取声波的频率 | 否 | 信号处理 |
| 监测病人心率是否异常 | **是** | 建立"正常"心率的模型，检测异常 (anomaly detection) |
| 上网搜索哪里能抓到稀有宝可梦 | 否 | 信息检索 / 网页搜索 |
| 金融机构识别可能的欺诈交易 | **是** | 异常检测 / 分类 |
| 超市优化商品摆放和促销 | **是** | 关联分析（哪些商品常被一起买） |
| 零售公司改进营销策略 | **是** | 聚类做客户细分，以及分类、关联分析 |

3.KDD 过程

```
Input Data → Data Pre-processing → Data Mining → Post-processing → 知识
```

| 阶段 | 内容 |
|---|---|
| **Pre-processing** | 数据集成、归一化、特征选择、降维 |
| **Data Mining** | 模式发现：关联与相关、分类、聚类、异常分析… |
| **Post-processing** | 模式评估、模式选择、模式解释、可视化 |

数据挖掘是 KDD 的<u>关键步骤</u>。
预处理通常是整个过程中<u>最费力、最耗时</u>的一步。
后处理确保只保留有效、有用的结果。

4.数据挖掘任务

```
                 Data Mining
        ┌─────────────┴─────────────┐
   Predictive (model)          Descriptive (relationship)
   ├ Classification            ├ Clustering
   ├ Regression                ├ Summarization
   ├ Time Series Analysis      ├ Association Rules
   └ Prediction                └ Sequence Discovery
```

Predictive（预测型）：建立模型，根据其他属性预测某个属性的值。
Descriptive（描述型）：发现数据中的模式和关系，例如关联、聚类、趋势、异常。

**主要功能（Functionalities）**

| 功能 | 说明 |
|---|---|
| Generalization（特征化与区分） | 概括、汇总、对比数据特征 |
| Association（关联与相关） | 例：Diaper ⇒ Beer [support 0.5%, confidence 75%] |
| Classification & Prediction | 构建描述和区分类别的模型（决策树、分类规则、神经网络），用于预测；也可以预测未知的数值 |
| Cluster analysis | 类标签未知，把数据分组成新的类；最大化类内相似度、最小化类间相似度 |
| Outlier analysis | 处理不符合数据一般行为的对象，用于欺诈检测、罕见事件分析 |

---

# Part B：关联分析（Association Rule Mining, ARM）

## 5. 基本概念

**ARM**：在数据集中寻找 item 之间的关系，即频繁模式、关联、相关或因果结构。**Frequent pattern** 是在数据库中频繁出现的模式（项集、序列等）。

| 术语 | 定义 |
|---|---|
| $I = \{i_1, \dots, i_d\}$ | 数据集里全部 d 个 item |
| $T = \{t_1, \dots, t_N\}$ | N 个 transaction，每个 $t_j \subseteq I$ |
| **Itemset** | 0 个或多个 item 的集合；含 k 个 item 的叫 **k-itemset**，例如 {bread, coke, milk} 是 3-itemset |
| **Superset / Subset** | X 的所有 item 都在 Y 里，则 Y 是 X 的超集，X 是 Y 的子集 |
| **Transaction 包含 X** | $X \subseteq t_j$ |
| **Support count** $\sigma(X)$ | 包含 X 的 transaction 个数 |
| **Association rule** | $X \to Y$，其中 $X, Y \subseteq I$ 且 $X \cap Y = \emptyset$ |

## 6. Support、Confidence、Lift（必背）

**项集的 Support**：

$$
\text{Support}(X) = \frac{\sigma(X)}{|T|} = P(X)
$$

**规则的 Support**：这条规则在数据集中**适用的频率**。

$$
\text{Support}(X \to Y) = \frac{\sigma(X \cup Y)}{|T|} = P(X \cup Y)
$$

**规则的 Confidence**：包含 X 的事务中，有多大比例也包含 Y。

$$
\text{Confidence}(X \to Y) = \frac{\sigma(X \cup Y)}{\sigma(X)} = P(Y \mid X)
$$

**规则的 Lift**：X 和 Y 之间的相关性。

$$
\text{Lift}(X \to Y) = \frac{\text{Confidence}(X \to Y)}{\text{Support}(Y)} = \frac{P(X, Y)}{P(X)\,P(Y)}
$$

$$
\text{Lift} \;\begin{cases} = 1 & X \text{ 与 } Y \text{ 独立} \\ > 1 & X \text{ 与 } Y \text{ 正相关} \\ < 1 & X \text{ 与 } Y \text{ 负相关} \end{cases}
$$

> ⚠️ 注意区分：**项集的 support** 只看一个项集；**规则的 support** 看的是 $X \cup Y$。规则的 support 和 confidence 的**分子相同**，都是 $\sigma(X \cup Y)$，分母不同。

### 课件例子：购物篮

| TID | Items |
|---|---|
| 1 | Bread, Coke, Milk |
| 2 | Beer, Bread |
| 3 | Beer, Coke, Diaper, Milk |
| 4 | Beer, Bread, Diaper, Milk |
| 5 | Coke, Diaper, Milk |

- $\sigma(\{\text{Beer, Milk, Diaper}\}) = 2$（TID 3, 4）
- $\sigma(\{\text{Milk, Diaper}\}) = 3$（TID 3, 4, 5）

对于规则 {Milk, Diaper} → {Beer}：

$$
\text{Support} = \frac{2}{5} = 0.40, \qquad \text{Confidence} = \frac{2}{3} = 0.67
$$

### 课件例子：Lift，茶和咖啡

|  | Coffee | ¬Coffee | 合计 |
|---|---|---|---|
| **Tea** | 150 | 50 | 200 |
| **¬Tea** | 650 | 150 | 800 |
| 合计 | 800 | 200 | 1000 |

规则 Tea → Coffee：

$$
\text{Confidence} = P(\text{Coffee} \mid \text{Tea}) = \frac{150}{200} = 0.75
$$

看起来置信度很高，但是：

$$
P(\text{Coffee}) = \frac{800}{1000} = 0.8, \qquad P(\text{Coffee} \mid \neg\text{Tea}) = \frac{650}{800} = 0.8125
$$

不喝茶的人喝咖啡的比例反而更高。

$$
\text{Lift}(\text{Tea} \to \text{Coffee}) = \frac{0.75}{0.8} = 0.9375 < 1
$$

**结论**：这条规则有**误导性**。喝茶和喝咖啡其实是**轻微负相关**。所以**强规则不一定有趣**，要用 lift 这类 interestingness measure 补充 support 和 confidence。

## 7. ARM 的问题定义与两个子任务

**ARM**：给定事务集 T，找出所有满足以下条件的规则 $X \to Y$：

$$
\text{support} \ge \text{minsup} \quad\text{且}\quad \text{confidence} \ge \text{minconf}
$$

**暴力方法不可行**：d 个 item 一共有这么多条可能的规则：
$$
R = 3^d - 2^{d+1} + 1
$$

例如 d = 6 时，$R = 729 - 128 + 1 = 602$。

**两个子任务（22-S1 考过）**：

1. **Frequent Itemset Generation（频繁项集生成）**：找出所有 support ≥ minsup 的项集，这些项集叫 **frequent itemsets**。
2. **Rule Generation（规则生成）**：从频繁项集中提取所有高置信度的规则，这些规则叫 **strong rules**。

- **频繁项集生成的计算量远大于规则生成。**
- **Strong rule**：support ≥ minsup 且 confidence ≥ minconf。
- **Interesting rule**：在 strong 的基础上 lift > 1。

## 8. 频繁项集生成：Lattice 结构

- d 个 item 最多有 $2^d - 1$ 个可能的（非空）项集，可以用**格结构 (lattice)** 列举。例如 5 个 item 有 $2^5 - 1 = 31$ 个候选。
- **暴力法**：对格中每个候选项集都扫描一遍数据库计数，复杂度是 $O(NMw)$。
  - N：事务数
  - $M = 2^d - 1$：候选项集数
  - w：最长事务的长度

**降低复杂度的两个方向**：

1. **减少候选项集数 M**：用 Apriori 原理剪枝。
2. **减少比较次数**：用更高级的数据结构存储候选项集或压缩数据集，例如 FP-tree。

## 9. Apriori 原理与算法

### 9.1 Apriori 原理（Agrawal & Srikant, 1994）

> **如果一个项集是频繁的，那么它的所有子集也一定是频繁的。**

**等价的逆否命题**（用于剪枝）：

> **如果一个项集是不频繁的，那么它的所有超集也一定是不频繁的。**

- 例 1：{c, d, e} 是频繁的，所以 {c,d}、{c,e}、{d,e}、{c}、{d}、{e} 都是频繁的。
- 例 2：{a, b} 是不频繁的，所以所有包含 a、b 的超集（abc、abd、…、abcde）都**不用计数，直接剪掉**。这叫 **support-based pruning**。

原理成立的原因：support 具有**反单调性 (anti-monotone)**。超集出现的事务一定是子集出现事务的一部分，所以

$$
X \subseteq Y \;\Rightarrow\; \sigma(X) \ge \sigma(Y)
$$

### 9.2 Apriori 算法

```
1. k = 1；
2. 生成所有频繁 1-项集 L1；
3. 重复，直到不再产生新的频繁项集：
   3.1 由频繁 k-项集 Lk 生成候选 (k+1)-项集 C(k+1)；         ← 连接 (join)
   3.2 剪掉含有不频繁 k-子集的候选 (k+1)-项集；               ← 剪枝 (prune)
   3.3 扫描数据库，计算每个候选的 support；
   3.4 删掉不频繁的候选，得到 L(k+1)。
```

| 符号 | 含义 |
|---|---|
| $C_k$ | 候选 k-项集 (candidate) |
| $L_k$ | 频繁 k-项集 (large / frequent) |

### 9.3 候选生成：连接 + 剪枝（易错）

**连接 (self-join)**：$L_k$ 里的项集先按顺序排好，**只有前 k−1 个 item 相同**的两个项集才合并。

```
insert into C(k+1)
select p.item1, …, p.itemk, q.itemk
from Lk p, Lk q
where p.item1 = q.item1, …, p.item(k-1) = q.item(k-1), p.itemk ≠ q.itemk
```

- 例：$L_3 = \{abc, abd, \dots\}$。abc 和 abd 的前两项都是 ab，合并得到 abcd。
- 例：{Beer, Diapers} 和 {Bread, Milk} 的第一项不同，**不合并**。
- 如果 {Bread, Diapers, Milk} 是合法候选，它一定是由 {Bread, Diapers} 和 {Bread, Milk} 合并得到的。

**剪枝 (prune)**：新候选的**所有 k-子集**都必须在 $L_k$ 里，否则直接删掉，**不用扫描数据库计数**。

- 例：如果 {Diapers, Milk} 不频繁，那么即使 {Bread, Diapers, Milk} 能由连接得到，也要剪掉。

### 9.4 课件例子 0（minsup count = 2，d = 5，|T| = 4）

| Tid | Items |
|---|---|
| 10 | A, C, D |
| 20 | B, C, E |
| 30 | A, B, C, E |
| 40 | B, E |

**第 1 次扫描**：C1 = {A:2, B:3, C:3, **D:1**, E:3}，D 不频繁，所以 **L1 = {A:2, B:3, C:3, E:3}**。

**第 2 次扫描**：C2 = {AB:1, AC:2, AE:1, BC:2, BE:3, CE:2}，**L2 = {AC:2, BC:2, BE:3, CE:2}**。

**生成 C3**：

- 按前缀连接：
  - AC 没有同前缀的伙伴
  - BC + BE → BCE
  - CE 没有同前缀的伙伴
- 剪枝检查 BCE 的子集：BC、BE、CE 都在 L2，保留。
- 所以 C3 = {BCE}。
- 课件写的 C3′ = {ABC, ACE, BCE} 是没按前缀连接时的样子：ABC 含 AB（不频繁），ACE 含 AE（不频繁），都会被剪掉，结果一样。

**第 3 次扫描**：**L3 = {BCE:2}**。

### 9.5 课件 Example 1 ⭐（minsup = 30%，minconf = 60%）

| TID | Items |
|---|---|
| 1 | N, E, W |
| 2 | N, O, W |
| 3 | W, E |
| 4 | O, N, E |
| 5 | O, W, N |
| 6 | G, O |

**(a) 用 Apriori 找所有频繁项集**

最小支持计数：

$$
\text{minsup count} = 6 \times 0.3 = 1.8 \;\Rightarrow\; \sigma \ge 2
$$

> 支持计数必须是整数，"≥ 1.8"就等于"≥ 2"。**向上取整。**

**C1 → L1**：

| 1-itemset | N | E | W | O | G |
|---|---|---|---|---|---|
| count | 4 | 3 | 4 | 4 | **1** ✗ |

L1 = {N, E, W, O}

**C2 → L2**：

| 2-itemset | NE | NW | NO | EW | EO | WO |
|---|---|---|---|---|---|---|
| count | 2 | 3 | 3 | 2 | **1** ✗ | 2 |

L2 = {NE, NW, NO, EW, WO}

**C3 → L3**：

| 3-itemset | 剪枝检查 | count |
|---|---|---|
| NEW | 子集 NE、NW、EW 都频繁，保留 | **1** ✗ |
| NEO | 子集 **EO** 不频繁，**剪掉**，不用计数 | — |
| NWO | 子集 NW、NO、WO 都频繁，保留 | **2** ✓ |
| WEO | 子集 **EO** 不频繁，**剪掉** | — |

L3 = {NWO}。C4 为空，算法结束。

**频繁项集**：N, E, W, O, NE, NW, NO, EW, WO, NWO，共 10 个。

**(b) 两条置信度 ≥ 60% 的规则**
$$
\text{conf}(\{N,W\} \to \{O\}) = \frac{\sigma(\{N,W,O\})}{\sigma(\{N,W\})} = \frac{2}{3} = 66.7\% > 60\%
$$

$$
\text{conf}(\{N,O\} \to \{W\}) = \frac{\sigma(\{N,O,W\})}{\sigma(\{N,O\})} = \frac{2}{3} = 66.7\% > 60\%
$$

**其他满足条件的规则**：

| 规则 | 置信度 |
|---|---|
| {W,O} → {N} | 2/2 = **100%** |
| N → W | 3/4 = 75% |
| W → N | 3/4 = 75% |
| N → O | 3/4 = 75% |
| O → N | 3/4 = 75% |
| E → N | 2/3 = 66.7% |
| E → W | 2/3 = 66.7% |

### 9.6 Exercise 4.2 (2) ⭐：Apriori（minsup count = 2）

| TID | Items | TID | Items |
|---|---|---|---|
| 1 | {A,B} | 6 | {A,B,C,D} |
| 2 | {B,C,D} | 7 | {A} |
| 3 | {A,C,D,E} | 8 | {A,B,C} |
| 4 | {A,D,E} | 9 | {A,B,D} |
| 5 | {A,B,C} | 10 | {B,C,E} |

**L1**：A:8, B:7, C:6, D:5, E:3，全部频繁。

**C2**（$\binom{5}{2} = 10$ 个）：AB:5, AC:4, AD:4, AE:2, BC:5, BD:3, **BE:1** ✗, CD:3, CE:2, DE:2

**L2**：AB:5, AC:4, AD:4, AE:2, BC:5, BD:3, CD:3, CE:2, DE:2，共 9 个。

**C3′（连接）**：
- 前缀 A：AB、AC、AD、AE 两两合并 → ABC, ABD, ABE, ACD, ACE, ADE
- 前缀 B：BC + BD → BCD
- 前缀 C：CD + CE → CDE

**C3（剪枝）**：ABE 含 **BE**（不频繁），剪掉。其余计数：

| 候选 | ABC | ABD | ACD | ACE | ADE | BCD | CDE |
|---|---|---|---|---|---|---|---|
| count | 3 | 2 | 2 | **1** ✗ | 2 | 2 | **1** ✗ |

**L3**：ABC:3, ABD:2, ACD:2, ADE:2, BCD:2，共 5 个。

**C4**：只有 ABC 和 ABD 共享前缀 AB，合并得 ABCD。它的 3-子集 ABC、ABD、ACD、BCD 都频繁，保留。计数 ABCD = 1（只有 TID 6）✗，所以 **L4 = ∅**，结束。

**结果**：频繁项集共 **5 + 9 + 5 = 19** 个，跟 FP-Growth 的结果相同（见 §10.5）。

## 10. FP-Growth 算法（Han, Pei & Yin, 2000）

### 10.1 思想

- 把数据集**压缩**成一棵 **FP-tree（frequent pattern tree）**。
- 构建方法：逐条读入事务，把每条事务映射成树上的一条路径。
  - 不频繁的 item 丢掉
  - 频繁 item 按 **support 降序**排列
- 不同事务如果有**相同的前缀**，它们在树上的路径就会**重叠**，从而达到压缩效果。
- 建好树之后，用**递归的分治法**挖掘频繁项集。
- **比 Apriori 大约快一个数量级**，对长、短频繁项集都高效且可扩展。

### 10.2 关键步骤

1. **第一次扫描数据库**：算每个 item 的 support，删掉不频繁的，按 support **降序**排成 **F-list**，建 **header table**。
2. **第二次扫描**：每条事务只保留频繁 item 并按 F-list 排序，然后插入 FP-tree。共享前缀的计数加 1，新分支的计数为 1。header table 用指针链接同一个 item 的所有节点。
3. **对 header table 里的每个 item（从最下面、support 最小的开始）**：
   - 沿指针找到该 item 的所有节点，取出每个节点到根的**前缀路径**，计数用**该节点自己的计数**。这些前缀路径的集合就是它的**条件模式基（Conditional Pattern Base, CPB）**。
   - 在 CPB 里累加每个 item 的计数，**删掉不频繁的**，用剩下的构建**条件 FP-tree**。
4. **递归挖掘**条件 FP-tree，把后缀不断"生长"成更长的频繁项集。如果条件 FP-tree **只有一条路径（single path）**，就**直接枚举**路径上 item 的所有组合。

### 10.3 Pattern growth 性质（原理）

设 α 是 DB 中的频繁项集，B 是 α 的条件模式基，β 是 B 中的项集，那么：

$$
\alpha \cup \beta \text{ 在 DB 中频繁} \iff \beta \text{ 在 } B \text{ 中频繁}
$$

- 例："fcabm" 是频繁的，当且仅当 "fcab" 在 m 的 CPB 中是频繁的。
- 例：如果 "b" 在包含 "m" 的事务中不频繁，那么 "bm" 就不是频繁项集。

### 10.4 课件例子：FP-tree 构建（minsup = 3）

| TID | Items bought | 排序后的频繁 items |
|---|---|---|
| 100 | {f, a, c, d, g, i, m, p} | {f, c, a, m, p} |
| 200 | {a, b, c, f, l, m, o} | {f, c, a, b, m} |
| 300 | {b, f, h, j, o, w} | {f, b} |
| 400 | {b, c, k, s, p} | {c, b, p} |
| 500 | {a, f, c, e, l, p, m, n} | {f, c, a, m, p} |

**Header table**：f:4, c:4, a:3, b:3, m:3, p:3。**F-list = f-c-a-b-m-p**。

> f 和 c 都是 4，课件把 f 排在前面。**同频时的顺序要固定**，并且全题保持一致。

**FP-tree**：

```
{}
├── f:4
│   ├── c:3
│   │   └── a:3
│   │       ├── m:2
│   │       │   └── p:2
│   │       └── b:1
│   │           └── m:1
│   └── b:1
└── c:1
    └── b:1
        └── p:1
```

**m 的条件 FP-tree**：

- m 的 CPB = {fca:2, fcab:1}
- 累加计数：f:3, c:3, a:3, b:1。b 不频繁（< 3），删掉。
- m 的条件 FP-tree 是**单一路径** f:3 → c:3 → a:3。

**直接枚举**，得到含 m 的频繁项集，support 都是 3：

$$
m,\; fm,\; cm,\; am,\; fcm,\; fam,\; cam,\; fcam
$$

### 10.5 Exercise 4.2 (1) ⭐：FP-Growth 完整解（minsup count = 2）

数据集和 §9.6 相同。

**Step 1：第一次扫描，排出 F-list**

| 1-itemset | A | B | C | D | E |
|---|---|---|---|---|---|
| count | 8 | 7 | 6 | 5 | 3 |

**F-list：A − B − C − D − E**。全部频繁，而且每条事务本来就是这个顺序。

**Step 2：第二次扫描，建 FP-tree**

前两条事务读完后：
- TID 1 {A,B}：null → A:1 → B:1
- TID 2 {B,C,D}：A 不在里面，所以从 null **另开一个分支** null → B:1 → C:1 → D:1

全部读完后的 FP-tree：

```
null
├── A:8
│   ├── B:5
│   │   ├── C:3
│   │   │   └── D:1
│   │   └── D:1
│   ├── C:1
│   │   └── D:1
│   │       └── E:1
│   └── D:1
│       └── E:1
└── B:2
    └── C:2
        ├── D:1
        └── E:1
```

（Header table：A, B, C, D, E 各有指针，链接到树中同名的所有节点。）

> 课件提醒：FP-tree **不唯一**。它取决于同频 item 的排序方式，但最后挖出来的频繁项集是一样的。

**Step 3：每个 item 的条件模式基和条件 FP-tree**（从最下面的 E 开始）

| Item | 条件模式基（CPB） | CPB 中的计数 | 删掉不频繁后（条件 FP-tree 的输入） |
|---|---|---|---|
| **E** | {ACD:1, AD:1, BC:1} | A:2, B:1 ✗, C:2, D:2 | {ACD:1, AD:1, C:1} |
| **D** | {ABC:1, AB:1, AC:1, A:1, BC:1} | A:4, B:3, C:3 | {ABC:1, AB:1, AC:1, A:1, BC:1} |
| **C** | {AB:3, A:1, B:2} | A:4, B:5 | {AB:3, A:1, B:2} |
| **B** | {A:5} | A:5 | {A:5} |
| **A** | ∅ | — | — |

> CPB 的取法：以 D 为例，树中有 5 个 D 节点。
> - A→B→C→**D:1** 得 ABC:1
> - A→B→**D:1** 得 AB:1
> - A→C→**D:1** 得 AC:1
> - A→**D:1** 得 A:1
> - B→C→**D:1** 得 BC:1
>
> 前缀路径的计数用的是 **D 节点自己的计数**，不是路径上节点的计数。

**Step 4：递归挖掘**

**以 E 结尾**：条件 FP-tree 由 {ACD:1, AD:1, C:1} 构成，A:2, C:2, D:2 各自频繁，得到 **AE:2, CE:2, DE:2**。继续递归：

- **DE** 的 CPB = {AC:1, A:1}：A:2 ✓，C:1 ✗，得到 **ADE:2**
- **CE** 的 CPB = {A:1}：A:1 ✗，没有更长的
- **AE** 的 CPB = ∅

**以 D 结尾**：A:4, B:3, C:3，得到 **AD:4, BD:3, CD:3**。继续递归：

- **CD** 的 CPB = {AB:1, A:1, B:1}：A:2, B:2，得到 **ACD:2, BCD:2**。再往下，BCD 的 CPB = {A:1} ✗，所以 ABCD 不频繁。
- **BD** 的 CPB = {A:2}，得到 **ABD:2**

**以 C 结尾**：A:4, B:5，得到 **AC:4, BC:5**。递归 BC 的 CPB = {A:3}，得到 **ABC:3**。

**以 B 结尾**：得到 **AB:5**。

**汇总**（14 个多项集 + 5 个单项 = **19 个**，跟 Apriori 一致）：

| 后缀 | 频繁项集（support count） |
|---|---|
| E（3） | AE:2, CE:2, DE:2, ADE:2 |
| D（5） | AD:4, BD:3, CD:3, ABD:2, ACD:2, BCD:2 |
| C（6） | AC:4, BC:5, ABC:3 |
| B（7） | AB:5 |
| A（8） | — |

**跟课件 Fig 的对照**：课件"D 的条件模式基"那页列出的结果是 AD, BD, CD, ACD, BCD, ABD 和 D，跟上表一致。

### 10.6 FP-Growth vs Apriori（22-S1、23-S1 考过）

**为什么 FP-Growth 更快？**

1. **不产生候选项集**：Apriori 每一层都要连接、剪枝、生成大量候选；FP-Growth 直接"生长"模式。
2. **只扫描数据库两次**：第一次算 F-list，第二次建树。Apriori 每一层都要扫描一次，共 k 次。
3. **FP-tree 是压缩表示**：共享前缀的事务合并成一条路径，内存紧凑而且信息完整（compact yet complete）。
4. **分治 (divide-and-conquer)**：把问题分解成在一个个**更小的条件数据库**上挖掘，搜索空间越来越小。

**条件 FP-tree 是单分支时，为什么可以直接枚举？**

- 单一路径上所有 item 的计数都 ≥ minsup（不频繁的已被删掉）。
- 这条路径上任意一个子集组合，跟当前后缀合起来出现的次数，等于组合中**最下面那个节点的计数**，也就是这些节点计数的**最小值**，所以一定 ≥ minsup。
- 因此**路径上所有 item 的组合（加上后缀）都是频繁项集**，support 就是组合中最小的那个计数。不需要再递归构建条件树，直接列举 $2^n - 1$ 种组合即可。
- 例：m 的条件 FP-tree 是 f:3 → c:3 → a:3，直接得到 fm, cm, am, fcm, fam, cam, fcam，support 都是 3。

## 11. 规则生成（ARM 第二个任务）

### 11.1 方法

给定频繁项集 Y，找出它所有的非空真子集 $X \subset Y$，使规则 $X \to (Y - X)$ 满足最小置信度：

```
for 每个频繁项集 Y:
    for Y 的每个非空真子集 X:
        if σ(Y) / σ(X) ≥ minconf:
            输出规则 X → (Y − X)
```

- 若 $|Y| = k$，一共有 $2^k - 2$ 条候选规则（不算 $Y \to \emptyset$ 和 $\emptyset \to Y$）。
- **如果 Y 不频繁，就不考虑由它导出的任何规则。**
- 规则的 support 就是 $\sigma(Y)/|T|$，已经满足 minsup，所以**只需检查 confidence**。

**例**：Y = {milk, peanutbutter, bread}，k = 3，一共 $2^3 - 2 = 6$ 条候选规则：

- {milk} → {peanutbutter, bread}
- {peanutbutter} → {milk, bread}
- {bread} → {milk, peanutbutter}
- {milk, peanutbutter} → {bread}
- {milk, bread} → {peanutbutter}
- {peanutbutter, bread} → {milk}

### 11.2 Confidence-based pruning

> 如果规则 $X \to Y - X$ 不满足置信度阈值，那么对 X 的任何子集 $X'$，规则 $X' \to Y - X'$ 也一定不满足。

**原因**：分子 $\sigma(Y)$ 不变，前件变小时分母变大：
$$
X' \subseteq X \;\Rightarrow\; \sigma(X') \ge \sigma(X) \;\Rightarrow\; \frac{\sigma(Y)}{\sigma(X')} \le \frac{\sigma(Y)}{\sigma(X)} < \text{minconf}
$$

**直观理解**：把 item 从前件挪到后件，置信度只会下降或不变。

**另一种说法**：前件相同的规则，可以把后件合并成新的候选规则。

- 例：Rule 1 {Diapers} → {BabyWipes}（conf 0.8）；Rule 2 {Diapers} → {Milk}（conf 0.3）
- 可以合并成候选 {Diapers} → {BabyWipes, Milk}。
- 只要 Rule 1 或 Rule 2 有一条不满足置信度阈值，这条合并规则就可以**直接剪掉**。

### 11.3 Exercise 4.3 ⭐：{A,B,C,D} 的候选规则与剪枝

**题目**：{A,B,C,D} 是频繁项集，列出所有候选规则。如果 {B,C} → {A,D} 不是强规则，哪些规则可以被剪掉？

**(1) 候选规则**：$2^4 - 2 = 14$ 条

| 前件大小 | 规则 |
|---|---|
| 3 | {ABC}→{D}，{ABD}→{C}，{ACD}→{B}，{BCD}→{A} |
| 2 | {AB}→{CD}，{AC}→{BD}，{AD}→{BC}，**{BC}→{AD}**，{BD}→{AC}，{CD}→{AB} |
| 1 | {A}→{BCD}，**{B}→{ACD}**，**{C}→{ABD}**，{D}→{ABC} |

**(2) 剪掉的规则**：**{B} → {A,C,D}** 和 **{C} → {A,B,D}**。它们的前件 {B}、{C} 都是 {B,C} 的子集。

**证明**：

已知 {B,C} → {A,D} 不是强规则，即

$$
\frac{\sigma(ABCD)}{\sigma(BC)} < \text{minconf}
$$

又因为 $\sigma(B) \ge \sigma(BC)$，所以

$$
\text{conf}(B \to ACD) = \frac{\sigma(ABCD)}{\sigma(B)} \le \frac{\sigma(ABCD)}{\sigma(BC)} < \text{minconf}
$$

同理，$\sigma(C) \ge \sigma(BC)$，所以 $\text{conf}(C \to ABD) < \text{minconf}$。

> ⚠️ 只能剪**前件是 {B,C} 子集**的规则。像 {A} → {BCD} 这种前件不是 {B,C} 子集的，不能根据这条信息剪掉。

## 12. 补充（课件标 Extra material）：Maximal 与 Closed 频繁项集

| 概念 | 定义 | 特点 |
|---|---|---|
| **Maximal frequent itemset** | 频繁，并且**没有任何一个直接超集是频繁的** | 最小的表示：所有频繁项集都能由它们导出；但**丢失了子集的 support 信息**，需要再扫描一次数据库 |
| **Closed itemset** | **没有任何一个直接超集**跟它的 support **完全相同** | — |
| **Closed frequent itemset** | closed 且 support ≥ minsup | 最小表示，**而且不丢失 support 信息** |

**包含关系**：

$$
\text{Maximal FI} \subseteq \text{Closed FI} \subseteq \text{Frequent Itemsets}
$$

所有 maximal frequent itemset 都是 closed 的，因为它的直接超集都不频繁，support 一定更小。

**课件例子**（minsup = 40%，即 σ ≥ 2）：

| TID | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Items | abc | abcd | bce | acde | de |

- **频繁项集**（14 个）：
  - 1-项集：a:3, b:3, c:4, d:3, e:3
  - 2-项集：ab:2, ac:3, ad:2, bc:3, cd:2, ce:2, de:2
  - 3-项集：abc:2, acd:2
- **Closed frequent**：c, d, e, ac, bc, ce, de, abc, acd
  - a 不是：ac 的 support 也是 3
  - b 不是：bc 也是 3
  - ab 不是：abc 也是 2
  - ad、cd 不是：acd 也是 2
- **Maximal frequent**：abc, acd, ce, de

---

## 13. 考前速记 & 易错点

1. **三个公式**：
   - $\text{Support} = \sigma(X \cup Y)/|T|$
   - $\text{Confidence} = \sigma(X \cup Y)/\sigma(X)$
   - $\text{Lift} = \text{Conf}/\text{Support}(Y)$
   - Lift > 1 正相关，= 1 独立，< 1 负相关
2. **minsup 是百分比时，换算成计数后向上取整**，例如 6 × 30% = 1.8，就要求 σ ≥ 2。
3. **Apriori 每一层都写 $C_k$ 和 $L_k$**：
   - 先**连接**：只合并前 k−1 项相同的项集
   - 再**剪枝**：有不频繁的 k-子集就删，**不用计数**
   - 再**扫描计数**，删掉不频繁的
   - 题目问"每次扫描的候选 / 频繁项集"（24-S2）时，三步都要写出来
4. **FP-tree**：
   - 先排 F-list（降序），删掉不频繁的 item
   - 每条事务**按 F-list 排序**后再插入
   - 共享前缀的计数加 1；从根开始就不同的事务要**另开分支**（例如 Ex4.2 的 B:2）
   - **同频 item 的顺序要固定**，全题一致
5. **条件模式基**：沿 header table 的指针找到该 item 的**每个节点**，取它到根的前缀路径，**计数用该节点的计数**。然后**删掉 CPB 里不频繁的 item**，再建条件 FP-tree。
6. **单分支条件 FP-tree**：直接枚举路径上所有组合（加上后缀），support 取组合中的最小计数。
7. **判断某个项集是否频繁**（例如 24-S1 的 {A,C}）：在 C 的 CPB 里看 A 的累计计数是否 ≥ minsup。
8. **FP-Growth 比 Apriori 快的原因**：不产生候选、只扫描两次、FP-tree 压缩、分治。
9. **规则生成**：|Y| = k 时有 $2^k - 2$ 条候选；只要检查 confidence。**Confidence-based pruning**：某规则不强时，前件是它前件子集的规则都可以剪掉。
10. **降低 minsup 的目的与影响（24-S2）**：
    - 目的：发现**低频但有价值**的模式（例如贵重商品）
    - 影响：频繁项集和候选数量大增，计算量和内存都上升；还会产生更多**偶然、无意义**的规则
    - 这一条是按 Apriori 原理推出的标准答法，课件没有直接给出
11. **Strong ≠ Interesting**：强规则还要看 lift（茶和咖啡的例子）。**选规则的指标（22-S1）**：support、confidence 和 **lift**。
