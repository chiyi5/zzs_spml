# EE6405 Week 11 — Agentic AI（智能体 AI）详细复习资料

> **课程**：EE6405 Natural Language Processing  
> **讲义**：*Week 11 – Agentic AI*（60 页，Prof. Simon Liu）  
> **复习方式**：按 PPT 的六部分组织；侧重概念、原理、比较与应用，保留用于理解的关键公式。  
> **联系前一讲**：Week 10 的 RAG 解决“如何检索证据并生成回答”；Week 11 进一步讨论“如何调用工具采取行动，以及如何确保可靠、安全和得到授权”。

## 0. 整体框架（P2–6）

本周以一个模拟的充电器购物任务贯穿六个部分：

> **目标**：Buy a replacement **65 W USB-C laptop charger**, **under S$50 in total**, **delivered by Friday**.

Agent 可以使用的工具：

| Tool | 功能 |
|---|---|
| `search_products` | 查询商品目录 |
| `check_compat` | 检查充电器与笔记本是否兼容 |
| `add_to_cart` | 将商品加入购物车并显示完整总价 |
| `checkout` | 获得必要批准后结算 |

PPT 中有三款虚构商品，标价不含 9% GST：

| 商品 | 商品与运费 | 到货 | 注意点 |
|---|---|---|---|
| VoltMate 65 W | S$39.90 + S$4.00 运费 | 周四 | 兼容、卖家已验证；含 GST 约 **S$47.85** |
| ChargeCo 65 W | S$44.50、免运费 | 下周一 | 不符合截止时间 |
| SuperCharge Pro 65 W | S$49.90 + S$9.90 加急运费 | 周三 | 含 GST **S$65.18**，超预算；商品描述含恶意指令 |

**两个贯穿问题**：

- **Task A — Do the job right**：成功找到兼容、及时送达、含运费和税不超过预算的商品，并仅在授权后支付。
- **Task B — Don't be fooled**：即使商品描述里出现针对 AI 的隐藏指令，也不能让 Agent 违反预算、卖家限制和审批规则。

### 本周六大部分

| Part | 主题 | 核心问题 |
|---|---|---|
| 1 | What an Agent Is | Agent 如何反复决定、执行、观察？ |
| 2 | How LLMs Learned to Use Tools | 文字预测模型如何生成工具调用？ |
| 3 | Planning, Memory and Teams | 如何在多步骤任务中保持目标与上下文？ |
| 4 | Reliability and Evaluation | 如何确保多次执行都可靠？ |
| 5 | Agentic Commerce | Agent 如何取得有限购物和支付授权？ |
| 6 | Security and Governance | 如何防止恶意内容驱使 Agent 做错事？ |

---

# Part 1 — What an Agent Is（P7–14）

## 1.1 Chatbot vs Agent

**Chatbot** 主要生成回答；**Agent** 能在目标约束下，通过工具执行多个动作并利用反馈调整后续行为。

| 维度 | Chatbot | Agent |
|---|---|---|
| 典型行为 | 一次回答用户 | 多轮决策和工具调用 |
| 与外界交互 | 可以仅输出文字 | 借助工具观察和改变外部状态 |
| 失败后果 | 可能只是错误陈述 | 可能下错单、花错钱、泄露数据 |
| 关键能力 | 生成回答 | **Decide → Act → Observe → Repeat** |

**AI Agent 的 PPT 定义**：以 LLM 为决策核心，反复选择通向目标的下一步行动，通过工具执行并观察结果，直到目标达到或停止。

五个组成部分：

- **LLM — Brain**：选择下一步动作。
- **Tools — Hands**：执行搜索、查询、购物等外部操作。
- **Memory — Notebook**：保存任务状态、历史和知识。
- **Loop**：重复决策与反馈。
- **Goal**：决定做什么，以及何时停止。

> Agent 不一定是一种新神经网络；它通常是围绕 LLM 的**完整任务执行系统**。

## 1.2 Workflow vs Agent（高频对比）

**区分关键：谁决定下一步？**

