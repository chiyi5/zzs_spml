一、**K-折交叉验证 (K-Fold Cross Validation)**

resampling on a limited data sample；避免划分的偶然性，产生Less Biased的评估结果
步骤：
随机打乱数据集（**Shuffle**），均分为 $k$ 个互相排斥的子集（**Folds**）。
进行 $k$ 次训练/验证循环：每次选择 1 折作为验证集，其余 $k-1$ 折作为训练集。
评估并记录每次得分，训练完成后**丢弃**模型，计算 $k$ 次评估得分的均值作为最终性能估计。

$k$ 值选择策略

| K 值                                                   | 特点                                           | 权衡                                                         |
| ------------------------------------------------------ | ---------------------------------------------- | ------------------------------------------------------------ |
| K 较小（如 K=3）                                       | 每份验证集较大，训练集较小                     | 计算快，但评估的模型和"用全部数据训练"的最终模型差异较大（偏差较大） |
| K 较大（如 K=10）                                      | 每份验证集较小，训练集较大，更接近真实训练规模 | 更准确，但要训练K次，计算成本高                              |
| K = N（样本总数），即 **留一法（Leave-One-Out, LOO）** | 每次只留1个样本做验证                          | 几乎无偏，但计算成本极高（要训练N次），只适合数据量很小的场景 |

```python
from sklearn.model_selection import GridSearchCV, cross_val_score
from sklearn.datasets import fetch_20newsgroups
#第一部分：数据准备
train_data = fetch_20newsgroups(shuffle=True, random_state=42, categories=groups)
vectorizer = CountVectorizer() 
X = vectorizer.fit_transform(train_data.data) 
y = train_data.target

#网格搜索（传统ML）
param_grid = {'alpha': [0.1, 0.5, 1.0]}
classifier = MultinomialNB()
	#多项式朴素贝叶斯：常用的文本分类模型，alpha是它的拉普拉斯平滑参数，用来避免某个词在训练集里没出现过导致概率为0。
grid_search = GridSearchCV(classifier, param_grid, cv=5)#默认为5
#GridSearchCV 会对 alpha 的三个候选值分别做5折交叉验证。
grid_search.fit(X, y)
best_classifier = grid_search.best_estimator_
	#best_estimator_ 是自动用全部训练数据、最优的 alpha重新训练好的一个模型，
	#GridSearchCV默认用的评分指标是分类器的score()方法，一般是accuracy（准确率）。
#交叉验证
cv_scores = cross_val_score(best_classifier, X, y, cv=5, scoring='f1_macro')#F1宏平均指标，默认为5
mean_cv_score = cv_scores.mean()
print(f'Mean Cross-Validation Score: {mean_cv_score}')

#在真正的测试集上评估
test_data = fetch_20newsgroups(subset='test', shuffle=True, random_state=42, categories=groups)
X_test = vectorizer.transform(test_data.data)
#注意：是 transform，不是 fit_transform，vectorizer在最开始已经用训练集fit过了，测试集必须用同一套词表去转换
y_test = test_data.target
predictions = best_classifier.predict(X_test)
f1 = f1_score(y_test, predictions, average='macro')#F1宏平均
print(f'Test Set F1 Score: {f1}')            
```

**grid_search.cv_results_**

| 列名                                      | 含义                                                         |
| :---------------------------------------- | ------------------------------------------------------------ |
| `mean_fit_time` / `std_fit_time`          | 该参数组合训练耗时的均值/标准差                              |
| `mean_score_time` / `std_score_time`      | 预测/打分耗时的均值/标准差                                   |
| `param_alpha`                             | 对应的 `alpha` 取值                                          |
| `params`                                  | 完整的参数字典，如 `{'alpha': 0.1}`                          |
| `split0_test_score` ~ `split4_test_score` | **5折交叉验证中每一折**在验证集上的得分（这里是 accuracy，因为没指定 `scoring`） |
| `mean_test_score`                         | 5折得分的平均值——这就是 `GridSearchCV` 用来排名、选最优参数的依据 |
| `std_test_score`                          | 5折得分的标准差，反映这个参数组合在不同数据划分下**表现是否稳定** |
| `rank_test_score`                         | 按 `mean_test_score` 排序的名次，1 是最好                    |

**二、 优化器**

优化器是用于调整神经网络权重与偏置以最小化损失函数的算法。

**1.随机梯度下降 (Stochastic Gradient Descent, SGD)**

