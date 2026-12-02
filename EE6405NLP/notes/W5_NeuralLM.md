**一、 时序数据与序列模型 (Sequential Data & Sequential Models)**

时序数据 (Sequential Data) 
按特定顺序或时间先后排列的数据集。
序列中的每一个数据点与前面的数据点和后面的数据点都存在相关性。

传统模型的局限性 (Limitations of Traditional Models)
线性回归或普通前馈神经网络（Feedforward Neural Networks, **FFNN**）：
缺乏记忆能力 (Lack of Memory)：无内置机制去记住或捕捉序列中的长期依赖关系。
对顺序不敏感 (Order Insensitivity)：将输入数据视为无序集合（如词袋模型），忽略了次序的权重。
变长输入受限 (Variable-Length Limitation)：传统模型要求固定长度的输入，而自然语言文本的长度是任意变化的。

**循环神经网络 (Recurrent Neural Networks, RNNs)**
自循环连接（Loops）
$hₜ = g(xₜ, hₜ₋₁)$
$yₜ = f(hₜ)$

**Vanilla RNN**  $hₜ = tanh(U·xₜ + W·hₜ₋₁ + b)，yₜ = softmax(V·hₜ)$
优点：权重共享 (**Parameter Sharing/Tying**)：参数 在所有时间步（Time Steps）共享，否则参数量会随序列长度线性增长，非常容易过拟合，这使得 RNN 能处理任意长度的序列。
缺点：
梯度消失(**Vanishing Gradients**):学不到长程依赖,记忆受限(Memory Limitations)
或者梯度爆炸(**Exploding Gradients**)：训练不稳定(损失震荡、出现 NaN 等)。

RNN 的三大典型架构：
Sequence-to-One （分类器）
One-to-Sequence （一对多）Image Captions
Sequence-to-Sequence （多对多 / Seq2Seq）词性标注（POS Tagging）、命名实体识别（NER）



**激活函数 (Activation Functions)**
有了非线性激活函数，网络才能拟合曲线、复杂的决策边界。

隐状态的激活函数f：
①Tanh
公式与导数：$$\tanh(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}}$$，$$\tanh'(x) = 1 - \tanh^2(x)$$
优点：输出范围是 (−1,1)，把隐状态"压缩"在一个有界区间内，防止**数值随时间步无限增大**；
	    零中心化 (**zero-centered**)，有利于训练稳定；收敛速度通常快于 Sigmoid。
缺点：在输入较大或较小时，导数趋近于0（饱和区），这正是**梯度消失**的原因之一。
②ReLU(x)=max(0,x)
优点：正区间导数恒为1，不会饱和，一定程度上缓解梯度消失。
缺点：$h_t$是循环累加的，ReLU 没有上界，多步累积容易导致数值**爆炸**（尤其配合不合适的权重初始化）。**所以原始 RNN 里 tanh 更常见，ReLU 用得较少（需要配合更谨慎的初始化，如单位矩阵初始化$W_{hh}$）。**

输出层激活函数g：
①Sigmoid ($\sigma$)
$$\sigma(x) = \frac{1}{1 + e^{-x}}$$，$$\sigma'(x) = \sigma(x)(1 - \sigma(x))$$
Sigmoid 把任意实数压缩到 (0, 1)区间，可以理解为"把一个分数转换成概率"。
优点：平滑且具有非线性；
缺点：当x很大或很小时，导数趋于0,极易引发梯度消失 (**Vanishing Gradients**)；输出恒为正，梯度更新时呈"之字形"震荡,收敛变慢。
②Softmax函数
对于一个向量$z = [z_1, z_2, \dots, z_K]$（k个分数，即logits）：$\text{softmax}(z_i) = \frac{e^{z_i}}{\sum_{j=1}^{K} e^{z_j}}$
Softmax 是 **sigmoid 的多分类推广**：把k个任意实数，转换成k个加起来等于1的概率。
指数$e^{z_i}$，保证非负；拉开差距。



