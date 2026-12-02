# EE6483 Topic 2：状态空间搜索（Structures and Strategies for State Space Search）

> **考试定位**：7 份卷子里有 6 份的 Q1 是"状态空间表示 + 搜索"大题（约 10–15 分），只有 24-S2 例外：它没有状态表示题，但单独出了一道回溯题。
>
> | 卷子 | Topic 2 考了什么 | 对应本笔记 |
> |---|---|---|
> | 25-S2 | 三壶倒水 12/8/5：状态 + 操作符 + 路径（后接 best-first） | §4 Ex1 |
> | 25-S1 | 迷宫：搜索树 + **DFS 的 Open/Closed 表**（后接贪心 best-first） | §8、§10 |
> | 24-S2 | **回溯算法：写 SL / NSL / CS / DE**（字母序，10 分） | §6 Ex3 ⭐ |
> | 24-S1 | 汉诺塔（4 盘）：状态 + 操作符 + 搜索树 | §4 |
> | 23-S1 | 4 张卡片 swap：完整状态空间图（后接 best-first） | §2、§4 |
> | 22-S1 | 三壶 5/8/12：状态 + 操作符 + 树；**无向图 DFS + BFS 比较**（字母序） | §4 Ex1、§10 Ex4 ⭐ |
> | 21-S1 | 4 格双人游戏：完整状态空间树 + loop 状态处理（接 minimax） | §4（重复状态） |
>
> 固定考法：① 写**初始/目标状态**；② 列**操作符**；③ 画**搜索树**，或写 **DFS / BFS 的 Open、Closed 表**，或写**回溯表**。
> Ex3（回溯）和 Ex4（无向图 BFS vs DFS）都是原题型，务必自己动手做一遍。
> 本讲的 BFS 和 DFS 是 Topic 3（best-first、A\*）的基础，Open / Closed 表的写法要练熟。

---

## 1. Symbolic AI 与知识表示

AI 研究最基本的两个问题：

- **Knowledge Representation（知识表示）**：把知识用计算机能处理的语言表达出来。
- **Search（搜索）**：在问题状态空间里系统地探索，找到解。

**State Space Representation (SSR)**：定义系统可能处于的所有**状态 (states)**，以及状态之间按规则（动作 / 观察）发生的**转移 (transitions)**，然后在其中找到从起点到解的路径。

Symbolic AI 中的几个概念：

| 概念 | 含义 |
|---|---|
| Problem states | 初始知识及其推理结果，例如推理的中间步骤、棋盘的不同局面 |
| State space | 所有问题状态的集合 |
| Inference rules / Operators | 从已有状态（知识）推出新状态（知识）的规则 |

**三种知识表示方式**：

1. **Predicate calculus（谓词演算）**：形式化的符号逻辑语言，用来描述对象的属性和对象之间的关系。
2. **Graphs（图 / 树）**：例如 8-puzzle 的状态空间图。
3. **Artificial Neural Networks**：网络结构加权重，属于 numerical / sub-symbolic AI。

### 用搜索解题的一般流程

- **输入**：问题 P
- **预处理**：定义状态和状态空间；定义操作符 (operators)；定义起始状态和目标状态集合
- **处理**：运行搜索算法，找一条从起点到某个目标状态的路径

---

## 2. 状态空间的形式化定义（4-tuple）

$$
\text{State space} = [\,N,\; A,\; S,\; GD\,]
$$

| 符号 | 含义 |
|---|---|
| **N** | 节点（状态）集合，对应解题过程中的各个状态 |
| **A** | 弧（连接）集合，对应解题的步骤 |
| **S** | N 的非空子集，起始状态 |
| **GD** | N 的非空子集，目标状态。可以用两种方式描述：① 状态本身的**可测性质**（例如棋盘达到目标局面）；② 搜索路径的**性质**（例如路径最短，TSP 就是这种） |

**Solution path（解路径）**：从 S 中某个节点到 GD 中某个节点的一条路径。

### 课件中的状态空间例子

| 例子 | 状态 | 操作 / 说明 |
|---|---|---|
| **Tic-tac-toe** | 棋盘局面 | 落子；状态空间**无环**，是树 |
| **8-puzzle / 15-puzzle** | 棋盘局面 | "move blank"，即空格上、下、左、右移动；**可能有环**，是图 |
| **Farmer 过河**（农夫、狐狸、鸡、谷） | (L, R) 两岸物品 | 带一样东西过河，或独自划回 |
| **TSP 旅行商** | 部分路径 | 访问 N 个城市各一次再回到起点，可能的路线数是 $(N-1)!$，N 大时组合爆炸 |
| **汽车故障诊断** | 推理步骤 | 状态是推理的中间结论 |

#### 例：Farmer 过河（课件版本）

