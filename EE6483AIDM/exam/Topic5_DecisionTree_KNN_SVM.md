# EE6483 Topic 5：分类、决策树、KNN 与 SVM

> **考试定位**：
>
> | 考点 | 出现过的卷子与考法 |
> |---|---|
> | **决策树**（Q1 或 Q2） | 21-S1 Q1(b) 熵 + 信息增益 + Gini + ID3 选根节点；25-S2 Q2(b) 熵 + 信息增益 + **增益率** + ID3 vs C4.5 哪个过拟合风险小（15 分）；24-S2 Q3(b) 在二维数据上画决策树 |
> | **分类评价指标** | 22-S1 Q2(c) 混淆矩阵算 accuracy / precision / recall；24-S2 Q3(a)(i) 阈值变化对 TP / FP / precision / recall 的影响 |
> | **KNN** | 24-S2 3-NN + L∞ 距离（选择题）；23-S1 决策树 vs KNN 两点区别；24-S2 Q4(a) 增大 K 对偏差方差的影响 |
> | **SVM** | **7 份卷子全有**，一般在 Q3：画决策边界、找支持向量、算 margin、删点后边界会不会变、软间隔 C 的作用 |
>
> 老师复习课原话（大意）：决策树就是按顺序用不同属性提问、把大表拆成小表；ID3 用信息增益，C4.5 用增益率；KNN 是 lazy learner；SVM 的关键是调整 w 和 b 让 margin 最大，**w 和 b 的具体推导由后半学期的 Prof Wen 讲**。

---

# Part A：分类与决策树

## 1. 分类的基本概念

**分类 (Classification)**：根据对象的特征或属性，把它分到**预先定义好的类别**之一。
$$
y = f(\mathbf{X})
$$

输入是特征向量 $\mathbf{X}$，输出是类标签 $y$。应用包括垃圾邮件识别、语音识别、图像分类、信用卡欺诈检测等。

**两个步骤**：

1. **训练 (learning) 阶段**：用训练集构建分类模型（分类器）。
2. **分类阶段**：用训练好的分类器预测测试数据或新数据的类标签。

- 模型要能**拟合训练数据**。
- 如果在没见过的测试数据上也能预测得好，说明它有好的**泛化能力 (generalization)**。

**典型流程**：原始数据 → 预处理 / 清洗 → 特征选择 → 划分训练集与测试集 → 训练分类器 → 评估性能 → 用于新数据。

### 数据样本与属性

- 一个样本可以表示成 n 维属性向量 $\mathbf{X} = \{x_1, x_2, \dots, x_n\}$。样本也叫 data point、example、object、instance、tuple。
- 每个样本属于一个预定义的类，类标签一般是**离散、无序**的。

### 四种属性类型

| 类型 | 说明 | 可做的运算 | 例子 |
|---|---|---|---|
| **Nominal（名义）** | 只是不同的名字，用来区分对象 | $=, \ne$ | 员工 ID、眼睛颜色、性别、血型 |
| **Ordinal（序数）** | 能排序 | $<, >$ | 评级 {poor, average, good, excellent}、成绩、门牌号 |
| **Interval（区间）** | **差值**有意义，有度量单位 | $+, -$ | 日历日期、摄氏 / 华氏温度 |
| **Ratio（比率）** | 差值和**比值**都有意义 | $\times, \div$ | 秒、天数、计数、质量、长度、电流 |

- Nominal 和 Ordinal 是**类别型 / 定性**属性。
- Interval 和 Ratio 是**数值型 / 定量**属性。

> **区分 Interval 和 Ratio**：看有没有**真正的零点**。摄氏 0 度不代表"没有温度"，所以 20°C 不是 10°C 的"两倍热"，属于 interval。长度 0 就是没有长度，属于 ratio。

**常见分类模型**：决策树、基于规则的分类、KNN、SVM、神经网络、贝叶斯分类器、集成方法。

---

## 2. 决策树

### 2.1 结构

- 流程图式的树结构：
  - 每个**内部节点**（包括根）是对一个属性的**测试**
  - 每个**分支**是测试的一个结果
  - 每个**叶节点**存放一个**类标签**
- 决策树通过对样本的属性**依次提问**来完成分类。
- **二叉树**：每个非叶节点恰好分成两支。**非二叉树**允许多于两支。

### 2.2 构建过程（自顶向下、递归划分）

1. 从一个包含**全部训练样本**的节点开始。
2. 用**属性选择度量**选出最能把样本分开的属性，按它的取值把数据划分成子集。
3. 如果某个子集里的样本**全部属于同一类**，这个节点就成为叶节点，标上该类。
4. 对每个子集递归重复，直到所有样本都被唯一分类，或者没有更多信息增益可拿。

**三种属性选择度量**：信息增益（ID3）、增益率（C4.5）、Gini 指数（CART）。

### 2.3 课件例子：COVID-19（直观理解）

| PID | Fever | Cough | Tiredness | COVID-19 |
|---|---|---|---|---|
| 1 | no | mild | no | − |
| 2 | yes | no | no | − |
| 3 | yes | mild | yes | + |
| 4 | mild | yes | no | + |
| 5 | mild | mild | yes | + |
| 6 | no | mild | yes | − |

三个候选属性按取值划分后的结果：