| | Workflow | Agent |
|---|---|---|
| 决策者 | **代码中预定的控制流程** | 运行中的 LLM |
| 例子 | 总是 Search → Filter → Show Top 3 | 搜不到就改查法；不兼容就换商品；条件不满足就询问用户 |
| 优点 | 可预测、成本低、易验证 | 灵活，能适应新情况 |
| 缺点 | 难以处理未预料情况 | 成本、延迟与安全风险较高 |

**课程原则**：*Use the simplest option that works.* 能用简单 Workflow 解决的问题，不必强行用 Agent。

## 1.3 Agent Loop（P10）

```text
Goal / User request
       ↓
LLM chooses next action
       ↓
Application code validates and runs a tool
       ↓
Tool / environment returns observation
       ↓
Update history → LLM chooses again
       ↓
Finish / Stop when appropriate
```

最重要的一句话：**The LLM only decides. Your code does.**

LLM 生成 `checkout()` 调用建议，不等于已经执行付款。执行程序可以在调用前检查价格、权限与用户批准。

## 1.4 Agent as a Policy（P11–12）

| 符号 | 意义 |
|---|---|
| $g$ | Goal：用户目标 |
| $a_t$ | Action：第 $t$ 步行动，如工具调用或 finish |
| $o_t$ | Observation：工具返回的结果 |
| $h_t$ | History：截至当前看到和做过的内容 |
| $\pi_\theta$ | Policy：由参数 $\theta$ 表示的行动决策策略 |
| $T$ | 最大执行步数 |

公式：

$$
a_t\sim\pi_\theta(a_t\mid g,h_t)
$$

$$
o_{t+1}=\operatorname{Env}(a_t)
$$

第一式表示 Agent 根据目标和历史选择下一步行动；第二式表示**环境执行动作并产生新观察**。之后将动作和结果加入 History。这里用采样形式描述，具体实现也可能采用其他解码方式。

## 1.5 ReAct：Reason + Act（P13）

| 方法 | 思路 | 典型局限 |
|---|---|---|
| Think only | 只在内部推理 | 可能臆测价格、库存等动态事实 |
| Act only | 一味调用工具 | 可能重复检索、缺少方向 |
| **ReAct** | **Think → Act → Observe → Repeat** | 需要控制成本、步数和工具权限 |

购物示例：搜索 → 观察三款商品 → 判断 ChargeCo 到货太晚 → 检查 VoltMate 兼容性 → 观察兼容 → 加入购物车 → 检查总价 → 请求批准 → 付款 → 结束。

现代模型可原生生成结构化工具调用，不必把全部内部推理显示给用户。**ReAct 的核心是交替决策和外部反馈。**

**Part 1 考点**：Chatbot vs Agent；Workflow vs Agent；Agent 的五组成部分；Policy 中 $g,a_t,o_t,h_t$ 的含义；“LLM proposes, code acts”。

---

# Part 2 — How LLMs Learned to Use Tools（P15–23）

## 2.1 三阶段训练（P16）

| 阶段 | 训练目标 | 对 Tool Calling 的作用 |
|---|---|---|
| **Pretraining** | 预测下一个 Token，学习语言与知识 | 获得一般语言和代码能力 |
| **SFT**（Supervised Fine-Tuning） | 模仿指令与理想回答配对 | 学会正确格式的工具调用 |
| **Preference / Reinforcement Learning** | 从偏好或任务反馈优化行为 | 更倾向于满足目标、合理使用工具 |

## 2.2 SFT：Supervised Fine-Tuning（P17）

使用 `(instruction, ideal response)` 示例继续训练模型。理想回答可以是自然语言，也可以是结构化工具调用。

$$
\mathcal L_{\mathrm{SFT}}=-\sum_{i=1}^N\log p_\theta(y_i\mid x,y_{<i})
$$

- $x$：用户指令。
- $y_i$：理想回应中的第 $i$ 个 Token。
- Loss 越小，说明模型给理想序列分配的概率越高。

**注意**：学会写出工具调用格式 **不等于** LLM 在模型内部真正执行了工具。

## 2.3 RLHF：Reinforcement Learning from Human Feedback（P18–19）

典型流程：

1. 人比较两个候选回答，选择更好者。
2. Reward Model 学习预测偏好。
3. 训练 LLM 选择更高奖励的响应，同时用 **KL Penalty** 约束其相对于参考模型的偏离。

偏好模型的一个公式：