GD：$\theta_{t+1} = \theta_t - \eta \nabla L(\theta_t), \qquad \nabla L(\theta_t) = \frac{1}{N}\sum_{i=1}^{N}\nabla \ell(\theta_t; x_i, y_i)$
每更新一次参数，都要用**全部N个训练样本**算一次梯度

SGD：$\theta_{t+1} = \theta_t - \eta \nabla \ell(\theta_t; x_i, y_i)$
每次选一批batch样本算梯度，立刻更新。
噪声大；需要更多次迭代才能收敛，收敛路径震荡，很难精确停在最优点。

**2.RMSProp 优化器 (Root Mean Square Propagation)**

给每个参数维护一个"历史梯度平方"的**指数加权移动平均**，梯度持续偏大的参数自动降低学习率，梯度持续偏小的参数自动提高学习率。$G_t = \beta G_{t-1} + (1-\beta)\big(\nabla L(\theta_t)\big)^2, \qquad\theta_{t+1} = \theta_t - \frac{\eta}{\sqrt{G_t}+\epsilon}\odot \nabla L(\theta_t)$
β（通常0.9）：决定"记多久以前的梯度"，β越大，记忆越长
$\epsilon$如$10^{-8}$：防止分母为0的小常数
$G_t$是**加权平均**，不是无限累加（这是相对**AdaGrad** 的改进，之前讲过），所以学习率不会随训练进行单调衰减到0

**3.Adam 优化器 (Adaptive Moment Estimation)**

原理：结合了**动量（Momentum）**与自适应学习率（RMSProp）策略
步骤：
①**一阶矩（动量项，管"方向"）**$m_t = \beta_1 m_{t-1} + (1-\beta_1)\nabla L(\theta_t)$
②**二阶矩（自适应项，管"步幅"，本质就是RMSProp） **$v_t = \beta_2 v_{t-1} + (1-\beta_2)\big(\nabla L(\theta_t)\big)^2$
③**偏差修正**（训练刚开始时$m_t$,$v_t$ 因为初始值是0会被系统性低估，需要修正）$\hat{m}_t = \frac{m_t}{1-\beta_1^t}, \qquad \hat{v}_t = \frac{v_t}{1-\beta_2^t}$
④**更新参数**$\theta_{t+1} = \theta_t - \frac{\eta}{\sqrt{\hat{v}_t}+\epsilon}\hat{m}_t$

**三、 损失函数 (Loss Functions)**

**1.回归任务**