**长短期记忆网络 (Long Short-Term Memory, LSTM)**

解决梯度消失问题，LSTM 引入了额外的 Cell State（细胞状态 $c_t$） 和 三大门控结构（Gates），用于显式调控信息的留存与删除。

(1) Forget Gate：遗忘门 $$f_t = \sigma(W_f \cdot [h_{t-1}, x_t] + b_f)$$
决定从上一时刻的细胞状态 $c_{t-1}$要保留哪些信息。
(2) Input Gate：输入门 $$i_t = σ(W_i⋅[h_{t−1},x_t]+b_i)$$
候选新记忆片段：$$\tilde{c}_t = \tanh(U^{(c)} x_t + W^{(c)} h_{t-1} + b^{(c)})$$ 
$i_t $负责"要不要写"，$\tilde{C}_t$负责"写什么内容"——两者配合，类似"筛选+起草"两个步骤。

(3) Cell State Update（细胞状态更新 $c_t$）
结合遗忘门与输入门，得到当前时刻更新后的长期记忆：
$C_t = f_t \odot C_{t-1} + i_t \odot \tilde{C}_t$，（$\odot$ 表示逐元素相乘）

(4) Output Gate（输出门 $o_t$）与 Hidden State ($h_t$)
决定当前的隐藏状态（即短期记忆/当前输出）包含哪些细胞状态的信息。
输出门控制系数：$$o_t = \sigma(U^{(o)} x_t + W^{(o)} h_{t-1} + b^{(o)})$$
最终隐状态：
$$h_t = o_t \tanh(c_t)$$

| 维度         | 传统 RNN              | LSTM                                                   |
| ------------ | --------------------- | ------------------------------------------------------ |
| 状态数量     | 1个（$h_t$）          | 2个（$C_t $细胞状态 +$h_t$隐状态）                     |
| 信息更新方式 | 整体重新计算（覆写）  | 门控加法（选择性遗忘+写入）                            |
| 梯度传播     | 矩阵连乘，易消失/爆炸 | 逐元素乘以遗忘门，更稳定                               |
| 长程依赖能力 | 弱                    | 强（能记住上百步之前的信息）                           |
| 参数量       | 少                    | 约为RNN的4倍（4组权重矩阵：遗忘门/输入门/候选/输出门） |
| 计算速度     | 快                    | 相对慢（门控计算更多）                                 |

**门控循环单元 (Gated Recurrent Units, GRUs)**
移除了单独的 Cell State，将长期记忆与隐藏状态合并
将 LSTM 的三个门简化为两个门：Reset Gate（重置门） 和 Update Gate（更新门）。

(1) Reset Gate（重置门 $r_t$）
决定如何将当前输入与先前的隐藏状态 $h_{t-1}$ 进行结合，即决定**抛弃多少过去的信息**。
$$r_t = \sigma(W_r \cdot [h_{t-1}, x_t] + b_r)$$
(2) Candidate Hidden State（候选隐状态 $\tilde{h}_t$）
借助重置门调控旧隐状态后，计算新的候选隐状态：
$$\tilde{h}_t = \tanh(W \cdot [r_t \odot h_{t-1}, x_t] + b)$$

(3) Update Gate（更新门 $z_t$）
同时充当了 LSTM 中遗忘门和输入门的角色，控制旧隐状态 $h_{t-1}$ 被保留的程度以及新候选状态 $\tilde{h}_t$ 被添加的程度。
$$z_t = \sigma(W_z \cdot [h_{t-1}, x_t] + b_z)$$

(4) Final Hidden State最终隐状态 
$h_t = (1-z_t) \odot h_{t-1} + z_t \odot \tilde{h}_t$
$z_t$和$1-z_t$互补，天然保证权重加起来等于1，不需要像 LSTM 那样用两个独立的门（遗忘门$f_t$、输入门$i_t $）分别控制。



**双向神经网络 (Bi-Directional RNNs)**