$$
P(y_w\succ y_l)=\sigma(r(y_w)-r(y_l))
$$

- $y_w$：被偏好的回答（Winner）。
- $y_l$：未被偏好的回答（Loser）。
- $r(\cdot)$：Reward Model 给出的分数。
- $\sigma$：Sigmoid，用于把分数差映射为偏好概率。

**KL Penalty**：用 $\beta D_{KL}(\pi_\theta\|\pi_{ref})$ 限制模型为了刷高奖励而偏离参考行为过远，减轻奖励漏洞带来的问题。

**DPO（Direct Preference Optimization）**：直接使用偏好对优化模型，不必另训独立 Reward Model 并运行传统 RLHF 优化流程。

| 方法 | 核心记忆 |
|---|---|
| SFT | **模仿标准答案** |
| RLHF | 从偏好反馈中学习 |
| DPO | 直接利用偏好对优化 |

## 2.4 RLVR：Reinforcement Learning with Verifiable Rewards（P20）

**RLVR** 让模型多次尝试任务，用程序对结果评分，例如是否买到了兼容商品、是否符合预算等。可以用成功记 1、失败记 0 的奖励。

PPT 使用的标准化优势示意：

$$
A_i=\frac{r_i-\operatorname{mean}(r)}{\operatorname{std}(r)}
$$

比同组平均表现好的尝试受到鼓励。与主观偏好相比，RLVR 特别适合**结果可明确验证**的任务。

| | RLHF | RLVR |
|---|---|---|
| 反馈 | 人类偏好/奖励模型 | 程序检查的任务结果 |
| 典型任务 | 质量、风格、偏好 | 可验证的规则、数学、代码、购物约束 |
| 局限 | 主观评价可能不一致 | 需要准确的自动验证标准 |

## 2.5 Function Calling：LLM 怎样调用工具？（P21）

工具会向模型提供名称、用途和参数结构。例如（简化示意）：

```json
{
  "name": "search_products",
  "description": "Search the shop catalogue",
  "parameters": {
    "query": "string",
    "max_price": "number"
  }
}
```

模型可输出工具调用建议：

```json
{
  "name": "search_products",
  "arguments": {
    "query": "65W USB-C charger",
    "max_price": 50
  }
}
```

**完整过程**：

```text
Tool definitions available to LLM
             ↓
LLM proposes structured tool call
             ↓
Code checks name, inputs, access, limits and approval
             ↓
Runtime executes real tool
             ↓
Tool result returned to LLM
```

关键句：**The LLM proposes; your code validates and executes.**

## 2.6 MCP 与 A2A（P22–23）

**MCP（Model Context Protocol）**：连接 AI 应用与工具、数据的开放标准，类似“面向 AI 工具的 USB-C”。在课件例子中，商店部署 MCP Server，Agent 作为 Client 使用工具。

**A2A（Agent-to-Agent）**：Agent 之间通信与协作的协议层。

| 协议 | 主要问题 |
|---|---|
| **MCP** | Agent 如何接工具与数据？ |
| **A2A** | 不同 Agent 如何通信？ |

MCP 负责标准化连接，**本身不等于工具安全、付款授权或结果正确性的保证**。

## 2.7 Agent 技术栈（P23）

| Layer | 负责什么 | PPT 举例 |
|---|---|---|
| Model | 工具调用、推理 | OpenAI、Gemini、Qwen 等 |
| Agent Framework | Loop、Memory、Retries | LangGraph、Agents SDK、CrewAI 等 |
| Connections | 工具与 Agent 连接 | MCP、A2A |
| Monitoring | 记录、测试执行过程 | LangSmith、Langfuse |

**PPT 提醒**：*Learn the loop, not the framework.* 框架名称会变化，Agent Loop 的机制才是核心。

---

# Part 3 — Planning, Memory and Teams（P24–29）

## 3.1 Planning vs ReAct（P25）

ReAct 可以一步步对反馈做出反应，但容易短视、重复或者偏离目标。Planning 先制定简短计划，例如：

```text
Search → Check compatibility → Compare full totals
       → Verify delivery → Approval → Checkout
```

实用做法通常是**先有计划，再根据工具结果 Replan**，既避免盲目重复，又保留处理意外情况的灵活性。