（1）均方误差 (**Mean Squared Error**）$L_{MSE} = \frac{1}{N}\sum_{i=1}^{N}(y_i - \hat y_i)^2$
特点：因为有平方， **对异常值（outlier）非常敏感**；
	   平滑的凸函数，梯度计算简单$\frac{\partial L}{\partial \hat y_i} = 2(\hat y_i - y_i)$，梯度和误差大小成正比，模型更会纠正大误差

（2）平均绝对误差 (**Mean Absolute Error**)$L_{MAE} = \frac{1}{N}\sum_{i=1}^{N}|y_i - \hat y_i|$
特点：误差和惩罚是**线性关系**，**对异常值不那么敏感**；
	    在 $\hat y_i = y_i$处（误差为0的地方）绝对值函数**不可导**，梯度计算和优化在这一点附近不够平滑

（3）Huber Loss —MSE 和 MAE 的折中$L_{Huber} =  \begin{cases} \frac{1}{2}(y-\hat y)^2 & |y-\hat y| \le \delta \\ \delta \cdot(|y-\hat y| - \frac{1}{2}\delta) & |y-\hat y| > \delta \end{cases}$
误差小的时候（在阈值 $\delta$以内），表现得像MSE；误差大的时候（超过阈值$\delta$，很可能是异常值），切换成像 MAE 一样的线性惩罚，不会被进一步放大。是工程实践中处理带噪声回归数据的常用选择。

**2.分类任务**

二分类交叉熵 (Binary Cross Entropy, BCE)

$$L_{BSE}= -\frac{1}{N} \sum_{i=1}^{N} \left[ y_i \log(\hat{y}_i) + (1 - y_i) \log(1 - \hat{y}_i) \right]$$

多分类交叉熵 (Categorical Cross Entropy, CCE)

多分类是 BCE 的推广，配合之前讲过的 **softmax** 输出一起使用：$$L_{CCE} = -\frac{1}{N} \sum_{i=1}^{N} \sum_{c=1}^{C} y_{i,c} \cdot \log(\hat{y}_{i,c})$$
参数:
C：类别总数
$y_{i,c}$：第i个样本在类别c上的真实标签，采用 **one-hot 编码**（真实类别对应位置是1，其余全是0）
$\hat y_{i,c}$：模型（经过softmax后）预测该样本属于类别c的概率
由于one-hot 编码，$L_{CCE}^{(i)}=-\log(\hat{y}_{i,c^*})$,$c^* $是该样本的真实类别

| 任务类型                                   | 输出层激活函数      | 推荐损失函数                     | 常用 criterion                                               |
| ------------------------------------------ | ------------------- | -------------------------------- | ------------------------------------------------------------ |
| 回归（**无明显异常值**）                   | 无（线性输出）      | MSE                              | `nn.MSELoss()`                                               |
| 回归（有异常值）                           | 无（线性输出）      | MAE 或 Huber Loss                | `nn.L1Loss()`                                                |
| 二分类                                     | sigmoid 0/1         | 二元交叉熵 (BCE)                 | `nn.BCELoss()` 或 <br />`nn.BCEWithLogitsLoss()`内部自带sigmoid，更稳定 |
| 多分类（**互斥**，如语言模型预测下一个词） | softmax             | 交叉熵 (Cross-Entropy)           | `nn.CrossEntropyLoss()`                                      |
| 多标签分类（不互斥，一个样本可属于多类）   | 每个类别独立sigmoid | 对每个类别分别算BCE，再求和/平均 |                                                              |

**核心超参数配置**

**Learning Rate ($\alpha$)**：控制每一步优化的跨度。过大fast convergence 但overshoot the optimal weights和**oscillate**震荡 or diverge.发散。过小收敛极慢。常见取值范围在 $0.1 \sim 0.0001$ 之间。**grid search**

**Batch Size**：每次迭代使用的样本数。大 Batch Size 训练快但可能陷入局部极小；小 Batch Size 噪声大但有助于跳出局部最优。
常见取值：32、64、128 是最常见的起点。batch size 和学习率通常需要一起调——直觉上，batch size越大，单步梯度估计越准确（噪声越小），可以适当**放大学习率**来加快收敛。

**Epochs & Early Stopping**：Epoch 表示完整遍历一次训练集。使用 **Early Stopping** 监测验证集指标，当性能停滞halted $p$ 次后提前终止训练并恢复最佳权重，防止过拟合。

梯度截断 (Gradient Clipping) ： RNN / LSTM 中的**梯度爆炸 (Exploding Gradients)** 
（1）按值截断 (Clipping by Value)：限制梯度元素在 $[-c, c]$ 区间内。破坏了梯度的方向。
（2）**按范数截断 (Clipping by Norm)**：$$\hat{g} = \frac{\text{clip\_value}}{\|g\|} \cdot g,\|g\|=\sqrt{\sum_i g_i^2} $$，只压缩步子的大小，不改变方向

**正则化技术 (Regularisation)**：解决过拟合。
（1）Dropout (随机丢弃)
训练阶段：每次迭代以概率 $p$（如 $0.5$）随机将神经元输出置零，防止神经元共适应（**Co-adaptation**）。
如果不加Dropout，网络里的神经元很容易形成**过度依赖**的关系——这种"抱团"关系在训练集上可能效果不错，但泛化能力很差（
测试阶段：关闭 Dropout，使用全网神经元进行前向推理。
（2）Weight Decay(权重衰减) 
在原始损失函数上，加一项**惩罚权重大小**的项：$L_{total} = L_{original} + \lambda \cdot R(\theta)$
λ：正则化系数，控制惩罚力度；
R(θ)：正则化项，L2正则化$R(\theta) = \sum_i \theta_i^2$  L1正则化$R(\theta) = \sum_i∣θi∣$





## 代码

```python
from sklearn.model_selection import KFold
import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.data import DataLoader, TensorDataset
#1. 模型结构：LSTMClassifier
#2. 超参数定义
device = 'cuda' if torch.cuda.is_available() else 'cpu'
vocab_size = len(vectorizer.get_feature_names_out())  # 词表大小 = 27427
embedding_dim = 100
hidden_dim = 128
output_dim = len(np.unique(y))
batch_size = 8
training_epochs = 3
patience = 3  # 早停忍受轮数：连续 3 轮验证集 loss 没有降低则停止
#5折交叉验证（5-Fold Cross-Validation）
#（1）交叉验证切分
kf = KFold(n_splits=5, shuffle=True, random_state=42)
for i, (train_index, val_index) in enumerate(kf.split(X)):
    X_train, X_val = X[train_index], X[val_index]
    y_train, y_val = y[train_index], y[val_index]
#（2）数据转换与 DataLoader 构建
#将 sparse matrix/numpy array 转为 PyTorch Tensor张量格式
X_train_tensor = torch.tensor(X_train.toarray(), dtype=torch.long)
y_train_tensor = torch.tensor(y_train, dtype=torch.long)
X_val_tensor、y_val_tensor 
#把特征张量和标签张量配对打包成一个数据集对象。
train_data = TensorDataset(X_train_tensor, y_train_tensor)
#批量取出（Batch），打乱（Shuffle），（可选）并行加载 这些绑定好的样本
train_loader = DataLoader(train_data, batch_size=batch_size)
val_data、val_loader	
#（3）模型重置   
model = LSTMClassifier(vocab_size, embedding_dim, hidden_dim, output_dim).to(device)
criterion = nn.CrossEntropyLoss()#多分类CCE
optimizer = optim.Adam(model.parameters(), lr=1e-3)#parameters：所有需要训练的参数，默认学习率就是1e-3
#Early Stopping 状态变量
best_val_loss = float("inf")#loss值初始化成正无穷大
patience_counter = 0#记录连续多少个epoch验证集loss没有改善。
best_f1 = 0.0#记录目前为止最好的验证集F1分数
#(4)循环训练并评估
    model.train()
    train_loss = 0.0
    for data, target in train_loader:#内层循环,遍历train_loader里的每一个batch。
        optimizer.zero_grad()
        output = model(data.to(device))
        loss = criterion(output.to(device), target.to(device))
        loss.backward()
        # 梯度裁剪 (Gradient Clipping)
        torch.nn.utils.clip_grad_value_(model.parameters(), clip_value=0.5)#强制限制在[-0.5,0.5]
        #parameters, clip_value为必填项, foreach=None，字符串可以做float() 类型转换的容错处理所以'0.5'也可以
        optimizer.step()
        
    model.eval()#切换到评估模式（关闭 dropout、固定 BatchNorm 统计量）
    with torch.no_grad():#评估时不需要计算梯度，省内存加速
        for data, target in val_loader:
            data, target = data.to(device), target.to(device)
            output = model(data)
            loss = criterion(output, target)
        	val_loss += loss.item()
            
            _, predicted = torch.max(output, 1) # 取预测得分最高的类别index,predicted就是模型预测的类别标签
            preds.extend(predicted.detach().cpu().numpy())#预测结果
            truth.extend(target.cpu().numpy())#真实标签
            
        avg_val_loss = val_loss / len(val_loader)
        epoch_f1 = f1_score(truth, preds, average="macro") 
		print(f"Epoch {epoch+1:02d} | Val Loss: {avg_val_loss:.4f} | Val F1: {epoch_f1:.4f}")
  		# Early Stopping 判断
        if avg_val_loss < best_val_loss:
            best_val_loss = avg_val_loss
            best_f1 = epoch_f1
            patience_counter = 0
        # 可选：在此处保存最佳权重 torch.save(model.state_dict(), f'best_model_split_{i+1}.pt')
        else:
            patience_counter += 1
            if patience_counter >= patience:
            print(
                f"Early stopping triggered at Epoch {epoch+1}. Best Val Loss:"
                f" {best_val_loss:.4f}"
            )
            break

    f1_scores.append(best_f1)
    print(f"Split {i+1} Best F1 Score: {best_f1:.4f}")
       
# 输出 5 折交叉验证总成绩
print(
    f"5-Fold CV Mean F1 Score: {np.mean(f1_scores):.4f} ±"
    f" {np.std(f1_scores):.4f}"#标准差
)

        
#（5）测试
X_test_tensor,y_test_tensor
test_data,test_loader
model.eval()
with torch.no_grad():
    ...
    for data, target in test_loader:
        output = model(data.to(device))
        _, predicted = torch.max(output, 1)
        preds.append(predicted.detach().cpu().numpy())
        truth.append(target.cpu().numpy())
    f1 = f1_score(np.concatenate(truth), np.concatenate(preds), average='macro')#concatenate将这些小Batch数组压平拼接成一个一维的长数组，代表整个验证集中所有样本的真实标签和预测标签。
    print(f'F1 score: {f1}')
    
```