- 状态形式 (L, R)：L 是左岸物品，R 是右岸物品。C = Chicken，F = Fox，G = Grain，Fm = Farmer
- **Initial state**：( {C, F, G, Fm}, { } )
- **Goal state**：( { }, {C, F, G, Fm} )
- **非法状态**：例如 ( {F, C}, {Fm, G} )，农夫不在，狐狸会吃鸡。
- **第一步只能带鸡**：先带谷，剩下的狐狸会吃鸡；先带狐狸，剩下的鸡会吃谷。课件图里这两个分支被打了 ✗。
- 部分状态空间（课件图）：

```
[C,F,G,Fm] [ ]
 ├─ Take-Grain  → [C,F] [G,Fm]   ✗ 狐狸吃鸡
 ├─ Take-Fox    → [C,G] [F,Fm]   ✗ 鸡吃谷
 └─ Take-Chicken→ [F,G] [C,Fm]
                    └─ Row-Back → [F,G,Fm] [C]
                          ├─ Take-Grain → [F] [C,G,Fm] → …
                          └─ Take-Fox   → [G] [C,F,Fm] → …
```

---

## 3. 图论基础

### 3.1 Königsberg 七桥问题与 Euler 结论

- 问题：能否走一圈，每座桥**恰好经过一次**？
- 建模：陆地是节点，桥是弧。
- **节点的度 (degree)**：连接到该节点的弧数，分为奇度节点和偶度节点。
- **Euler 结论**：只有当图中**奇度节点恰好为 0 个或 2 个**时，这样的走法才可能存在。
  - 0 个奇度节点：可以从某点出发，回到同一点。
  - 2 个奇度节点：必须从一个奇度点出发，到另一个奇度点结束。
- Königsberg 的 4 个节点**全是奇度**（5, 3, 3, 3），所以不可能。
- **意义**：把问题表示成状态空间图后，可以用图论分析问题的结构和求解复杂度。

### 3.2 图的术语

| 术语 | 定义 |
|---|---|
| **Graph** | 节点集合加弧集合，弧连接一对节点 |
| **Undirected graph** | 弧都是双向的（没有方向） |
| **Directed graph** | 弧有方向，可以有 (Na, Nb) 而没有 (Nb, Na) |
| **Connected** | 两个状态之间存在一条路径 |
| **Rooted graph** | 有唯一的根节点 Ns，所有路径都从它出发 |
| **Tip / Leaf node** | 没有子节点的节点 |
| **Path** | 有序序列 [N1, …, Nn]，每对相邻节点 (Ni, Ni+1) 都是弧，路径**长度为 n − 1** |
| **Ancestor / Descendant** | 在路径上，一个状态是它后面（右边）所有状态的祖先，是它前面所有状态的后代 |
| **Cycle / Loop** | 路径中某个状态出现多于一次 |
| **Tree** | 任意两节点之间**只有唯一路径**；每个节点有唯一父节点；**无环** |
| **Parent / Child / Sibling** | 按家族关系命名，同一父节点的子节点互为 sibling |

### 3.3 状态空间法解题

- **节点**：部分解状态
- **弧**：解题步骤
- **Goal condition**：问题实例的解
- **状态空间搜索**：找一条从起始状态到目标状态的 solution path

---

## 4. 例题 Exercise 1：两壶倒水问题 ⭐（课件例题，22-S1、25-S2 考过 12/8/5 升三壶版本）

**题目**：有一个空的 4 升壶 J4、一个空的 3 升壶 J3、无限供水的水龙头和一个下水道。目标是让 J4 中**恰好有 2 升水**。状态表示为 (x, y)，分别是 J4 和 J3 中的水量。

(i) 写初始状态和目标状态；(ii) 列出全部操作符；(iii) 画出任意一个解的搜索图 / 树。

### (i) 初始和目标状态

- **Initial state**：(0, 0)
- **Goal state(s)**：(2, k)，k = 0, 1, 2, 3。只要求 J4 = 2，J3 不限，所以目标是一个**集合**。

### (ii) 操作符（共 6 个）

| 编号 | 操作 | 前提条件 | 结果 |
|---|---|---|---|
| 1 | Fill J4 from tap | x < 4 | (4, y) |
| 2 | Empty J4 into drain | x > 0 | (0, y) |
| 3 | Fill J3 from tap | y < 3 | (x, 3) |
| 4 | Empty J3 into drain | y > 0 | (x, 0) |
| 5 | Transfer J3's contents into J4 | y > 0, x < 4 | 见下式 |
| 6 | Transfer J4's contents into J3 | x > 0, y < 3 | 见下式 |

倒水操作（倒到目标壶满或源壶空为止）：

$$
\text{Op 5 (J3}\to\text{J4)}:\; (x,y) \;\rightarrow\; \big(\min(4,\;x+y),\;\; y-(\min(4,\,x+y)-x)\big)
$$