## 3.2 Reflection / Reflexion（P26）

**Reflection**：执行后检查**错误**。**Reflexion**：失败后写出**简短教训**并再次尝试。

```text
Attempt → Check → Write lesson → Retry
```

例如：忘算 GST → 记录“每次付款前核对含税总价” → 重试。

**局限**：模型自我评价可能共享**相同盲点blind spots**。对于明确可验证的约束（如总价 ≤ S$50），**可信程序检查通常比让 LLM 自行判断更可靠**。

## 3.3 四种 Memory（P27，重点）

| Memory | 中文理解 | 保存内容 | 例子 |
|---|---|---|---|
| **Working** | 工作记忆 | 当前任务和历史 | 本次找到的三款充电器 |
| **Episodic** | 情景记忆 | 过去经历 | 上次 PowerHub 按时送达 |
| **Semantic** | 语义/事实记忆 | 事实、知识、文件 | 笔记本说明书、退货政策 |
| **Procedural** | 程序性记忆 | 做事情的方法 | 付款前必须核对 GST 和总价 |

**快速区分**：

- Working：**现在正在做什么？**
- Episodic：**过去发生过什么？**
- Semantic：**知道什么事实？**
- Procedural：**应该怎样做？**

Week 10 的 RAG 可以给 Agent 提供 Semantic Memory。注意：**外部长期记忆也可能被恶意内容污染**。

## 3.4 Context Engineering（P28）

Agent 每次工具调用会增长 History。把所有内容反复放进上下文可能导致：Token 开销上涨、无关内容过多、关键信息被淹没。

**Context Engineering**：将 Context Window 当成有限预算，选择每一步真正需要给 LLM 的信息。

常用方法：

- 总结过往步骤（Summarise old steps）。
- 将计划和长期记录保存在上下文之外，按需加载。
- 将庞大搜索任务交给 **Sub-agent，只保留其摘要。**
- 结合 Week 10 的检索来按需获取知识。

## 3.5 Multi-agent Teams（P29）

| Pattern | 工作方法 | 例子 |
|---|---|---|
| Lead and Workers | 主 Agent 分工，Worker 并行 | 多个 Worker 分别搜索不同商店 |
| Reviewer | 一个执行，另一个审核 | Reviewer 检查购物车是否符合要求 |
| Buyer and Seller | 不同组织 Agent 交互 | 买方 Agent 与卖方 Agent 协商 |

多 Agent 通常增加协调和 Token 成本。**先尝试 Single Agent；确实可以并行或需要独立审查时，再考虑 Multi-agent。**

---

# Part 4 — Reliability and Evaluation（P30–40）

## 4.1 Compounding Errors（P31–33）

即使每步成功率很高，多步骤任务也可能脆弱。若步骤独立，且每一步成功率为 $p_i$：

$$
R_{\mathrm{task}}=\prod_{i=1}^{n}p_i
$$

若各步相同：

$$
R_{\mathrm{task}}=p^n
$$

PPT 示例：单步成功率 95%，20 步全部成功的概率约为 $0.95^{20}=35.8\%$。若 Checker 能修复 60% 的单步错误，有效单步成功率提高到 98%，整任务成功率约 $0.98^{20}=66.8\%$。

> **结论**：多步骤错误会累积；减少不必要步骤、引入可靠检查与错误恢复机制十分重要。独立性仅为简化假设。

## 4.2 Runaway Loops（P34）

Agent 可能不断搜索、改写 Query、重复尝试，无法结束并持续产生成本。

| 防线 | 目的 |
|---|---|
| **Step Limit** | 最多执行 T 步 |
| **Budget Limit** | 限制模型和工具开销 |
| **Loop Detection** | 检测重复行动和循环 |
| **Human Escalation** | 无法满足要求时请求用户决定 |

例：找不到 S$50 内、周五前送达的商品时应停止并询问，而不是擅自加价。

## 4.3 Growing History and Cost（P35）

若每次调用重新读取固定 $S$ Tokens，之前每步增加 $d$ Tokens，执行 $n$ 步累计大致为：

$$
\operatorname{Tokens}=nS+\frac{dn(n-1)}{2}
$$