| 属性 | 分支 1 | 分支 2 | 分支 3 | 划分后的信息 | 增益 |
|---|---|---|---|---|---|
| Tiredness | no：− − + | yes：+ + − | | 0.918 | 0.082 |
| Cough | no：− | mild：+ + − − | yes：+ | 0.667 | 0.333 |
| **Fever** | no：− − ✓纯 | mild：+ + ✓纯 | yes：+ − | **0.333** | **0.667** |

- 根节点选 **Fever**：分出两个纯的分支。
- Fever = yes 的分支再用 **Tiredness** 划分：no → −，yes → +，两个分支都变纯。
- 熵 H 在 p = 0.5 时最大（1 bit），p = 0 或 1 时为 0。

---

## 3. 属性选择度量（必背公式）

设数据集 D 有 m 个类，$p_i = |C_{i,D}|/|D|$ 是 D 中样本属于第 i 类的概率。

### 3.1 信息增益 Information Gain（ID3，Quinlan 1986）

**D 的信息量（熵）**：

$$
\text{Info}(D) = -\sum_{i=1}^{m} p_i \log_2 p_i
$$

**用属性 A 把 D 分成 v 个子集 $D_1, \dots, D_v$ 后的信息量**：

$$
\text{Info}_A(D) = \sum_{j=1}^{v} \frac{|D_j|}{|D|} \times \text{Info}(D_j)
$$

**信息增益**：

$$
\text{Gain}(A) = \text{Info}(D) - \text{Info}_A(D)
$$

- 选 **Gain 最大**的属性。等价于选 $\text{Info}_A(D)$ **最小**的属性，因为 Info(D) 对所有属性都一样。
- ID3 的目标是让划分后的子集**不确定性（熵、不纯度）最小**。

### 3.2 增益率 Gain Ratio（C4.5，Quinlan 1993）

**问题**：信息增益**偏向取值多的属性**。极端例子是"患者 ID"，每个值只对应一个样本，每个子集都纯，增益最大，但这种划分完全没有泛化能力，会严重过拟合。

**解决**：用 **split information** 做归一化。

$$
\text{SplitInfo}_A(D) = -\sum_{j=1}^{v} \frac{|D_j|}{|D|} \log_2 \frac{|D_j|}{|D|}
$$

$$
\text{GainRatio}_A(D) = \frac{\text{Gain}(A)}{\text{SplitInfo}_A(D)}
$$

- 选**增益率最大**的属性。
- SplitInfo 只看各分支的**样本数比例**，跟类标签无关。分支越多、越均匀，SplitInfo 越大，对多值属性的惩罚就越重。

### 3.3 Gini 指数（CART，Breiman 1984）

$$
\text{Gini}(D) = 1 - \sum_{i=1}^{m} p_i^2
$$

**CART 只做二元划分 (binary split)**。把 D 分成 $D_1$、$D_2$：

$$
\text{Gini}_A(D) = \frac{|D_1|}{|D|}\,\text{Gini}(D_1) + \frac{|D_2|}{|D|}\,\text{Gini}(D_2)
$$

$$
\Delta\text{Gini}(A) = \text{Gini}(D) - \text{Gini}_A(D)
$$

- **离散属性**：在所有可能的二元划分里，选 **Gini 最小**的，也就是 Gini 下降最多的。
- **连续属性**：对每个可能的切分点，把数据分成 $A \le$ split-point 和 $A >$ split-point 两部分，选 Gini 最小的切分点。

| 算法 | 度量 | 选择 | 划分方式 |
|---|---|---|---|
| ID3 | Information Gain | 最大 | 多叉，每个取值一支 |
| C4.5 | Gain Ratio | 最大 | 多叉 |
| CART | Gini Index | 最小（下降最大） | **二叉** |

---

## 4. 例题 ⭐：课件 Flu 数据集（完整计算）

| PID | Fever | Cough | Sore Throat | Tiredness | Flu |
|---|---|---|---|---|---|
| 1 | no | yes | no | yes | − |
| 2 | no | yes | no | no | − |
| 3 | mild | yes | no | yes | + |
| 4 | yes | mild | no | yes | + |
| 5 | yes | no | yes | yes | + |
| 6 | yes | no | yes | no | − |
| 7 | mild | no | yes | no | + |
| 8 | no | mild | no | yes | − |
| 9 | no | no | yes | yes | + |
| 10 | yes | mild | yes | yes | + |
| 11 | no | mild | yes | no | + |
| 12 | mild | mild | no | no | + |
| 13 | mild | yes | yes | yes | + |
| 14 | yes | mild | no | no | − |

一共 9 个 +、5 个 −。

### 4.1 Info(D)

$$
\text{Info}(D) = -\frac{9}{14}\log_2\frac{9}{14} - \frac{5}{14}\log_2\frac{5}{14} = 0.940 \text{ bits}
$$

### 4.2 各属性的信息增益

**Fever**：no 有 5 个（2+, 3−），mild 有 4 个（4+, 0−），yes 有 5 个（3+, 2−）。

$$
\text{Info}_{Fever}(D) = \frac{5}{14}\Big(-\tfrac{2}{5}\log_2\tfrac{2}{5} - \tfrac{3}{5}\log_2\tfrac{3}{5}\Big) + \frac{4}{14}\Big(-\tfrac{4}{4}\log_2\tfrac{4}{4}\Big) + \frac{5}{14}\Big(-\tfrac{3}{5}\log_2\tfrac{3}{5} - \tfrac{2}{5}\log_2\tfrac{2}{5}\Big)
$$