$$
\text{Op 6 (J4}\to\text{J3)}:\; (x,y) \;\rightarrow\; \big(x-(\min(3,\;x+y)-y),\;\; \min(3,\;x+y)\big)
$$

### (iii) 搜索树（课件答案）

边上的数字是操作符编号，标 ✗ 的是**重复状态**（已出现过，不再展开）：

```
(0,0)
 ├─1→ (4,0)
 │     ├─2→ (0,0) ✗
 │     ├─6→ (1,3)
 │     │     ├─5→ (4,0) ✗
 │     │     ├─4→ (1,0)
 │     │     │     └─6→ (0,1)
 │     │     │           └─1→ (4,1)
 │     │     │                 └─6→ (2,3)  ★ Goal
 │     │     └─2→ (0,3) ✗
 │     └─3→ (4,3)
 └─3→ (0,3)
       ├─4→ (0,0) ✗
       ├─5→ (3,0)
       └─1→ (4,3) ✗
```

**解路径 1**（课件，6 步）：

$$
(0,0)\xrightarrow{1}(4,0)\xrightarrow{6}(1,3)\xrightarrow{4}(1,0)\xrightarrow{6}(0,1)\xrightarrow{1}(4,1)\xrightarrow{6}(2,3)
$$

逐步验证：
- (4,0) 往 J3 倒满 3 升，J4 剩 1 → (1,3)
- 倒空 J3 → (1,0)
- J4 的 1 升倒入 J3 → (0,1)
- 灌满 J4 → (4,1)
- J4 往 J3 倒，J3 还能装 2 升，J4 剩 4 − 2 = 2 → **(2,3)** ✓

**解路径 2**（从 (0,3) 分支出发，也是 6 步）：

$$
(0,0)\xrightarrow{3}(0,3)\xrightarrow{5}(3,0)\xrightarrow{3}(3,3)\xrightarrow{5}(4,2)\xrightarrow{2}(0,2)\xrightarrow{5}(2,0)
$$

> **答题要点**：边上必须标操作符；重复状态要标出来并停止展开（loop elimination）；目标状态要圈出来。

---

## 5. 搜索策略

### 5.1 评价搜索策略的四个维度

| 维度 | 问题 |
|---|---|
| **Completeness（完备性）** | 只要解存在，是否一定能找到？ |
| **Time complexity** | 生成或展开的节点数 |
| **Space complexity** | 内存中同时保存的最大节点数 |
| **Optimality（最优性）** | 是否一定找到代价最小的解？ |

复杂度用以下量来表示：

- **b**：最大分支因子 (branching factor)
- **d**：最优解所在的深度
- **m**：状态空间的最大深度，可能是 ∞

- **Uninformed search = blind search（盲目搜索）**：本讲的 backtracking、BFS、DFS、DFS-ID
- **Informed search = heuristic search（启发式搜索）**：Topic 3 的 best-first、A\*

**No-Free-Lunch Theorem**：没有一种搜索算法对所有问题都是最好的，要根据问题选策略。

### 5.2 Data-driven vs Goal-driven

| | **Data-driven（数据驱动）** | **Goal-driven（目标驱动）** |
|---|---|---|
| 别名 | **Forward chaining**（正向推理） | **Backward chaining**（反向推理） |
| 起点 | 问题给定的事实加合法规则 | 目标 |
| 过程 | 把规则作用于事实产生新事实，直到生成一条通往目标的路径 | 看哪些事实能导出目标，把它们作为子目标，不断反推，直到回到已知事实 |
| 输出 | 从数据到目标的路径 | 同样的路径，但是**倒着找到的** |

**相同点**：搜索的是同一个状态空间。
**不同点**：搜索的顺序和实际搜索的状态数可能不同。
**怎么选**：看问题本身的性质，也可以两种结合（hybrid）。

**课件例子：John 是否是 Thomas Jefferson 的后代？**（约 250 年前，大约 10 代）

- 从 John 往上找祖先（data-driven）：每人有 2 个父母，需要搜索 $2^{10}$ 个祖先。
- 从 Jefferson 往下找后代（goal-driven）：设平均每人有 N 个孩子，需要搜索 $N^{10}$ 个后代。**N > 2 时更费事**。
- 但如果 Jefferson 的后代都已知、而 John 的祖先所知甚少，就只能从 Jefferson 往下找。

**选择依据**（课件 Ex2 key points）：

1. **Branching factor**：往哪个方向分支少，就往哪个方向搜。
2. 是否有实际可行、定义清楚的方法，从当前状态生成**后继 (successor)** 或**前驱 (predecessor)** 状态。

> **补充（Luger 教材的一般准则，课件没有列出）**
> - 适合 **goal-driven**：目标或假设在题中给出、或容易表述；正向推理时规则匹配太多、分支因子大；数据不是一开始就有，需要在求解过程中获取。
> - 适合 **data-driven**：所有或大部分数据一开始就给定；可能的目标非常多，但用已知事实的方式很少；目标难以表述。