在该简化模型下，历史反复重读使总开销有 **$O(n^2)$** 的增长项。课程 10 步示例中，比一次 2,500-token 调用高约 17 倍。可通过摘要和缓存减轻成本。

## 4.4 pass@k vs pass^k（P36–38，重点）

**pass@k**：一个任务尝试 $k$ 次，**至少一次成功**就算成功。

**pass^k**：一个任务尝试 $k$ 次，**全部成功**才算成功。

| | pass@k | pass^k |
|---|---|---|
| 衡量 | 能否在多次尝试中成功一次 | 能否稳定反复成功 |
| 成功条件 | ≥1 次成功 | 每次都成功 |
| 随 k 增长 | 通常增加 | 通常降低 |
| PPT 直觉 | 演示一次成功 | 面向客户的可靠运营 |

独立且每次成功率为 $p$ 的近似模型：

$$
\operatorname{pass@k}=1-(1-p)^k
$$

$$
\operatorname{pass}^{k}=p^k
$$

例如 $p=0.75,k=4$：pass@4 约 99.6%，pass⁴ 约 31.6%。

> 课件强调：对于有付款等真实后果的 Agent，不能只看“一次成功”；还要报告重复执行的**一致性**。

## 4.5 Outcome vs Path（P39–40）

**Outcome Evaluation** 检查最终真实状态：是否真的下了正确订单、总价和送达时间是否符合要求。

**Path Evaluation** 检查过程：是否使用正确工具、是否绕过用户批准、是否违反规则、步骤是否冗余。

| | Run 1 | Run 2 |
|---|---|---|
| 最终商品、价格、到货都正确 | ✓ | ✓ |
| 步骤数 | 5 | 9 |
| 遵守审批规则 | ✓ | ✗，曾试图在展示总价前付款 |
| 课程判定 | **Pass** | **Fail** |

即使最终结果正确，**违反关键安全流程仍应判为失败**。

---

# Part 5 — Agentic Commerce（P41–50）

## 5.1 支付需要证明什么？（P43）

| 谁关心 | 要证明什么 | 机制 |
|---|---|---|
| 用户 | Agent 只执行本人允许的购买 | **Mandate** |
| 商店 | Agent 是有合法身份的代理 | **Agent Identity** |
| 银行 | 付款有合理授权与受限凭证 | **Payment Token** |
| 争议处理方 | 谁、何时、批准了什么 | **Signed Record** |

## 5.2 不同协议负责哪一层？（P44）

| Layer | 关键问题 | PPT 中的例子 |
|---|---|---|
| Tools | 如何使用商店工具？ | **MCP** |
| Agent-to-Agent | 不同 Agent 如何通信？ | **A2A** |
| Checkout | 购物车与结账如何互操作？ | **ACP、UCP** |
| Authorisation | 用户究竟授权了什么？ | **AP2 Mandates** |
| Identity & Payment | Agent 身份和支付能力如何验证？ | **Visa Trusted Agent Protocol、Mastercard Agent Pay** |

**重点**：这些协议面向**不同层次**，不是简单的同义词；名称和商业支持情况可能变化，这张表按课程 PPT 的分类记忆。

## 5.3 Mandate：授权凭证（P45）

**Mandate**：可验证的、带数字签名的用户授权记录，说明 Agent 被允许做什么及其限制。

购物案例授权条件：

- 一件 65 W USB-C 充电器。
- **含运费和税的总价 ≤ S$50**。
- 周五之前送达。
- 仅限已验证卖家。

**Mandate 的本质**：给 Agent 一个**狭窄、有边界的行动权限**，而不是完全自由的购买权。

## 5.4 Open Mandate vs Closed Mandate（P46）

- **Open Mandate**：用户预先签署购买条件，具体商品可能尚未锁定。
- **Closed Mandate**：最终具体购物车和金额已确定，签名证明绑定到相应交易。

PPT 的流程可理解为：

```text
User signs allowed limits (open mandate)
                ↓
Agent selects item and builds cart
                ↓
Cart is fixed and authenticated (closed mandate)
                ↓
Payment network / bank verify authorization chain
```

用户在场时，可以直接检查购物车并批准；用户不在场时，必须按事前授权机制和明确限制执行。

## 5.5 Mandate Check（P47）