传统的单向 RNN/LSTM 只能获取历史（过去）的上下文。但在许多 NLP 任务中，**未来**的上下文对于理解当前词汇同样至关重要。

Bi-RNN 构成：由两个独立的神经网络组成：
前向层 (Forward Layer)：从左往右读$\overrightarrow{h_t} = f(\overrightarrow{h}_{t-1}, x_t), \quad t=1,2,\dots,T$
**后向（Backward）**：从右往左读，$\overleftarrow{h_t} = f(\overleftarrow{h}_{t+1}, x_t), \quad t=T,T-1,\dots,1$
输出结合：将同一时刻两个方向的隐藏状态拼接（**Concat**）$h_t = [\overrightarrow{h_t}\ ;\ \overleftarrow{h_t}]$

双向 RNN 只能用在"离线"场景，如：命名实体识别 (NER)、词性标注 (POS Tagging)、机器翻译等。
原因：后向 RNN 需要"从最后一个词开始往前读"，这意味着**必须先拿到整个完整的句子**才能开始计算。
直到 Transformer/BERT 出现后逐渐被取代。



## 代码

```python
import torch
import torch.nn as nn
import torch.optim as optim
import torch.nn.functional as F

#RNN
#定义网络层__init__
super(RNNModel, self).__init__() #先调用父类nn.Module的__init__方法，初始化内部状态
self.embedding = nn.Embedding(vocab_size, embedding_dim)  # 把词的索引变成向量
self.rnn = nn.RNN(embedding_dim, hidden_dim, batch_first=True)  # 循环层，提取序列中的前后关联和时序特征
self.fc = nn.Linear(hidden_dim, output_size)  # 把隐藏状态映射到词表大小

#前向传播forward
x = self.embedding(x)
out, _ = self.rnn(x)#输出每个时间步的隐藏状态out。（用_忽略了最后一个时间步的隐状态）。
out = self.fc(out)
return out

#LSTM 和GRU结构完全一样，只是把nn.RNN换成了nn.LSTM，nn.GRU

#Bi-RNN（双向 RNN）
self.rnn = nn.RNN(embedding_dim, hidden_dim, batch_first=True, bidirectional=True)
self.fc = nn.Linear(hidden_dim * 2, output_size)
#bidirectional=True 让模型同时从前往后、从后往前各跑一遍序列，然后把两个方向的隐藏状态拼接起来
#所以全连接层的输入维度要变成 hidden_dim * 2。这样每个位置的表示既包含了"前文"信息，也包含了"后文"信息。

#训练一个RNN模型  torch.tensor转化成张量
sequence_data,target_data
#实例化模型
model = RNNModel(vocab_size, embedding_dim, hidden_dim, vocab_size)
#损失函数与优化器
criterion = nn.CrossEntropyLoss()
optimizer = optim.Adam(model.parameters(), lr=0.01)
#训练循环（Epoch Loop）
    model.train()  
    optimizer.zero_grad()          # 清空上一轮梯度
    output = model(sequence_data)  # 前向传播，形状 (batch, seq_len, vocab_size)
    loss = criterion(output.view(-1, vocab_size), target_data.view(-1))  # 计算损失
	#view:展平（flatten）为batch*seq_len；-1 的意思是"这一维的大小让 PyTorch 自动算"
    loss.backward()                # 反向传播求梯度
    optimizer.step()               # 用梯度更新参数
    if (epoch + 1) % 2 == 0:
        print(f'Epoch [{epoch+1}/{num_epochs}], Loss: {loss.item():.4f}')
        #item将PyTorch的单元素张量（Tensor）提取为普通的Python标量数值。    
#GPU 相关
torch.cuda.is_available()  # 检查是否有可用 GPU
model.cuda()   # 把模型参数搬到 GPU 上
model.train()  # 切换到训练模式（启用 Dropout、BatchNorm 的训练行为等）
model.eval()   # 切换到评估/推理模式

```