### 例题 Exercise 2 ⭐：Data-driven 还是 Goal-driven？

**(i) 下围棋的程序 → Data-driven**

- 围棋的分支因子 B ≈ 250，深度约 150–200，搜索空间大约是 $250^{150}$。
- 获胜局面（目标）数量极多、无法一一列举，没法从目标往回推。
- 只能从当前棋局（数据）出发，按规则生成合法着法往前搜。

**(ii) 医疗诊断程序 → Goal-driven**

- 可以从候选诊断（假设 / 目标）出发，利用医学知识反推需要哪些症状或检查结果来确认或排除。
- 这样做能缩小分支：只去获取和当前假设相关的数据。从全部症状正向推理，分支会很多。
- 数据（检查结果）往往需要在诊断过程中逐步获取。

---

## 6. Backtracking（回溯搜索）

### 6.1 四个列表的含义（必须记牢）

| 符号 | 全称 | 含义 |
|---|---|---|
| **CS** | Current State | 当前考察的状态，**总是 SL 最近加入的那个状态**（解路径的"前沿"） |
| **SL** | State List | **当前路径**上的状态。找到目标时，SL 就是解路径（逆序） |
| **NSL** | New State List | **待处理**的状态，即子节点还没有生成的节点（unprocessed），起栈的作用 |
| **DE** | Dead Ends | 子孙中确定不含目标的状态，再遇到就直接排除 |

**核心思想**：

1. 用 NSL 保存未处理的状态，可以回溯到其中任何一个。
2. 用 DE 记录"坏"状态，避免重复尝试。
3. 用 SL 记录当前路径，找到目标就返回它。
4. 生成新状态时**检查它是否已在 DE、SL、NSL 中**，以防止死循环。

### 6.2 算法（课件伪代码）

```
function backtrack;
begin
  SL := [Start]; NSL := [Start]; DE := [ ]; CS := Start;      % initialize
  while NSL ≠ [ ] do                                         % 还有状态待尝试
  begin
    if CS = goal then return SL;                              % 成功，返回路径
    if CS has no children (excluding nodes already on DE, SL, NSL)
    then begin                                                % —— 回溯 ——
      while SL is not empty and CS = the first element of SL do
      begin
        add CS to DE;                                         % 记为死路
        remove first element from SL;                         % 回退
        remove first element from NSL;
        CS := first element of NSL;
      end
      add CS to SL;
    end
    else begin                                                % —— 扩展 ——
      place children of CS (except nodes already on DE, SL, or NSL) on NSL;
      CS := first element of NSL;
      add CS to SL
    end
  end;
  return FAIL;
end.
```

**手算口诀**：

- **CS 有新子节点**：子节点**按顺序加到 NSL 左端**（LIFO 栈）；CS 设为 NSL 第一个；把 CS 加到 SL 左端。
- **CS 没有新子节点**：CS 进 DE；从 SL 和 NSL 左端各删掉 CS；CS 设为 NSL 新的第一个。**如果新的 CS 又等于 SL 第一个**（它的子节点都处理完了），就重复这个回溯过程。最后把 CS 加到 SL。
- 回溯法本质上就是 **DFS**。

### 6.3 课件例子：Fig 3.12（G 为目标）

**图（有向边）**：A→B, A→C, A→D；B→E, B→F；E→H, E→I；F→J；C→F, C→G；D 没有子节点。

| 迭代 | CS | SL | NSL | DE | 说明 |
|---|---|---|---|---|---|
| 0 | A | [A] | [A] | [ ] | 初始化 |
| 1 | B | [B A] | [B C D A] | [ ] | A 的子节点 B,C,D 入 NSL |
| 2 | E | [E B A] | [E F B C D A] | [ ] | B 的子节点 E,F |
| 3 | H | [H E B A] | [H I E F B C D A] | [ ] | E 的子节点 H,I |
| 4 | I | [I E B A] | [I E F B C D A] | [H] | H 无子节点，进 DE，CS = I |
| — | E | [E B A] | [E F B C D A] | [I H] | I 无子节点，进 DE；CS = E 是 SL 首个，继续回溯 |
| 5 | F | [F B A] | [F B C D A] | [E I H] | E 进 DE，CS = F |
| 6 | J | [J F B A] | [J F B C D A] | [E I H] | F 的子节点 J |
| — | F | [F B A] | [F B C D A] | [J E I H] | J 无子节点，进 DE |
| — | B | [B A] | [B C D A] | [F J E I H] | F 没有新子节点，进 DE |
| 7 | C | [C A] | [C D A] | [B F J E I H] | B 进 DE，CS = C |
| 8 | G | [G C A] | [G C D A] | [B F J E I H] | C 的子节点：F 已在 DE，所以只加 G |

