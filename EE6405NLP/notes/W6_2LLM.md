**Transformer-XL 架构优化 (Transformer-XL)**
解决传统 Transformer 难以捕获超长上下文依赖（Extra-long Dependency）的问题。 
引入**段级循环机制（Segment-Level Recurrence Mechanism）**，将前一个文本段的隐藏状态缓存（Cache）起来供当前段调用。  

预训练阶段：在无标注的海量多样化文本（如 Wikipedia、书籍、问答社区）上进行**无监督学习**，建立**宽泛的、高层次的理解**
微调阶段 (Fine-tuning)
	将预训练好的模型在特定的下游任务上单独训练；需要精心标注的数据集，通常会修改模型
预训练目标——统一下游任务 (Unifying Downstream Tasks)
	将所有下游任务统一为单一的预训练任务，从而消除对独立微调的依赖。  

分类：
**1.自回归（Autoregressive, AR）**：重在生成regenerate ，擅长文本生成任务。 
依赖 Decoder 栈，最大化前向因子化的对数似然： 
$$\max_{\theta} \log p_{\theta}(x_1,...,x_T) \approx \sum_{t=1}^{T} \log p_{\theta}(x_t \vert{} x_1,...,x_{t-1})$$
仅支持**单向**（左到右）生成。  

2.**自编码（Autoencoding, AE）**：重在从损坏/遮蔽的文本中重建reconstruct原始文本，擅长语言理解任务。 
利用去噪目标（Denoising Objective），最大化masked token的对数似然： 
$$\max_{\theta} \log p_{\theta}(x_m \vert{} x_{\bar{m}}) \approx \sum_{t=1}^{T} m_t \log p_{\theta}(x_t \vert{} x_{\bar{m}})$$
其中 $x_m$ 为被掩码的词，$x_{\bar{m}}$ 为损坏的文本序列，$m_t=1$ 表示该位置被掩码。 
支持**双向上下文**处理，理解能力更强；
假设 Token 之间独立（Independence），不考虑被遮住的词之间的关系；
训练目标（Mask重建）与下游生成任务之间存在**不一致性（Discrepancy）**。  

**位置编码演进 (Positional Encodings)**
绝对位置编码（Absolute）：原版 Transformer 采用正弦/余弦周期函数。*直觉*：不同位置间关系可通过余弦相似度表达。 
相对位置编码（Relative）：Transformer-XL 引入。直觉：在 Attention 计算中，Token 之间的相对距离比绝对位置更为关键。  

**分词器：Sub-word**
捕捉屈折变化（词根、前缀、后缀）。 
主流 Sub-word 算法：
**WordPiece**：通过最大化词汇数据集的似然,在所有可能的 n-gram **字符**中合并子词单元
**BPE (Byte-Pair-Encoding)**：基于 Unicode 的 256 个字符，可包含特殊字符，无需额外符号表示标点。合并出现频率最高的相邻字符对

**BERT**：AE
预训练两大目标
**掩码语言模型（MLM）**：15% ：80% 替换为 `[MASK]`，10% 替换为随机词（纠错学习），10% 保持不变（维持上下文理解）。 
**下一句预测（NSP）**：二分类任务，50% 给出真实的连续下一句，50% 给出随机抽取句子，用以提升句子层面的理解。  

四大下游任务分类

1. 句对分类（Sentence Pair Classification）  
2. 单句分类（Single Sentence Classification）  
3. 问答系统（Question Answering, 如 SQuAD）  
4. 单句标记/实体识别（Named Entity Tagging, NER）  

<img src="C:\Users\15290\AppData\Roaming\Typora\typora-user-images\image-20260918152300160.png" alt="image-20260918152300160"  />

**BERT 变体Variants**

RoBERTa
移除 NSP 任务；动态 Masking；BPE代替WordPiece；采用更大规模数据集和长文本序列训练。  

DistilBERT 
Teacher模型为 BERT，Student为模型**缩小 40% 参数**（Encoder 层数减半），推理速度**提升 60%**，同时保留了 BERT **97%** 的理解能力。  

DistilRoBERTa 
核心逻辑同 DistilBERT，但使用 RoBERTa 作为 Teacher 模型进行蒸馏。  

**GPT 系列**：AR 
GPT-1：高度依赖下游 Fine-tuning。 
GPT-2 ：引入 In-Context Learning 现象；采用 Byte-level BPE 分词器。 
GPT-3 ：In-Context Learning：Zero-shot 与 Few-shot 学习能力。 
无需任何梯度更新（No Fine-tuning），仅通过上下文 **Prompt** 就能学会简单算术、拼写纠错和多语言翻译。
GPT-4 ：多模态（同时支持文本与图像）。 
ChatGPT：GPT-3+instructGPT
InstructGPT：监督微调（SFT），基于人类反馈的强化学习（RLHF）。  

**Google T5 架构**：
AR：前半部分→输入编码器(作为已知的上文)，后半部分→作为目标输出,让解码器自回归生成
**BERT 只有编码器,GPT 只有解码器,T5 两者都有。**
15%(与 BERT 的比例相同)
**哨兵标记（Sentinel Token）**：连续遮蔽的 Token 被替换为一个独特的 Sentinel Token，帮助学习预测被填空挡住的词数。  

**Facebook BART 架构**
与 T5 相似（denoising pre-training objective and encoder(ae)-decoder(ar) architecture）
30%，**句子置换（Sentence Permutation）**去噪机制。 

**XLNet**
基于 Transformer-XL（支持超长上下文与相对位置编码）。  

AR + Permutation Language Modeling(理解上下文)：**改变预测顺序**，不是把输入文本真的重新排列。

数学推导 (XLNet Mathematical Objective)
极大化序列所有可能排列（Permutations）期望下的对数似然：
       $$\max_{\theta} \mathbb{E}_{z \sim Z_T} \left[ \sum_{t=1}^{T} \log p_{\theta}(x_{z_t} \vert{} x_{z_{<t}}) \right]$$