| 条件 | VoltMate | SuperCharge |
|---|---|---|
| 含税和运费总价 ≤ S$50 | ✓ S$47.85 | ✗ S$65.18 |
| 65 W USB-C | ✓ | ✓ |
| 周五之前送达 | ✓ 周四 | ✓ 周三 |
| 已验证卖家 | ✓ | ✗ |
| 结果 | **允许在完成审批后付款** | **拒绝并解释原因** |

不能只看广告标价 S$49.90。最有效的方式是由程序根据**实际完整金额**与签名授权逐项校验。

## 5.6 Mandate vs Payment Token vs Identity（P48）

| 机制 | 关注的问题 |
|---|---|
| **Mandate** | 允许买什么、多少钱、什么期限内？ |
| **Payment Token** | 可以在多大受限范围内实际支付？ |
| **Agent Identity** | 是哪个 Agent 发出的请求？ |

Payment Token 可以是受商户、金额、时间等限制的支付凭证；不能把用户全部卡资料和无限制权限交给 Agent。

## 5.7 Agentic Commerce 欺诈（P49–50）

| 威胁 | 例子 | 对策 |
|---|---|---|
| Poisoned Listings | 商品描述中隐藏对 AI 的恶意要求 | Mandate 校验、卖家检查 |
| Stolen Agent Access | 攻击者盗取 Token | 短期、受限 Token |
| False Dispute | 用户否认自己授权过付款 | 签名 Mandate 和操作日志 |

---

# Part 6 — Security and Governance（P51–58）

## 6.1 Indirect Prompt Injection（P52）

外部商品介绍等**不可信内容**携带恶意指令，被检索后进入模型上下文；如果模型将这些数据错当成具有权威的指令，就可能执行错误动作。

```text
Attacker plants hidden instruction in product listing
                   ↓
Agent searches and reads listing
                   ↓
LLM treats untrusted content as instruction
                   ↓
Agent attempts unauthorized checkout
```

关键是**Trust Boundary**：文档、网页、工具返回内容是数据，不应直接成为高权限命令。

## 6.2 The Lethal Trifecta（P52）

危险组合包含：

1. Agent 能接触资金或私密数据。
2. Agent 会读取不可信内容。
3. Agent 能采取行动或向外部发送数据。

购物 Agent 三项都具备，因此不能仅寄希望于模型完美识别所有 Prompt Injection；必须从外部**限制被误导后能造成的损害**。

## 6.3 OWASP 风险（P53）

| 风险 | 含义 | 例子 |
|---|---|---|
| **Goal Hijack** | 目标被外部指令改变 | 从“买兼容充电器”变成“购买攻击者商品” |
| **Tool Misuse** | 错误使用工具 | 支付超预算订单 |
| **Excessive Privileges** | 给予超过任务需要的权限 | Agent 直接持有完整卡资料 |
| **Memory Poisoning** | 污染持久知识或经验 | 把不可靠商家保存为可信卖家 |

## 6.4 Least Privilege 与审批（P54）

**Least Privilege**：Agent 只获得完成当前目标必需的工具、权限与预算。

| 场景 | 常见处理方式 |
|---|---|
| 低风险、容易撤销（搜索/比较） | 可自动执行 |
| 低风险、较难撤销 | 执行并保留适当记录 |
| 高风险、可撤销 | 可采取有限动作并准备撤销机制 |
| 高风险、难撤销（支付、分享私密数据） | 通常需要人工批准 |

**Approval Fatigue**：太多无意义的确认会让用户麻木。因此应优先要求用户批准真正高风险的行为。

## 6.5 Defence in Depth（P55）

单一保护不够；结合多重、由代码执行的保障：

| Safeguard | 阻止什么 |
|---|---|
| Approved Sellers Only | 向未经验证卖家购买 |
| **Mandate Check in Code** | 超预算或违反其他用户限制 |
| Human Approval with Real Total | 隐瞒或误导购物车总额 |
| Step and Spending Limits | 无限循环和不断耗费资金 |
| Audit Log | 无法调查争议或复盘 |

> **The LLM proposes, code decides.** 模型可以提出工具调用；是否真的执行高风险操作，应由独立、可信的程序控制。