CS = G 是目标，**返回 SL = [G C A]**，解路径 **A → C → G**。

### 6.4 例题 Exercise 3 ⭐：手算回溯（假设图中没有目标）

> 24-S2 Q1(b) 就是这种题：从 A 出发，按字母序访问子节点，记录 SL、NSL、CS、DE。

**图（有向边）**：

- A→B, A→C, A→D
- B→E, B→F, B→G
- C→G
- D→H, D→I
- E→J, E→K, E→L
- F→L, F→A
- G→M, G→N, G→H
- H→O, H→P, H→A
- I→P, I→R
- J, K, L, M, N, O, P, R 都是叶子

**初始化**：SL = [A]；NSL = [A]；DE = [ ]；CS = A

| Loop | CS | SL | NSL | DE | 说明 |
|---|---|---|---|---|---|
| 0 | A | [A] | [A] | [ ] | |
| 1 | B | [B,A] | [**B,C,D**,A] | [ ] | A 的子节点入 NSL |
| 2 | E | [E,B,A] | [**E,F,G**,B,C,D,A] | [ ] | B 的子节点 |
| 3 | J | [J,E,B,A] | [**J,K,L**,E,F,G,B,C,D,A] | [ ] | E 的子节点 |
| 4 | K | [K,E,B,A] | [K,L,E,F,G,B,C,D,A] | [J] | J 无子节点，进 DE |
| 5 | L | [L,E,B,A] | [L,E,F,G,B,C,D,A] | [K,J] | K 进 DE |
| 6 | F | [F,B,A] | [F,G,B,C,D,A] | [E,L,K,J] | L 进 DE；CS = E 是 SL 首个，**E 也进 DE** |
| 7 | G | [G,B,A] | [G,B,C,D,A] | [F,E,L,K,J] | F 的子节点 L（在 DE）和 A（在 SL）都排除，F 进 DE |
| 8 | M | [M,G,B,A] | [**M,N,H**,G,B,C,D,A] | [F,E,L,K,J] | G 的子节点 |
| 9 | N | [N,G,B,A] | [N,H,G,B,C,D,A] | [M,F,E,L,K,J] | M 进 DE |
| 10 | H | [H,G,B,A] | [H,G,B,C,D,A] | [N,M,F,E,L,K,J] | N 进 DE |
| 11 | O | [O,H,G,B,A] | [**O,P**,H,G,B,C,D,A] | [N,M,F,E,L,K,J] | H 的子节点 O,P（A 在 SL，排除） |
| 12 | P | [P,H,G,B,A] | [P,H,G,B,C,D,A] | [O,N,M,F,E,L,K,J] | O 进 DE |
| 13 | C | [C,A] | [C,D,A] | [B,G,H,P,O,N,M,F,E,L,K,J] | P 进 DE，**连续回溯 H、G、B** 都进 DE |
| 14 | D | [D,A] | [D,A] | [C,B,G,H,P,…] | C 的子节点 G 在 DE，C 进 DE |
| 15 | I | [I,D,A] | [**I**,D,A] | [C,B,G,H,P,…] | D 的子节点 H 在 DE，只加 I |
| 16 | R | [R,I,D,A] | [**R**,I,D,A] | [C,B,G,H,P,…] | I 的子节点 P 在 DE，只加 R |
| 17 | – | [ ] | [ ] | [A,D,I,R,C,B,G,H,P,O,N,M,F,E,L,K,J] | R、I、D、A 依次进 DE，NSL 为空，**返回 FAIL** |

> **关键步骤**：Loop 6 和 Loop 13 是"连续回溯"。一个节点进 DE 后，如果新的 CS 恰好是 SL 第一个元素，说明它的子节点都试完了，它也要进 DE，一直退到有未试兄弟节点的地方。

---

## 7. Breadth-First Search（BFS，广度优先）

### 7.1 思想与实现

- **逐层 (level-by-level)** 探索：当前层的状态全部探索完，才进入下一层。
- 两个列表：
  - **open**：已生成、但子节点还没考察的状态
  - **closed**：已经考察过的状态
- **open 是队列 (FIFO)**：从**左端取**，子节点加到**右端**。
- closed：新考察的节点加到左端（课件写法）。

### 7.2 算法（课件伪代码）

```
procedure breadth_first_search;
begin
  open := [Start]; closed := [ ];                       % initialize
  while open ≠ [ ] do
  begin
    remove leftmost state from open, call it X;
    if X is a goal then return(success)
    else begin
      generate children of X;
      put X on closed;
      eliminate children of X on open or closed;       % loop check
      put remaining children on right end of open      % queue
    end
  end
  return(failure)
end.
```

### 7.3 课件例子：Fig 3.13（U 为目标）

**图（有向树状图）**：