$$
= \frac{5}{14}(0.971) + 0 + \frac{5}{14}(0.971) = 0.694 \text{ bits}
$$

$$
\text{Gain}(Fever) = 0.940 - 0.694 = 0.246 \text{ bits}
$$

**其余属性**（计算方法相同）：

| 属性 | 各分支（+, −） | $\text{Info}_A(D)$ | Gain |
|---|---|---|---|
| **Fever** | no(2,3)，mild(4,0)，yes(3,2) | 0.694 | **0.246** ✓ 最大 |
| Cough | no(3,1)，mild(4,2)，yes(2,2) | 0.911 | 0.029 |
| Sore Throat | no(3,4)，yes(6,1) | 0.788 | 0.151 |
| Tiredness | no(3,3)，yes(6,2) | 0.892 | 0.048 |

**结论**：根节点选 **Fever**。

### 4.3 Cough 的增益率

Cough 把 14 个样本分成 4（no）、6（mild）、4（yes）：

$$
\text{SplitInfo}_{Cough}(D) = -\frac{4}{14}\log_2\frac{4}{14} - \frac{6}{14}\log_2\frac{6}{14} - \frac{4}{14}\log_2\frac{4}{14} = 1.557 \text{ bits}
$$

$$
\text{GainRatio}_{Cough}(D) = \frac{0.029}{1.557} = 0.019
$$

> 补充（我按同样方法算的）：
> - Fever 的 SplitInfo = 1.577，GainRatio = 0.246 / 1.577 = 0.156
> - Sore Throat：0.151 / 1.000 = 0.151
> - Tiredness：0.048 / 0.985 = 0.049
>
> 用增益率选，根节点**仍然是 Fever**。

### 4.4 Gini

$$
\text{Gini}(D) = 1 - \Big(\frac{9}{14}\Big)^2 - \Big(\frac{5}{14}\Big)^2 = 0.459
$$

二元划分 $D_1$：Cough ∈ {no, mild}，10 个样本（7+, 3−）；$D_2$：Cough ∈ {yes}，4 个样本（2+, 2−）。

$$
\text{Gini}_{Cough}(D) = \frac{10}{14}\Big[1 - \Big(\tfrac{7}{10}\Big)^2 - \Big(\tfrac{3}{10}\Big)^2\Big] + \frac{4}{14}\Big[1 - \Big(\tfrac{2}{4}\Big)^2 - \Big(\tfrac{2}{4}\Big)^2\Big] = 0.443
$$

**课件的追问："按 Cough 划分能让 Gini 下降最多吗？"** **不能。**

所有二元划分的 Gini 我都算了一遍（补充）：

| 二元划分 | $\text{Gini}_A(D)$ | $\Delta$Gini |
|---|---|---|
| **Fever ∈ {mild} vs {no, yes}** | **0.357** | **0.102** ✓ 最大 |
| Sore Throat：no vs yes | 0.367 | 0.092 |
| Fever ∈ {no} vs {mild, yes} | 0.394 | 0.065 |
| Tiredness：no vs yes | 0.429 | 0.030 |
| Cough ∈ {no, mild} vs {yes} | 0.443 | 0.016 |

最好的是 Fever {mild} vs {no, yes}，因为 mild 的 4 个样本全是 +。

### 4.5 用 Fever 划分后（第二层）

| Fever = no（2+, 3−） | Fever = mild（4+, 0−） | Fever = yes（3+, 2−） |
|---|---|---|
| PID 1, 2, 8, 9, 11 | PID 3, 7, 12, 13 | PID 4, 5, 6, 10, 14 |
| 还要继续分 | **全是 +，成为叶节点** | 还要继续分 |

> 补充（课件只展示到划分后的子表，下面是我继续算的）：
> - **Fever = no** 子集：
>   - Sore Throat = yes → PID 9, 11 都是 +
>   - Sore Throat = no → PID 1, 2, 8 都是 −
>   - 划分后信息量为 0，增益最大（0.971）
> - **Fever = yes** 子集：
>   - Tiredness = yes → PID 4, 5, 10 都是 +
>   - Tiredness = no → PID 6, 14 都是 −
>   - 同样完全分开
>
> 最终决策树：
>
> ```
> Fever
> ├── mild → Flu +
> ├── no   → Sore Throat
> │          ├── yes → +
> │          └── no  → −
> └── yes  → Tiredness
>            ├── yes → +
>            └── no  → −
> ```

---

## 5. 例题 ⭐：复习课补充例题（老师现场讲的）

> 题目原表不在你发给我的文件里。下面每个分支的计数，是我根据录音里老师报的结果（0.689、0.811、1、0.459、0.667）反推出来的，跟她讲的完全吻合。

**题目**：8 个病人，属性有 Fever、Sore Throat、Fatigue，标签是 Flu（4 个 Yes、4 个 No）。要求：

1. 建一棵**两层**的决策树：level 0 选根节点，level 1 在子节点上需要时再分一次。
2. 算出 accuracy、precision、recall。
3. 用这棵树预测两个新样本。

### Level 0：选根节点

$$
\text{Info}(D) = -\frac{4}{8}\log_2\frac{4}{8} - \frac{4}{8}\log_2\frac{4}{8} = 1
$$

