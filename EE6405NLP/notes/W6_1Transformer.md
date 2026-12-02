**Seq2Seq 模型**
采用编码器-解码器（**Encoder-Decoder**）架构：
Encoder（编码器）：逐步处理输入序列，通常使用 RNN、LSTM 或 GRU，将其压缩为一个包含全文语义的上下文向量（Context Vector）。 
Decoder（解码器）：接收上下文向量，逐字生成目标序列。  

传统 Seq2Seq 模型的局限性：
信息瓶颈（Information **Bottleneck**）：无论输入序列有多长，Encoder 最终都必须将其压缩为一个固定长度的上下文向量。 
长序列性能衰退：随着序列变长，固定长度的向量无法保留所有关键细节，导致模型性能急剧下降。LSTM/GRU 也无法完全解决超长依赖问题。  

解决方案：引入**注意力机制（Attention Mechanism）**，允许 Decoder 动态地关注 Encoder 输入序列的不同部分。  

内容：注意力机制的三要素—Query ($Q$) Decoder 、Key ($K$)  隐藏状态 、Value ($V$) Encoder。 
计算流程：
1.**打分（Score Calculation）**：计算 Query（当前 Decoder 状态 $q=s_{t-1}$）与各个 Key（Encoder 隐藏状态 $k_i$）的点积（Dot Product），即 $e_{q,k_i} = q \cdot k_i$。 
这个过程捕捉了该词与序列中其他所有词之间的语义关联性（**Relatability**）。 
2.**权重归一化（Softmax）**：通过 Softmax 函数将打分转换为概率分布/权重：$\alpha_{q,k_i} = \text{softmax}(e_{q,k_i})$。 
3.**加权求和（Weighted Sum）**：将归一化后的注意力权重与其对应的 Value 向量 $v_{k_i}$ 相乘并求和，得到最终的注意力上下文向量（Context Vector）：$\text{attention}(q,K,V) = \sum_{l} \alpha_{q,k_l} v_{k_l}$。   

**Bahdanau 注意力(加性注意力)**

```python
scores = self.Va(torch.tanh(self.Wa(query) + self.Ua(keys)))
scores = scores.squeeze(2).unsqueeze(1)
weights = F.softmax(scores, dim=-1)
context = torch.bmm(weights, keys)#矩阵乘法
```



**Transformer 模型**
注意力机制已经能让我们直接访问序列中任意位置的状态，那么可以**完全摒弃循环与卷积**，纯粹基于注意力机制来构建。




**位置编码 (Positional Encodings)**
Transformer 没有 RNN 的循环机制，无法自动感知词序。 
实现公式：
$$PE_{(pos,2i)} = \sin\left(\frac{pos}{10000^{\frac{2i}{d_{model}}}}\right)$$，$$PE_{(pos,2i+1)} = \cos\left(\frac{pos}{10000^{\frac{2i}{d_{model}}}}\right)$$
生成unique encoding，且能学习到相对位置关系（因为 $\sin(\alpha+\beta)$ 可由 $\sin\alpha$ 和 $\cos\beta$ 表示）

**Multi-Head Self-Attention**：simultaneously捕获多视角依赖。
自注意力机制 (Self-Attention)
与通用 Attention 的区别：通用 Attention 通常跨序列（Decoder 关注 Encoder），而自注意力（Self-Attention）作用于单序列内部，让序列中的每个词去关注同一序列中的其他词。  也就是Query ($Q$)、Key ($K$) 和 Value ($V$) 全部来自于同一个输入序列。
分数可以除以一个**缩放因子**(通常是键向量维度的平方根),控制分数的大小：$$Attention(Q, K, V) = softmax(QKᵀ / √d_k) · V$$

多头注意力机制 (Multi-Head Attention)
将 $Q, K, V$ 投影到多个不同的低维子空间中，并行独立地运行 $h$ 次自注意力计算（即多个 Attention Heads）。 捕捉不同关系 
将所有 Head 的输出拼接（Concat）在一起，经过一个线性层（Linear Project）缩放到原始维度。  

Add是**残差连接(Residual Connection)**
输出 = x + Sublayer(x)，缓解梯度消失

Norm是**Layer Normalization（层归一化）**
$LN(x) = γ ⊙ (标准化结果：(x − μ) / √(σ² + ε)) + β$,稳定并加速训练

**Feed-Forward Network (FFN)**：$FFN(x) = W₂ · activation(W₁ · x + b₁) + b₂$
先升维再降回,作用:增加非线性,增强每个位置的表示能力(词内部加工信息)。

**Encoder层** 
token$\to$Input Embedding$\to$叠加 Positional Encoding；
进入Encoder块：Multi-Head Attention $\to$ Add & Norm $\to$ Feed Forward $\to$ Add & Norm
	Encoder 块可以重复堆叠多层

**Decoder层**
output Embedding$\to$叠加 Positional Encoding；
**Masked** Multi-Head Self-Attention(AddNorm)$\to$Encoder-Decoder Attention(AddNorm)$\to$Feed-Forward Network(AddNorm)

Masked：利用上三角掩码矩阵遮盖未来位置的词，保证在预测位置 $t$ 时只能看到位置 $1 \sim t$ 的信息，维持**自回归（Auto-regressive）**特性。 
Encoder-Decoder Attention：**Query 来自上一层 Decoder，Key 和 Value 来自 Encoder 的最终输出。**  

最终结果通过 Linear 层映射到词表大小，再经由 Softmax 输出概率分布（Output Probabilities）。    