- A→B, A→C, A→D
- B→E, B→F；C→G, C→H；D→I, D→J
- E→K, E→L；F→L, F→M；G→N；H→O, H→P；I→P, I→Q；J→R
- K→S；L→T；P→U

| 步 | open | closed |
|---|---|---|
| 1 | [A] | [ ] |
| 2 | [B,C,D] | [A] |
| 3 | [C,D,E,F] | [B,A] |
| 4 | [D,E,F,G,H] | [C,B,A] |
| 5 | [E,F,G,H,I,J] | [D,C,B,A] |
| 6 | [F,G,H,I,J,K,L] | [E,D,C,B,A] |
| 7 | [G,H,I,J,K,L,M]（L 已在 open，只加 M） | [F,E,D,C,B,A] |
| 8 | [H,I,J,K,L,M,N] | [G,F,E,D,C,B,A] |
| 9 | 依此类推，直到找到 U 或 open = [ ] | |

BFS 访问顺序：**A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T, U**

---

## 8. Depth-First Search（DFS，深度优先）

### 8.1 思想与实现

- 考察一个状态时，先考察它的**所有子孙**，再考察它的兄弟节点。
- **open 是栈 (LIFO)**：从**左端取**，子节点**按顺序**加到**左端**。
- open 相当于回溯中的 NSL；closed 相当于回溯中 **DE ∪ SL**。
- 前面的回溯算法也实现了 DFS。

### 8.2 算法（课件伪代码）

```
procedure depth_first_search;
begin
  open := [Start]; closed := [ ];
  while open ≠ [ ] do
  begin
    remove leftmost state from open, call it X;
    if X is a goal then return(success)
    else begin
      generate children of X;
      put X on closed;
      eliminate children of X on open or closed;
      put other children, in order, on left end of open   % stack
    end
  end;
  return(failure)
end.
```

> ⚠️ 和 BFS **唯一的区别**：子节点放到 open 的**左端**（BFS 放右端）。
> ⚠️ 按课件算法，**已在 open 里的子节点会被直接排除**，不会挪到最前面。做图（有环或有共享节点）上的 DFS 时要注意这一点。

### 8.3 课件例子：Fig 3.13 的 DFS

| 步 | open | closed |
|---|---|---|
| 1 | [A] | [ ] |
| 2 | [B,C,D] | [A] |
| 3 | [E,F,C,D] | [B,A] |
| 4 | [K,L,F,C,D] | [E,B,A] |
| 5 | [S,L,F,C,D] | [K,E,B,A] |
| 6 | [L,F,C,D] | [S,K,E,B,A] |
| 7 | [T,F,C,D] | [L,S,K,E,B,A] |
| 8 | [F,C,D] | [T,L,S,K,E,B,A] |
| 9 | [M,C,D]（L 已在 closed，只加 M） | [F,T,L,S,K,E,B,A] |
| 10 | [C,D] | [M,F,T,L,S,K,E,B,A] |

DFS 访问顺序：**A, B, E, K, S, L, T, F, M, C, G, N, H, O, P, U, D, I, Q, J, R**

---

## 9. BFS vs DFS vs DFS-ID

### 9.1 对比

| | **BFS** | **DFS** |
|---|---|---|
| open 结构 | 队列 FIFO（右进左出） | 栈 LIFO（左进左出） |
| **优点** | **一定找到最短路径**；不会陷入死胡同 (blind alley) | **省内存**：只存当前路径上节点的兄弟 |
| **缺点** | 分支因子大时组合爆炸，空间不够 | 可能"迷失"在很深的分支，错过更短路径，甚至陷入无限长路径 |
| 空间复杂度（第 n 层） | $B^n$（指数） | $B \times n$（线性） |

$$
\text{BFS space} \sim B^{\,n} \qquad\qquad \text{DFS space} \sim B \times n
$$

（B 为平均分支因子，n 为深度）

课件还有一个 **8-puzzle 的 BFS vs DFS 对比**（目标局面 1 2 3 / 8 ▢ 4 / 7 6 5）：BFS 一层一层展开；DFS 先沿最左分支一路深入，再回溯到别的分支。图中节点编号就是展开顺序，说明同一个问题用两种策略，展开节点的顺序和数量都不同。

### 9.2 Depth-First Search with Iterative Deepening（DFS-ID / IDS）

- 先做**深度限制为 1** 的 DFS；没找到目标就把深度限制**加 1** 再做一遍；如此类推。
- 每一轮都是一次**完整的 DFS**（直到当前深度限制），**轮与轮之间不保留任何信息**，所以浅层节点会被重复访问。
- **优点（兼得两者）**：
  - 按层推进，**保证找到最短路径**（BFS 的优点）
  - 每轮都是 DFS，空间是 $B \times n$（DFS 的优点）

### 9.3 Topic 2 小结（课件）