| 属性 | 各分支 | $\text{Info}_A(D)$ |
|---|---|---|
| **Fever** | yes：6 个（4 Flu, 2 No）；no：2 个（0 Flu, 2 No） | $\frac{6}{8}(0.918) + \frac{2}{8}(0) = $ **0.689** |
| Sore Throat | 两支各 4 个，比例都是 3:1 | 0.811 |
| Fatigue | 两支都是 1:1 | 1.000 |

Fever 的 $\text{Info}_A(D)$ 最小，增益最大（1 − 0.689 = 0.311），所以**根节点选 Fever**。

- **Fever = no**：2 个都是 No Flu，已经纯了，成为叶节点 **No Flu**。
- **Fever = yes**：4 Flu、2 No，还没分开。

**如果只有一层**：Fever = yes 按多数投票标为 Flu。

| | 预测 Flu | 预测 No |
|---|---|---|
| 实际 Flu | TP = 4 | FN = 0 |
| 实际 No | FP = 2 | TN = 2 |

$$
\text{Accuracy} = \frac{6}{8} = 75\%, \quad \text{Precision} = \frac{4}{6} = 66.7\%, \quad \text{Recall} = \frac{4}{4} = 100\%
$$

### Level 1：在 Fever = yes 的 6 个样本上再分

| 属性 | 各分支 | $\text{Info}_A$ |
|---|---|---|
| **Sore Throat** | yes：3 个，全是 Flu；no：3 个（1 Flu, 2 No） | $\frac{3}{6}(0) + \frac{3}{6}(0.918) = $ **0.459** |
| Fatigue | yes：4 个（2 Flu, 2 No）；no：2 个（2 Flu） | $\frac{4}{6}(1) + \frac{2}{6}(0) = 0.667$ |

选 **Sore Throat**。Sore Throat = no 的分支按多数投票标为 No Flu。

**两层的决策树**：

```
Fever
├── no  → No Flu
└── yes → Sore Throat
          ├── yes → Flu
          └── no  → No Flu   (3 个里有 1 个其实是 Flu，被分错)
```

| | 预测 Flu | 预测 No |
|---|---|---|
| 实际 Flu | TP = 3 | FN = 1 |
| 实际 No | FP = 0 | TN = 4 |

$$
\text{Accuracy} = \frac{7}{8} = 87.5\%, \quad \text{Precision} = \frac{3}{3} = 100\%, \quad \text{Recall} = \frac{3}{4} = 75\%
$$

### 老师强调的点：疾病预测更看重 recall

分两层后，precision 从 67% 升到 100%，但 recall 从 100% 降到 75%，**漏掉了一个真正的流感病人**。疾病诊断中漏诊的代价更大，我们不想漏掉任何一个需要治疗的病人，所以 **recall 比 precision 更重要**。

### 预测两个新样本

- **样本 1**：没发烧。走 Fever = no 分支，直接得 **No Flu**，不用再问别的。
- **样本 2**：发烧、喉咙不痛。走 Fever = yes → Sore Throat = no，得 **No Flu**。老师提醒，这个人其实可能是流感病人，这正是分类器的风险所在。

---

## 6. 剪枝、优点、随机森林

### 6.1 Tree Pruning

**问题**：训练数据里的**噪声或离群点**会让树长出不可靠的分支，导致**过拟合**。

| 方法 | 做法 |
|---|---|
| **Pre-pruning（预剪枝）** | 提前停止建树，用子集中**最多的类**作为叶节点标签 |
| **Post-pruning（后剪枝）** | 先长成完整的树，再把子树替换成叶节点，标签同样取子树中最多的类 |

### 6.2 决策树的优点

- 构建的计算代价低。
- 分类速度快，最坏复杂度是 $O(w)$，w 是树的最大深度。
- **容易解释**：树可以直接转成规则。
- 对噪声和冗余属性比较鲁棒。
- 可以避免过拟合（借助剪枝）。
- 不要求属性服从特定的概率分布。
- 准确率可以跟其他方法相当。

### 6.3 Random Forest（随机森林）

- 一种**集成分类器**，由一组**不相关的决策树**组成。
- 每棵树的构建用了两种随机性：
  - **Feature randomness**：每棵树只用随机挑选的一部分特征。
  - **Bagging（bootstrap aggregating）**：每棵树用训练集的一个**有放回抽样**样本来训练。
- 最终输出由所有树**多数投票**决定。
- 通常比单棵决策树更准确，能较好地处理缺失数据，并缓解过拟合。

---

## 7. 分类器性能评价（必背）

### 7.1 混淆矩阵

|  | 预测 Yes | 预测 No | 合计 |
|---|---|---|---|
| **实际 Yes** | TP | FN | P |
| **实际 No** | FP | TN | N |
| 合计 | P′ | N′ | P + N |

- **TP**：正样本被正确标为正
- **TN**：负样本被正确标为负
- **FP**：负样本被**错标为正**（误报）
- **FN**：正样本被**错标为负**（漏报）

### 7.2 指标公式

$$
\text{accuracy} = \frac{TP + TN}{P + N}, \qquad \text{error rate} = \frac{FP + FN}{P + N} = 1 - \text{accuracy}
$$

$$
\text{sensitivity} = \frac{TP}{P}, \qquad \text{specificity} = \frac{TN}{N}
$$