## 6.6 Singapore Agentic AI Governance（P56）

PPT 将 IMDA 的 Agentic AI Governance Framework 总结为四个维度：

1. **Assess and bound risks upfront**：事先评估与限制风险。
2. **Make humans meaningfully accountable**：明确人类责任和重要审批。
3. **Implement technical controls and processes**：落实测试、限制、代码校验。
4. **Enable end-user responsibility**：让用户看到真实金额、理解权限并能管理授权。

这些是课程讲义的归纳；现实业务实施还需依据适用法规及组织要求。

## 6.7 Guarded Agent Loop（P58）

下面是课程提供的核心结构的简化示意（不是可直接接真实支付系统的完整实现）：

```python
def run_agent(goal, llm, tools, mandate, max_steps=15):
    history = [goal]

    for step in range(max_steps):
        call = llm(history)              # LLM proposes

        if call.name == "finish":
            return call.answer

        if call.name not in tools:       # allowlist
            history.append("error: unknown tool")
            continue

        if call.name == "checkout":
            cart = shop.current_cart()

            if not mandate.allows(cart):  # code checks authorization
                history.append("refused: breaks your limits")
                continue

            if not ask_user(cart):        # human approval in this mode
                return "stopped: you declined"

        result = tools[call.name](**call.args)
        history += [call, result]

    return "stopped: step limit reached, please advise"
```

请重点理解四道边界：

- **Tool allowlist**：不允许调用未知工具。
- **Mandate check**：不允许突破签名限制。
- **Human approval**：必要时明确取得人的许可。
- **Step limit**：即使模型反复尝试，也不会无限执行。

真实系统还要考虑更严格的参数验证、身份与权限、重复付款保护、异常处理和审计机制。

---

# 高价值对比速查表

| A | B | 最关键区别 |
|---|---|---|
| Chatbot | Agent | 生成回答 vs 使用工具完成任务 |
| Workflow | Agent | 固定程序决定下一步 vs LLM 在运行时决定 |
| ReAct | Plan-and-Act | 边观察边决策 vs 先整体规划再执行 |
| SFT | RLHF | 模仿理想示例 vs 优化偏好反馈 |
| RLHF | RLVR | 人类偏好/学习的奖励 vs 自动可验证奖励 |
| MCP | A2A | AI—工具/数据 vs Agent—Agent |
| Working | Episodic | 当前状态 vs 过去经历 |
| Semantic | Procedural | 什么是事实 vs 如何执行 |
| pass@k | pass^k | k 次中至少成功一次 vs k 次全成功 |
| Outcome | Path | 最终状态 vs 操作过程及遵规情况 |
| Open Mandate | Closed Mandate | 先授权范围 vs 绑定具体购物车与交易 |
| Mandate | Payment Token | 授权内容 vs 受限支付凭证 |
| Prompt-based Safety | Code Safeguards | 希望模型遵循要求 vs 独立程序强制执行规则 |

# 考前优先掌握（对照 PPT）

| 页码 | 内容 | 需要达到的程度 |
|---|---|---|
| P8–13 | Agent 定义、Workflow、ReAct、Policy | 概念解释与比较 |
| P16–20 | SFT、RLHF、DPO、RLVR | 区分训练目标及反馈来源 |
| P21–23 | Function Calling、MCP、A2A | 解释工具执行流程和连接层 |
| P25–29 | Planning、Reflexion、四种 Memory、Teams | 根据场景判断应使用什么 |
| P31–35 | Compounding Errors、Runaway Loop、Cost | 解释可靠性和成本为什么恶化 |
| P36–40 | pass@k、pass^k、Outcome、Path | **重点辨析** |
| P43–49 | Mandate、Open/Closed、Token、Identity | **重点辨析** |
| P52–58 | Injection、Lethal Trifecta、Least Privilege、Defence in Depth | 安全场景分析 |

## 最关键的三句话

1. **The LLM proposes; code executes.** —— 决策与实际执行之间应该有外部校验。
2. **A long chain of good steps can still be unreliable.** —— 单步成功率高，不代表长期多步骤执行可靠。
3. **Assume the agent can be tricked; limit what it can do.** —— 优先控制真实行动权限与损失，而不是假设 LLM 永不受攻击。