- Backtracking：CS、SL、NSL、DE，本质是 DFS
- BFS：FIFO 队列，找到最短路径，空间 $B^n$
- DFS：LIFO 栈，可能走入死胡同，空间 $B \times n$
- DFS-ID：逐步加深的深度限制

---

## 10. 例题 Exercise 4 ⭐：BFS 和 DFS 在图上的比较

> 22-S1 Q1(b) 是同一题型：无向图、从 D 出发找 A、字母序，写出每一步的 Open/Closed 表，并比较哪种搜索考察的节点更少。

**题目**：从节点 A 开始，分别做 BFS 和 DFS。节点按**字母顺序**访问（例如 B 在 C 前）。哪种搜索找到目标 **G** 时考察的节点更少？

**图（无向边）**：

- A–B, A–C
- B–D, B–F, B–H
- C–E, C–F, C–I
- D–H
- E–I
- H–K, H–L
- I–L, I–G
- L–G

### (a) BFS（open 右端加入）

| Index | X（取出） | Open | Closed |
|---|---|---|---|
| 0 | | A | [ ] |
| 1 | A | B C | A |
| 2 | B | C D F H | B A |
| 3 | C | D F H E I（F 已在 open，排除） | C B A |
| 4 | D | F H E I（B 在 closed，H 在 open） | D C B A |
| 5 | F | H E I | F D C B A |
| 6 | H | E I K L | H F D C B A |
| 7 | E | I K L | E H F D C B A |
| 8 | I | K L G | I E H F D C B A |
| 9 | K | L G | K I E H F D C B A |
| 10 | L | G | L K I E H F D C B A |
| 11 | G | **G 是目标，成功** | |

BFS 考察顺序：A, B, C, D, F, H, E, I, K, L, G，**共 11 个节点**。

### (b) DFS（open 左端加入）

| Index | X（取出） | Open | Closed |
|---|---|---|---|
| 0 | | A | [ ] |
| 1 | A | B C | A |
| 2 | B | D F H C | B A |
| 3 | D | F H C（H 已在 open，排除） | D B A |
| 4 | F | H C（C 已在 open，排除） | F D B A |
| 5 | H | K L C | H F D B A |
| 6 | K | L C | K H F D B A |
| 7 | L | G I C | L K H F D B A |
| 8 | G | **G 是目标，成功** | |

DFS 考察顺序：A, B, D, F, H, K, L, G，**共 8 个节点**。

**结论**：这张图里 DFS 沿 A→B→H→L 很快深入到目标附近，**DFS 考察的节点更少（8 个对 11 个）**。BFS 要先把第 1、2 层全部考察完，才到达第 4 层的 G。

---

## 11. 补充练习 extra Exercise 1（含答案）

### Q2 ⭐ 过河问题（人、狐狸、鹅、豆子）

**题目**：人带着狐狸、鹅和一袋豆子过河，船每次只能载人自己，或人加一样东西。没人看着时，狐狸吃鹅，鹅吃豆子。状态记作 (L, R)，L 是左岸物品，R 是右岸物品。**从右岸出发**。物品：Man (M)、Goose (G)、Fox (F)、Peas (P)。

**(i) 初始和目标状态**

- **Initial**：( { }, {M, F, G, P} )
- **Goal**：( {M, F, G, P}, { } )

**(ii) 操作符**

1. Take F（人带狐狸过河）
2. Take G（人带鹅过河）
3. Take P（人带豆子过河）
4. Leave alone（人独自过河）

约束：操作后，人不在的那一岸不能出现 {F, G} 或 {G, P} 共存。

**(iii) 两个可行解**（边上是操作符编号）

解 1：

$$
(\{\},\{M,F,G,P\}) \xrightarrow{2} (\{M,G\},\{F,P\}) \xrightarrow{4} (\{G\},\{M,F,P\}) \xrightarrow{3} (\{M,P,G\},\{F\})
$$

$$
\xrightarrow{2} (\{P\},\{M,G,F\}) \xrightarrow{1} (\{P,F,M\},\{G\}) \xrightarrow{4} (\{P,F\},\{M,G\}) \xrightarrow{2} (\{M,F,G,P\},\{\})
$$

解 2：第 3 步改为带狐狸，后面带豆子

$$
(\{\},\{M,F,G,P\}) \xrightarrow{2} (\{M,G\},\{F,P\}) \xrightarrow{4} (\{G\},\{M,F,P\}) \xrightarrow{1} (\{M,F,G\},\{P\})
$$

$$
\xrightarrow{2} (\{F\},\{M,G,P\}) \xrightarrow{3} (\{P,F,M\},\{G\}) \xrightarrow{4} (\{P,F\},\{M,G\}) \xrightarrow{2} (\{M,F,G,P\},\{\})
$$

**思路**：鹅和另外两样都冲突，所以第一步必须带鹅；第 4 步要把鹅带回来，避免它和狐狸或豆子单独留在一起。