$$
\text{precision} = \frac{TP}{TP + FP} = \frac{TP}{P'}, \qquad \text{recall} = \frac{TP}{TP + FN} = \frac{TP}{P}
$$

$$
F = \frac{2 \times \text{precision} \times \text{recall}}{\text{precision} + \text{recall}}
$$

$$
\text{accuracy} = \text{sensitivity} \times \frac{P}{P+N} + \text{specificity} \times \frac{N}{P+N}
$$

**直观理解**：
- **Precision**：标为正的样本里，有多少是真的正。
- **Recall = sensitivity = TPR**：真正的正样本里，有多少被找出来了。
- **Specificity**：真正的负样本里，有多少被正确识别。

**ROC / AUC**：在不同的**阈值**下画出 TPR 对 FPR 的曲线，曲线下的面积（AUC）越大越好。

$$
\text{TPR} = \frac{TP}{TP + FN} = \frac{TP}{P}, \qquad \text{FPR} = \frac{FP}{FP + TN} = \frac{FP}{N}
$$

> **阈值的影响（24-S2 考过）**：把判为正的阈值**调高**，判为正的样本变少。于是 TP 和 FP 都减少或不变，precision 通常上升，recall（sensitivity）下降或不变，specificity 上升或不变。调低阈值的影响正好相反。

### 7.3 课件例子：Flu 混淆矩阵

|  | 预测 Yes | 预测 No | 合计 |
|---|---|---|---|
| **实际 Yes** | 100 | 200 | 300 |
| **实际 No** | 150 | 9550 | 9700 |
| 合计 | 250 | 9750 | 10000 |

$$
\text{sensitivity} = \text{recall} = \frac{100}{300} = 33.33\%, \qquad \text{specificity} = \frac{9550}{9700} = 98.45\%
$$

$$
\text{accuracy} = \frac{100 + 9550}{10000} = 96.50\%, \qquad \text{precision} = \frac{100}{250} = 40\%
$$

$$
F = \frac{2 \times 0.4 \times 0.3333}{0.4 + 0.3333} = 36.36\%
$$

**启示**：准确率有 96.5%，看起来很高，但 recall 只有 33%，三分之二的流感病人都被漏掉了。**类别不平衡**时（负样本占 97%），accuracy 会误导人，要看 precision、recall 和 F。

### 7.4 其他评价维度

| 维度 | 含义 |
|---|---|
| **Speed** | 构建和使用分类器的计算代价 |
| **Robustness** | 数据有噪声或缺失值时仍能正确预测的能力 |
| **Scalability** | 数据量很大时仍能高效构建分类器 |
| **Interpretability** | 分类器能提供多少理解和洞见 |

### 7.5 划分训练集和测试集的方法

| 方法 | 做法 |
|---|---|
| **Handout（hold-out）** | 随机分成两个独立的集合，通常 **2/3 训练、1/3 测试** |
| **k-fold Cross-Validation** | 随机分成 k 个大小相近、互不重叠的 fold。做 k 轮，第 i 轮用 $D_i$ 测试、其余 k−1 个 fold 训练 |
| **Leave-one-out** | k-fold 的特例，k = 样本数，每次只留**一个样本**测试 |

---

# Part B：KNN 与 SVM

## 8. 最近邻分类器（Nearest Neighbor / KNN）

### 8.1 原理

- **1-NN**：把测试样本标成**离它最近的训练样本**的类别。
- **k-NN**：为了对噪声更鲁棒、处理更复杂的问题，取**最近的 k 个训练样本**，按**多数投票**决定类别。
- 需要一个**相似度或距离度量**。
- **Lazy learner（懒惰学习）**：
  - 训练阶段几乎不做事
  - 但要**存储全部训练样本**及其标签
  - **分类时计算量大**：每个测试样本都要跟所有训练样本算距离
- 要决定的东西只有两个：**k 取多少**、**用什么距离**。

### 8.2 距离度量

**Minkowski 距离**（r 是参数）：

$$
d(\mathbf{x}, \mathbf{y}) = \Big(\sum_{k=1}^{n} |x_k - y_k|^r\Big)^{1/r}
$$

| r | 名称 | 公式 |
|---|---|---|
| 1 | **Manhattan / city block / taxicab / $L_1$ 范数** | $\sum_k |x_k - y_k|$ |
| 2 | **Euclidean / $L_2$ 范数** | $\sqrt{\sum_k (x_k - y_k)^2}$ |
| ∞ | **Supremum / $L_{\max}$ / $L_\infty$ 范数** | $\max_k |x_k - y_k|$，即各维差值中最大的那个 |

**课件小例子**：A = (1, 2)，B = (5, 3)。

$$
d_1 = |1-5| + |2-3| = 5, \qquad d_2 = \sqrt{4^2 + 1^2} = \sqrt{17} \approx 4.12, \qquad d_\infty = \max(4, 1) = 4
$$

**Metric（度量）的三个性质**（r ≥ 1 时 Minkowski 距离都满足）：

1. **Positivity**：$d(\mathbf{x},\mathbf{y}) \ge 0$；当且仅当 $\mathbf{x} = \mathbf{y}$ 时为 0
2. **Symmetry**：$d(\mathbf{x},\mathbf{y}) = d(\mathbf{y},\mathbf{x})$
3. **Triangle inequality**：$d(\mathbf{x},\mathbf{z}) \le d(\mathbf{x},\mathbf{y}) + d(\mathbf{y},\mathbf{z})$

三条都满足的才叫 metric，有些度量不满足其中一条或几条。

**Cosine similarity**（常用于文档相似度，文档表示成词频向量）：

$$
\cos(\mathbf{x}, \mathbf{y}) = \cos\theta = \frac{\mathbf{x} \cdot \mathbf{y}}{\|\mathbf{x}\|\,\|\mathbf{y}\|} = \frac{\sum_i x_i y_i}{\sqrt{\sum_i x_i^2}\,\sqrt{\sum_i y_i^2}}
$$

**Cosine distance** = 1 − cosine similarity。它只看**方向**，不看长度。

### 8.3 例题 Example 1 ⭐：1-NN 用三种距离

**题目**：10 个二维训练样本，分三类。测试样本 **s = (2, 2)**。

| 类别 | 样本坐标（从图上读，网格间隔 0.5） |
|---|---|
| ● circle | (0.5, 1.5)，(1.5, 0.5)，(3, 1) |
| ■ square | (3.5, 2)，(4, 2.5)，(4, 1.5) |
| ▲ triangle | (0.5, 3)，(1.5, 3.5)，(2.5, 4)，(3.5, 3.5) |

**每个样本到 s 的三种距离**：

| 样本 | 类别 | $L_1$ | $L_\infty$ | cosine distance |
|---|---|---|---|---|
| (0.5, 1.5) | ● | 1.5 + 0.5 = 2 | 1.5 | 0.106 |
| (1.5, 0.5) | ● | 0.5 + 1.5 = 2 | 1.5 | 0.106 |
| (3, 1) | ● | 1 + 1 = 2 | **1** ✓ | 0.106 |
| (3.5, 2) | ■ | 1.5 + 0 = **1.5** ✓ | 1.5 | 0.035 |
| (4, 2.5) | ■ | 2 + 0.5 = 2.5 | 2 | 0.026 |
| (4, 1.5) | ■ | 2 + 0.5 = 2.5 | 2 | 0.090 |
| (0.5, 3) | ▲ | 1.5 + 1 = 2.5 | 1.5 | 0.186 |
| (1.5, 3.5) | ▲ | 0.5 + 1.5 = 2 | 1.5 | 0.072 |
| (2.5, 4) | ▲ | 0.5 + 2 = 2.5 | 2 | 0.026 |
| (3.5, 3.5) | ▲ | 1.5 + 1.5 = 3 | 1.5 | **0** ✓ |

**(a) $L_1$ 范数**：最近邻是 t = (3.5, 2)。

$$
d(s, t) = |2 - 3.5| + |2 - 2| = 1.5 \;\Rightarrow\; s \text{ 是 } \textbf{square}
$$

**(b) $L_\infty$ 范数**：最近邻是 t = (3, 1)。

$$
d(s, t) = \max(|2-3|, |2-1|) = 1 \;\Rightarrow\; s \text{ 是 } \textbf{circle}
$$

**(c) Cosine distance**：最近邻是 t = (3.5, 3.5)，它跟 s 在**同一条射线 y = x 上**。

$$
d(s, t) = 1 - \frac{2 \times 3.5 + 2 \times 3.5}{\sqrt{2^2+2^2}\,\sqrt{3.5^2+3.5^2}} = 1 - \frac{2 \times 2 \times 3.5}{2\sqrt{2} \times 3.5\sqrt{2}} = 1 - 1 = 0 \;\Rightarrow\; s \text{ 是 } \textbf{triangle}
$$

> **启示**：**同一个测试点，换一种距离度量，1-NN 的结果可以完全不同。** 余弦距离只看方向：(3.5, 3.5) 虽然离 s 最远（$L_1$ = 3），但方向完全相同，所以余弦距离是 0。

> 补充：表中 cosine distance 这一列除了 (3.5, 3.5) 那行以外，都是我自己算的，课件只给了最近邻那一个。

### 8.4 KNN 中 k 的影响（24-S2 Q4(a)(iii) 考过）

> 课件没有展开，下面是标准结论，后半学期讲偏差方差时会再用到。

- **k 小**（例如 1-NN）：决策边界很复杂，对噪声敏感，**低偏差、高方差**，容易过拟合。
- **k 大**：决策边界平滑，**偏差增大、方差减小**。k 等于全部样本数时，任何测试点都被预测成多数类，严重欠拟合。
- 所以 **增大 k → bias ↑，variance ↓**。

---

## 9. 支持向量机（SVM）

### 9.1 最大间隔超平面

- 基本 SVM 是**二分类器**，用一个**超平面**把两类分开。超平面在 1 维是一个点，2 维是一条直线，3 维是一个平面。
- 能分开训练样本的超平面有很多，但它们在新样本上的表现不一样。
- 每个决策边界 $D_i$ 都对应一对平行的超平面 $d_{i1}$、$d_{i2}$，它们穿过两类中**离边界最近的样本**。两者之间的距离就是这个分类器的 **margin**。
- **SVM 选 margin 最大的超平面**作为决策边界，泛化能力最好。

### 9.2 线性决策边界

N 个训练样本 $(\mathbf{x}_i, y_i)$，类标签 $y_i \in \{-1, +1\}$。

**决策边界**：

$$
\mathbf{w} \cdot \mathbf{x} + b = 0
$$

**w 垂直于决策边界**。设 $\mathbf{x}_1$、$\mathbf{x}_2$ 都在边界上：

$$
\mathbf{w} \cdot \mathbf{x}_1 + b = 0, \quad \mathbf{w} \cdot \mathbf{x}_2 + b = 0 \;\Rightarrow\; \mathbf{w} \cdot (\mathbf{x}_2 - \mathbf{x}_1) = 0
$$

$\mathbf{x}_2 - \mathbf{x}_1$ 平行于边界，而它跟 w 的点积是 0，所以 w 垂直于边界。

**预测**：边界上方的点 $\mathbf{w}\cdot\mathbf{x}_a + b > 0$，下方的点 $\mathbf{w}\cdot\mathbf{x}_c + b < 0$。

$$
y = \begin{cases} +1, & \mathbf{w} \cdot \mathbf{z} + b > 0 \\ -1, & \mathbf{w} \cdot \mathbf{z} + b < 0 \end{cases}
\qquad\text{即}\qquad y = \text{sign}(\mathbf{w} \cdot \mathbf{z} + b)
$$

### 9.3 Margin 的推导

把 w 和 b 缩放，使两侧离边界最近的样本（**支持向量**）满足：

$$
\mathbf{w} \cdot \mathbf{x}_a + b = +1, \qquad \mathbf{w} \cdot \mathbf{x}_c + b = -1
$$

两式相减：

$$
\mathbf{w} \cdot (\mathbf{x}_a - \mathbf{x}_c) = 2 \;\Rightarrow\; \|\mathbf{w}\| \times d = 2 \;\Rightarrow\; d = \frac{2}{\|\mathbf{w}\|}
$$

**$\mathbf{x}_a$ 和 $\mathbf{x}_c$ 就是支持向量 (support vectors)**，它们正好落在 $\mathbf{w}\cdot\mathbf{x} + b = \pm 1$ 这两个超平面上。

### 9.4 线性 SVM 的优化问题（硬间隔，可分情况）

所有训练样本都要满足约束：

$$
\begin{cases} \mathbf{w} \cdot \mathbf{x}_i + b \ge +1 & \text{if } y_i = +1 \\ \mathbf{w} \cdot \mathbf{x}_i + b \le -1 & \text{if } y_i = -1 \end{cases}
\;\Longrightarrow\; y_i(\mathbf{w} \cdot \mathbf{x}_i + b) \ge 1, \quad i = 1, \dots, N
$$

同时要让 margin 最大：

$$
\max d = \frac{2}{\|\mathbf{w}\|} \;\Longleftrightarrow\; \min \frac{\|\mathbf{w}\|^2}{2}
$$

完整的优化问题：

$$
\min_{\mathbf{w}} \frac{\|\mathbf{w}\|^2}{2} \qquad \text{subject to} \quad y_i(\mathbf{w} \cdot \mathbf{x}_i + b) \ge 1, \quad i = 1, 2, \dots, N
$$

用**拉格朗日乘子法**（Lagrangian dual）求解。**w 和 b 的具体求法由 Prof Wen 在后半学期讲。**

**重要推论（往年常考）**：

- 决策边界**只由支持向量决定**。
- **删掉或移动非支持向量**（离边界远的点），边界**不变**（21-S1 考过）。
- **删掉一个支持向量**，边界**可能改变**，margin 通常变大。

### 9.5 不可分情况：软间隔（Soft Margin）

**问题**：加入新样本 P、N 后，原来的边界 $D_1$ 不再满足约束。

- 另一个边界 $D_2$ 的训练误差是 0，但 margin 小。
- $D_1$ 的 margin 大，但有训练误差。
- 课件问"哪个更好"：一般 margin 大的泛化更好。

**软间隔的做法**：在 margin 宽度和训练误差之间折中，**允许少量训练误差**。引入**松弛变量** $\xi_i > 0$：

$$
\begin{cases} \mathbf{w} \cdot \mathbf{x}_i + b \ge 1 - \xi_i & \text{if } y_i = +1 \\ \mathbf{w} \cdot \mathbf{x}_i + b \le -1 + \xi_i & \text{if } y_i = -1 \end{cases}
\;\Longrightarrow\; y_i(\mathbf{w} \cdot \mathbf{x}_i + b) \ge 1 - \xi_i
$$

优化问题变成：

$$
\min_{\mathbf{w}} \frac{\|\mathbf{w}\|^2}{2} + C\Big(\sum_{i=1}^{N} \xi_i\Big)^k \qquad \text{subject to} \quad y_i(\mathbf{w} \cdot \mathbf{x}_i + b) \ge 1 - \xi_i
$$

常见写法（取 k = 1）：

$$
\min \frac{1}{2}\|\mathbf{w}\|^2 + C\sum_{i=1}^{n} \xi_i
$$

| 部分 | 作用 |
|---|---|
| $\frac{1}{2}\|\mathbf{w}\|^2$ | 让 margin 尽量**大** |
| $C\sum \xi_i$（**惩罚项**） | 让落在 margin 内或分错一侧的点尽量**少、近** |

### 9.6 参数 C 的作用（必考概念）

| C | 行为 | 比喻 |
|---|---|---|
| **C 很大** → **硬间隔 (hard margin)** | 几乎只关心让 $\sum\xi_i = 0$，不允许分错；margin 可能很窄 | "margin 窄一点没关系，一个点都不许分错" |
| **C 很小** → **软间隔 (soft margin)** | 主要关心 margin 尽量宽，可以容忍少数分错的点 | "有几个点越界没关系，我要一条宽的、泛化好的路" |

> 补充（结合后半学期的偏差方差）：
> - **C 大**：更贴合训练数据，**低偏差、高方差**，容易过拟合。
> - **C 小**：更平滑，**高偏差、低方差**。
>
> 25-S2 Q3(b) 问"类别分得很开 vs 严重重叠"两种场景：分得很开时用硬间隔（大 C）即可；严重重叠时需要软间隔（较小的 C）。

测试阶段跟可分情况一样，用 $\text{sign}(\mathbf{w}\cdot\mathbf{x} + b)$ 预测。

### 9.7 多分类 SVM

基本 SVM 只能分两类。k 类问题有两种扩展方式：

| 方法 | 训练的分类器 | 分类器个数 | 判定 |
|---|---|---|---|
| **One against the rest（一对其余）** | SVM-i：第 i 类 vs 其他所有类 | **k** | 选**决策函数值最大**的那个 SVM 对应的类 |
| **One against one（一对一）** | 每两类之间训练一个 | $\dfrac{k(k-1)}{2}$ | **投票**，得票最多的类胜出 |

例：k = 4 时，一对其余需要 4 个分类器，一对一需要 4 × 3 / 2 = 6 个。

工具：LIBSVM。

---

## 10. 决策树 vs KNN（23-S1 Q3(b)(ii) 考过"两点区别"）

> 课件没有直接列出，下面是根据课件内容整理的对比，答题时写其中两三点即可。

| | **决策树** | **KNN** |
|---|---|---|
| 学习方式 | **Eager learner**：训练时就建立明确的模型（一棵树） | **Lazy learner**：几乎不训练，只把样本存起来 |
| 训练代价 | 需要训练，但计算代价不高 | 几乎为零 |
| 分类代价 | **快**，最坏 $O(w)$（w 为树深） | **慢**，要跟所有训练样本算距离 |
| 存储 | 只存这棵树 | 存**全部训练样本** |
| 可解释性 | **强**，可以转成 if-then 规则 | 弱，只能说"跟某几个样本像" |
| 决策边界 | 由平行于坐标轴的划分组成（轴平行的矩形区域） | 可以是任意复杂的形状（由样本分布决定） |
| 关键选择 | 属性选择度量（Gain / Gain Ratio / Gini）、剪枝 | k 的取值、距离度量（对特征的尺度敏感） |
| 适用属性 | 类别型、数值型都能直接用 | 需要能定义距离，通常是数值型 |

---

## 11. 考前速记 & 易错点

1. **熵的计算**：$\log_2$；$0 \cdot \log_2 0$ 记为 0；纯节点的熵是 0；两类各占一半时熵是 1。
2. **ID3 选根节点**：算每个属性的 $\text{Info}_A(D)$，**最小的那个**增益最大。写答案时要写出 Gain 的数值，并明确说"Gain 最大，所以选它"。
3. **Gain Ratio** = Gain / SplitInfo。SplitInfo 只看**分支大小的比例**，不看类标签。
4. **ID3 vs C4.5 哪个过拟合风险小（25-S2）**：**C4.5（增益率）**。ID3 的信息增益偏向取值多的属性，这类划分容易过拟合；增益率用 SplitInfo 惩罚了多值划分。
5. **Gini**：$1 - \sum p_i^2$。CART 只做**二元划分**；选 **Gini 最小**的划分（下降最多）。多值属性要试所有二分组合。
6. **连续属性**：试每个可能的切分点（通常是相邻两个取值的中点），选最好的。
7. **混淆矩阵**：
   - precision 的分母是"**预测**为正的"
   - recall 的分母是"**实际**为正的"
   - recall = sensitivity = TPR
   - 类别不平衡时 accuracy 会误导，例如 96.5% 准确率但 recall 只有 33%
8. **疾病诊断 / 抓欺诈**：更看重 **recall**，不想漏掉。**不想误报**的场景（例如垃圾邮件误删正常邮件）：更看重 **precision**。
9. **KNN**：
   - $L_1$ 求和
   - $L_2$ 平方和开根号
   - $L_\infty$ 取各维差值的**最大值**
   - cosine 只看方向
   - 换一种距离，结果可能不同
10. **SVM**：
    - margin $= 2/\|\mathbf{w}\|$
    - 约束 $y_i(\mathbf{w}\cdot\mathbf{x}_i + b) \ge 1$
    - 支持向量落在 $\mathbf{w}\cdot\mathbf{x} + b = \pm 1$ 上
    - **只有支持向量决定边界**
11. **软间隔**：
    - 约束是 $y_i(\mathbf{w}\cdot\mathbf{x}_i + b) \ge 1 - \xi_i$
    - 目标多了惩罚项 $C\sum\xi_i$
    - **C 大接近硬间隔（不容错、易过拟合），C 小是软间隔（容错、margin 宽）**
12. **多分类 SVM**：一对其余需要 k 个分类器；一对一需要 k(k−1)/2 个。