### Q3 ⭐ DFS / BFS / IDS（起点 A，目标 I）

**图（树，子节点按图中从左到右的顺序）**：

- A→E, A→B, A→J（注意顺序是 E, B, J，不是字母序）
- E→F, E→G；B→C, B→D；J→K, J→L
- G→H, G→I；K→M, K→N

**(i) DFS**

| 步 | X | Open | Closed |
|---|---|---|---|
| 0 | | [A] | [ ] |
| 1 | A | [E,B,J] | [A] |
| 2 | E | [F,G,B,J] | [E,A] |
| 3 | F | [G,B,J] | [F,E,A] |
| 4 | G | [H,I,B,J] | [G,F,E,A] |
| 5 | H | [I,B,J] | [H,G,F,E,A] |
| 6 | I | **目标，成功** | |

DFS 顺序：**A, E, F, G, H, I**

**(ii) BFS**

| 步 | X | Open | Closed |
|---|---|---|---|
| 0 | | [A] | [ ] |
| 1 | A | [E,B,J] | [A] |
| 2 | E | [B,J,F,G] | [E,A] |
| 3 | B | [J,F,G,C,D] | [B,E,A] |
| 4 | J | [F,G,C,D,K,L] | [J,B,E,A] |
| 5 | F | [G,C,D,K,L] | [F,J,B,E,A] |
| 6 | G | [C,D,K,L,H,I] | [G,F,J,B,E,A] |
| 7 | C | [D,K,L,H,I] | [C,G,F,…] |
| 8 | D | [K,L,H,I] | [D,C,G,…] |
| 9 | K | [L,H,I,M,N] | [K,D,C,…] |
| 10 | L | [H,I,M,N] | [L,K,D,…] |
| 11 | H | [I,M,N] | [H,L,K,…] |
| 12 | I | **目标，成功** | |

BFS 顺序：**A, E, B, J, F, G, C, D, K, L, H, I**

**(iii) IDS（从深度限制 1 开始，根的深度为 0）**

| 深度限制 | 本轮考察顺序 | 结果 |
|---|---|---|
| 1 | A, E, B, J | 没找到，限制加 1 |
| 2 | A, E, F, G, B, C, D, J, K, L | 没找到，限制加 1 |
| 3 | A, E, F, G, H, I | **找到 I** |

每轮都从 A 重新开始做 DFS（open 用栈），只是深度达到限制的节点不再展开。例如深度限制为 1 的那一轮：

| 步 | X | Open | Closed |
|---|---|---|---|
| 0 | | [A] | [ ] |
| 1 | A | [E,B,J] | [A] |
| 2 | E（深度 1，不展开） | [B,J] | [E,A] |
| 3 | B | [J] | [B,E,A] |
| 4 | J | [ ] | [J,B,E,A] |

### Q1（Topic 1 内容）：下列应用是否属于 AI？

| 应用 | 是否 AI | 理由 |
|---|---|---|
| 手机指纹解锁 | 否 | 生物特征系统，只是存储和匹配 |
| 语音翻译 | 很可能是 | NLP 系统，需要理解和生成语言 |
| 条形码扫描 | 否 | 信号处理 |
| 只按关键词的搜索引擎 | 否 | 信息检索 / 数据库查询 |
| 根据路况自适应的 GPS 导航 | 很可能是 | 实时感知并决策，有一定智能 |

---

## 12. 考前速记 & 易错点

1. **状态表示题三件套**：初始状态、目标状态（可能是一个**集合**，例如 (2, k)）、操作符列表。操作符最好写上**前提条件**。
2. **画搜索树**：边上标操作符编号；**重复状态标出来、不再展开**；目标状态要圈出。
3. **Open / Closed 表**：
   - BFS：取 open 最左，子节点加到**右端**
   - DFS：取 open 最左，子节点**按顺序**加到**左端**
   - 两者都要排除已在 open 或 closed 中的子节点
   - closed：新节点加到左端（课件写法）
   - **按题目给的顺序**生成子节点，可能是字母序（22-S1、24-S2），也可能是题中指定的方向顺序（例如 25-S1 迷宫题的"上、右、下、左"）
4. **回溯表**：4 列 CS、SL、NSL、DE。最容易错的是**连续回溯**：父节点的子节点都试完后，父节点也要进 DE。
5. **找到目标的时机**：节点从 open 中**取出时**才检查是否为目标，不是生成时。
6. **比较题**："哪种搜索考察的节点更少"，数从 open 取出的节点个数（含目标），并解释原因：目标在深层且在左侧分支时 DFS 有利，目标在浅层时 BFS 有利。
7. **概念题**：BFS 最短路径但空间 $B^n$；DFS 省内存（$B \times n$）但可能迷失；IDS 兼得两者。Data-driven = forward chaining；goal-driven = backward chaining。
