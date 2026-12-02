# EE6102 Final 复习资料

> **标记说明**
> - **🆕必考**：2026-S1 Revision 相比 2025-S2 **新增**的考点（新增内容必考）。
> - **🔥必考**：往年 6 张试卷中考过 5–6 次的考点。

---

## 1. Cyber Security Goals（P1-8–13，P4-16，P6-49）

| Goal | 含义 | English definition（课件原文） | 用什么实现 |
|---|---|---|---|
| **Confidentiality** 机密性 | 防止数据被未授权**读取/泄露** | Protection of data from unauthorized disclosure | **Encryption**（对称/非对称加密） |
| **Integrity** 完整性 | 防止数据被未授权**修改** | Assurance that data received is as sent by an authorized entity | **Hashing**、digital signature |
| **Authentication** 认证      | 确认对方确实是其声称的身份    | Assurance that communicating entity is the one claimed       | Password、biometrics、**digital signature** |
| **Non-repudiation** 不可否认 | 防止通信一方事后否认          | Protection against denial by one of the parties in a communication | **Digital signature**（用私钥签名）         |

**Availability** 可用性  合法用户能持续访问资源  Resource accessible/usable  抗 DoS、备份、冗余

**Privacy** 隐私  某些参与方身份不暴露给他方；交易不可追踪  The identity of some parties is not revealed to other parties  加密、匿名机制（P6-49）

**易混辨析**

- Confidentiality vs Integrity：防止被**看到** vs 防止被**改动**。
- Authentication vs Non-repudiation：确认**你是谁** vs 事后**不能抵赖**。
- 数字签名提供 Authentication + Integrity + Non-repudiation，但**不**提供 Confidentiality（要另外加密）。

**English answer points（Revision Q9）**

- *Authentication*: assures that the message and communicating parties are authentic. With a digital signature the sender is authenticated; since the private key is kept secret, it is better for online authentication than a password.
- *Confidentiality*: people cannot read sensitive information. Cryptography keeps the message confidential between sender and receiver.
- *Integrity*: attackers cannot change or destroy information, either stored on a computer or travelling across a network. Hashing/cryptography protects integrity.
- *Non-repudiation*: prevents the sender or receiver from denying that communication took place. Achieved with a digital signature: the sender cannot deny, because the message was signed with his/her private key.

---

## 2. Attacks、Attackers 与 Malware（P1-37–43、P1-91–96）

六类 Cyber Attacks（P1-38）

| Attack | 核心 | 主要破坏 |
|---|---|---|
| Malware Attack | 恶意软件 | C / I / A |
| Social Engineering（Phishing） | 欺骗人交出凭据/点链接 | C |
| Man-in-the-Middle (MITM) | 攻击者插入双方通信中间，劫持会话（又称 eavesdropping attack） | C、I |
| Denial of Service (DoS/DDoS) | 流量耗尽资源 | A |
| SQL Injection | 在网站输入框注入恶意 SQL，查看/修改/删除数据库表 | C、I |
| Password Attack | 猜测/破解口令 | 认证 → C/I/A |

Malware：Virus、Worm、Trojan、Ransomware（P1-39–40）
传播途径：点击 suspicious 链接、下载附件、插入infected USB。

| 类型 | 课件定义 | 关键词 |
|---|---|---|
| Virus | **Malicious** program that replicates itself and infects computers, but needs a host to travel | **需要宿主** |
| Worm | Replicates like a virus but doesn't require a host | 自主传播 |
| Trojan | Disguises itself as legitimate software, but may install adware, keylogger or open a backdoor | 伪装 |
| Ransomware | Blocks access to key components until you pay (normally in Bitcoin); sometimes no access even after payment | 勒索 |
| Botnet | Network of computer zombies (bots controlled by a master); used for DoS, cracking passwords, spam; hard to trace | 僵尸网络 |

Attackers

| 类型 | 特点 |
|---|---|
| White Hat | 经授权测试、修补漏洞 |
| Black Hat | 未经授权、恶意攻击 |
| Gray Hat | 未经授权发现漏洞，但会通知所有者 |
| **Script Kiddie** | "hackers in training"，用别人写好的工具 |
| **Insider**   | 组织内部人员；原因：greed、malice、carelessness；难预测 |

攻击动机：Financial gain、espionage、revenge、cyber warfare。

---

## 3. Available Protections（防护措施）🔥

提纲列出的防护措施，以及每项在课件里的出处和作用：

| Protection | 作用 |
|---|---|
| **Cryptography** | 加密 → Confidentiality；哈希 → Integrity；数字签名 → Authentication/Non-repudiation |
| **Firewalls** | 按 firewall policies 过滤进出流量，挡住未授权访问 |
| **Software updates** | 修补漏洞（Equifax 就是没打补丁被攻破） |
| **Strong passwords** | 长度 + 大小写 + 数字 + 符号，不重复使用 |
| **Two-factor authentication (2FA/MFA)** | 密码被猜中仍需第二步验证 |
| **Regular backup** | 被勒索/破坏后可恢复，保 Availability |
| **Regular security training** | 帮员工识别钓鱼等威胁（人是最薄弱环节） |
| **Enforcement of policies** 🆕必考 | **Written policies are useless without compliance**——必须有沟通、访问控制、监控审计和违规后果 |

### **Policy Enforcement 四种方式（P3-9）**🆕必考

1. **Communication**：让每个员工明白自己的安全责任，配合培训。
2. **Access Controls**：只让授权用户访问系统和数据（认证、授权、MFA）。
3. **Monitoring and Auditing**：定期监控和审计，发现违规。
4. **Consequences**：违规要有处罚，否则员工会认为"做了也没事"。

**English answer points**

- No single control is enough; use layered security (defense in depth): cryptography, firewalls, timely software updates/patching, strong passwords with 2FA, and regular backups.
- Humans are the weakest link, so regular security training helps employees identify phishing and other threats.
- Written policies are useless without compliance: they must be communicated, enforced through access controls, monitored/audited, and backed by consequences for violations.

---

## 4. Authentication：Password 与 Biometrics🆕必考

### 4.1 Password：优缺点与政策

**Advantages**：成本低、易实现；**可更换（revocable）**；用户熟悉。

**Disadvantages**：容易忘记；用户倾向于选弱密码、重复使用；可被攻击

**Password policies / 防护（P1-58–59）**

- Strong alphanumeric passwords with special characters
- 不要多个账户用同一密码
- 定期更换（课件建议每 90 天）
- 不公开 password hints
- **Account lockout**：连续失败 X 次（如 5 次）锁定
- **Rate limiting**：每次失败后延迟下一次尝试
- **MFA/2FA**
- **IP blacklisting**

### 4.2 计算：破解密码要多久（含 Botnet）

$$\text{Combinations}=(\text{Charset size})^{\text{Length}}$$

$$\text{Time}=\frac{\text{Combinations}}{\text{Cracker rate (tries/s)}}$$

$$\text{With Botnet: } \text{Time}=\frac{\text{Combinations}}{\text{rate}\times\text{number of bots}}$$

**Example 1（P1-55）**：6 位纯数字 PIN，字符集 10。
$10^6=1{,}000{,}000$ 种；速率 500,000/s → **2 seconds**。

**Example 2（P1-56）**：95 个可打印 ASCII 字符，长度 10，速率 $6.4\times10^6$/s。
$95^{10}\approx6\times10^{19}$；$6\times10^{19}/6.4\times10^6\approx9.4\times10^{12}$ s ≈ **300,000 years**。

**Example 3（P1-57，含 Botnet）**：102 个字符，长度 16，速率 $400\times10^6$/s。
$102^{16}\approx1.37\times10^{32}$；$1.37\times10^{32}/4\times10^{8}\approx3.42\times10^{23}$ s
$\div(60\times60\times24\times365)\approx108\times10^{14}$ years
**With 1,000,000 bots**：$108\times10^{14}/10^6=\mathbf{10.8\times10^{9}}$ **years**

**换算提示**：1 年 = 60×60×24×365 = 31,536,000 s。Botnet 让时间**按 bot 数量成比例缩短**——这就是为什么 Botnet 能用来破解密码。

### 4.3 为什么 ATM 4–6 位 PIN 也安全？（Revision Q8）

- 普通密码可以自动化输入，系统若无限制可无限次尝试；攻击者控制数百万台被入侵电脑，坐在家里几秒内就可能破解。
- ATM PIN 必须手动输入，速度很慢；输错三次卡被吞。
- 攻击者必须亲自到 ATM 机前，被抓到会受当地法律惩罚。
- English: ATM PINs must be entered manually (slow), the card is retained after three failed attempts, and the attacker must be physically present and risks being caught and punished, so a short PIN is still safe; online passwords can be attacked automatically by botnets from anywhere.

### 4.4 Biometrics：Face、Fingerprint、Iris 优缺点

**三类认证因素**：Something you **know**（密码）/ **have**（token）/ **are**（生物特征）。

**三种生物识别对比**

| | Fingerprint（P3-28–29） | Iris（P3-33–34） | Face（P3-37–45） |
|---|---|---|---|
| 原理 | 脊线/谷线、**minutiae** 细节点 | 瞳孔周围彩色区域的纹理；**被认为最准确** | 眼距、鼻宽、眼窝深度、颧骨、下颌线等距离与角度 |
| Advantages | **Low cost and fast**；易集成易用；non-invasive | **High accuracy**（FAR/FRR 很低）；**non-intrusive**（1–3 英尺外采集）；**unique and stable**（终生不变） | 用户熟悉拍照；**可远距离、无接触**；可用于自动识别 |
| Disadvantages | **Easier to steal**（摸过的东西都留下）；可做高质量**假指纹（gelatin）**；受环境/脏污/伤口影响；**被盗无法重置** | **Not easy to use**；系统集成复杂；**cost 高**；光线、眼睑、睫毛影响图像；**高清打印图或隐形眼镜可欺骗**；大数据库匹配效率 | **不如指纹准确**；受光照、姿态、表情影响；**可被照片/模型欺骗** |

### 4.5 能否用 Biometrics 取代 Password？

**课件结论（P3-53）**：**Biometrics can enhance, but not replace, passwords.** 生物识别方便、多一层安全，但不是万无一失，最好**与密码一起使用（alongside, not in place of）**。

**Biometrics vs Passwords（P3-52）**
| Factor | Biometrics | Passwords |
|---|---|---|
| Security | High (hard to steal) | Moderate (can be guessed) |
| Convenience | High (no need to remember) | Low (easy to forget) |
| **Revocability** | **No** | **Yes** |
| Spoofing | Possible with effort | Easy with leaks |
| Cost | High | Low |

**Challenges（为什么不能完全取代）**
1. **Non-revocability**：密码泄露可以改，指纹/人脸泄露后**永远无法更换**。
2. **Spoofing / Presentation attacks**：明胶假指纹、打印虹膜、照片/3D 面具。
3. **Biometric system attacks（P3-50）**：Presentation attack；Sensor output interception（截获模板重放）；Reference/database attack（窃取或篡改模板库）；**Enrollment** 被攻破（攻击者以自己的生物特征注册成合法用户）；**Insider threats**。
4. **Privacy**：生物数据是敏感个人数据，数据库泄露后果严重。
5. **Errors**：FAR/FRR 不可能同时为零；FTE（无法注册）；受伤病、年龄、外貌、行为影响。
6. **Cost**：传感器和系统成本高。

**Role of AI / Deepfake**
- **AI 正面作用（课件 P3-29、P3-53）**：AI/ML 可以**增强特征提取和 spoof detection（活体检测）**，提高准确率、降低误差率；CNN/FaceNet/ArcFace 等深度学习模型更稳健。
- **AI 负面作用（课件 P1-51：2026 年 Deepfakes 被广泛用于语音/视频身份验证欺骗）**：生成式 AI 可以制作逼真的 **deepfake 人脸视频和合成语音**，用来欺骗人脸识别和声纹识别，让 spoofing 门槛大大降低。
- **结论**：AI 让攻防双方都更强，进一步说明生物识别应作为 **MFA 的一个因素**，与密码/token 组合，而不是单独替代密码。

**English answer points**
- Biometrics offer convenience and an additional layer of security, but they are not foolproof.
- Unlike passwords, biometrics cannot be changed (non-revocable); once stolen they are compromised permanently.
- They are susceptible to spoofing (gelatin fingerprints, printed iris images, photos/3D masks), and AI-generated deepfakes of face and voice make spoofing easier.
- Other challenges: privacy concerns, attacks on sensors/templates/enrollment, insider threats, FAR/FRR errors, cost.
- AI can also help by improving liveness/spoof detection.
- Conclusion: **biometrics can enhance, but not replace, passwords**; they are best used alongside passwords in multi-factor authentication.

---

## 5. Firewalls（P5-40–84）

### 5.1 定义与工作原理
- **Firewall**：monitors and filters incoming and outgoing network traffic based on an organization's previously established **security policies**
- Firewall 只**丢弃并记录可证明是攻击的包**（drop and log provable attack packets）；不能证明是攻击的包会被放过，所以**有些攻击包能穿过防火墙**。

### 5.2 Firewall Policies
- **规则匹配（First-match）**：从上往下逐条匹配，**第一条匹配的规则决定动作**；最后一条通常是 **Any-Any-Deny（默认拒绝）**。

| Rule | Source IP | Destination IP | Port | Action |
|---|---|---|---|---|
| 1 | 192.168.1.0/24 | Any | 80 | Allow |
| 2 | Any | 10.0.0.5 | 22 | Deny |
| 3 | Any | Any | Any | Deny |

- Src 192.168.1.25 → Dst 8.8.8.8 : 80 → Rule 1 → **Allow**
- Src 172.16.5.10 → Dst 10.0.0.5 : 22 → Rule 2 → **Deny**
- Src 192.168.1.30 → Dst 10.0.0.5 : 443 → Rule 1、2 端口不匹配 → Rule 3 → **Deny**

### 5.3 Firewall 优缺点
| Advantages | Disadvantages / Limitations |
|---|---|
| Enhanced security：Blocks unauthorized access and known attacks | Performance impact：slow down the network |
| Traffic filtering：可以控制哪些packets 能进入 | **Complex configuration：需要专业知识** |
| Logging & alerts：记录可疑活动 | No protection against **insider threats** |
| | Bypass risk：tunneling、 encrypted traffic |
| | social engineering人; **zero-day exploits** |

### 5.4 四种 Firewall 类型  
| **类型** | **工作方式** | **Advantages** | **Limitations** |
|---|---|---|---|
| Packet Filtering（Static） | 检查source IP、destination IP、port of the packet header | Fast,  low cost；可挡spoofed IP addresses | deep inspection；isolation |
| Stateful Packet Inspection (SPI) | 用 state table 记录连接；allow  connection started from inside | 安全且低成本；几乎所有边界防火墙都用 SPI | consumes resources；overwhelmed by DoS attacks；挡不住应用层攻击 |
| Proxy（Application Gateway） | **intermediary**：make the request on the user's behalf | fully understand the application **protocol**-secure，audit | Slow；least flexible；代理本身暴露exposed在高风险区域 |
| Next-Generation (NGFW) | 传统防火墙(Filter, SPI) + intrusion prevention (IPS) + deep packet inspection (DPI) + application awareness | most advanced | More expensive；still cannot stop zero-day attacks |

**安全性越高，Performance/速度越低，需要权衡。**

### **5.5 Firewall Architectures**
**最佳架构取决于：网络目标、组织的实施能力、预算。**

| **架构** | **描述** | **优缺点** |
|---|---|---|
| Packet Filtering Router | the packet-filtering router | 简单；缺乏审计和强认证 |
| Screened Host / Single Host | 包过滤路由器 + 应用代理 **bastion** host | pre-screen预筛选减轻代理负担；防火墙compromise就全失守，bastion host thoroughly secured. |
| **Dual-Homed** Host | 防火墙有两块网卡，一块接 Internet，一块接内网；提供 **NAT** | 更安全:内网真实地址隐藏；仍是单点故障**single point of failure** |
| **Screened Subnet (DMZ)** | 两道防火墙之间形成 **DMZ（非军事区）**，放 Web Server 等对外服务 | 三层防御；外部路由器只向 Internet 公布 DMZ，内网对 Internet 不可见；内部路由器只向内网公布 DMZ，内部系统不能直接路由到 Internet |

### **5.6 计算：Firewall Throughput⭐**

**$$\boxed{\text{Required pps}=\frac{\text{Link bandwidth (bits/s)}}{\text{Packet size (bytes)}\times8}}$$**

**然后比较：Firewall capacity ≥ Required pps → 能处理；否则不能。**

- **Example 1：容量 200,000 pps，包 1000 bytes，链路 1 Gbps。**
  **$1{,}000{,}000{,}000/(1000\times8)=125{,}000$ pps；200,000 ≥ 125,000 → Can handle。**
- **Example 2：容量 100,000 pps，其余相同 → 100,000 < 125,000 → Cannot handle。**

---

## 6. DoS / DDoS（P1-61–86）🆕必考

### 6.1 基本概念
- **DoS**：攻击者向系统、服务器或网络灌入大量流量，耗尽资源和带宽或使系统崩溃，合法请求得不到处理（网站关闭或变慢）。破坏 Availability。
- **DDoS**：攻击者利用多台被控制的系统（通常是 Botnet）同时发起 DoS。
- 三类 DDoS：
  - Volume-based：用大流量占满带宽（Ping/ICMP flood、UDP flood）
  - Protocol attacks：攻击网络层（SYN flood）
  - Application layer：耗尽 Web 服务器资源（HTTP GET/POST flood）

### 6.2 SYN Flood Attack
TCP three-way handshake：Client → SYN → Server → SYN/ACK → Client → ACK → 连接建立。

SYN flood 过程
1. 攻击者发送大量 SYN 包，通常使用伪造的 IP 地址（spoofed IP）。
2. 服务器对每个请求回复 SYN/ACK，并保留一个打开的端口/连接等待响应。
3. 最后的 ACK 永远不会到来（伪造的 IP 根本不会回复），攻击者却不断发送新的 SYN。
4. 每个 SYN 都让服务器暂时维持一个半开连接；所有可用端口用完后，服务器无法正常工作。

English answer（Revision Q7）：In a TCP SYN flooding attack, an attacker uses bots to flood a server with TCP connection-opening (SYN) requests. The server reserves a certain amount of capacity each time it receives a SYN segment and waits for the final ACK, which never arrives. Flooding a server with SYN segments causes it to run out of resources and crash or be unable to accept valid requests. A strong enough SYN flood can shut down an entire network.

### 6.3 Use of Spoofed IP
- Classic ping flood 中，如果用真实源地址：① 攻击者身份暴露，可能被追究法律责任；② 受害者会回应攻击者自己，流量也打到攻击者身上。→ 所以通常使用伪造地址（spoofed address）。
- 现代 Botnet 攻击中，攻击者很少需要伪造 IP，而是依赖大量未伪造的 bots 打满目标容量。
- Smurf attack：用伪造的受害者 IP 向广播地址发送 ping，放大响应流量打向受害者。
- 补充：Static packet filtering firewall 可以挡住伪造 IP 的包（P5-58）。

### 6.4 为什么 DDoS 难以阻止？
1. 流量来自成千上万个分布式来源（Botnet），不像单一来源那样可以直接封 IP；Bot 的 IP 是真实设备，难以和合法用户区分。
2. 伪造 IP 让源头难以追踪，也难以按源过滤。
3. 攻击流量看起来像合法流量（如 HTTP GET、普通 ping），难以区分。
4. 流量可能在到达目标前就堵满上游链路，目标处的防火墙来不及过滤——这就是 P1-85 "Where do you filter?"（near source / network core / near target / multiple places）的问题。
5. Botnet 不易追踪（P1-41：hackers use Botnet … without being traced），IoT 设备（Mirai）让 bot 数量巨大。
6. 攻击规模持续增长（Tbps 级），超过单一组织的带宽。
7. 若完全禁用 ICMP，正常 ping 也无法工作（P1-66），防御会伤到合法功能。

**检测和防御方法**

Traffic analysis（流量分析）; Warning signs（预警信号）; ICMP flood detection; IDS（入侵检测系统）

| 检测方法                     | 解释                                                         |
| ---------------------------- | ------------------------------------------------------------ |
| Traffic analysis（流量分析） | 持续监控流量，找出异常的模式，比如某类包突然暴增、大量请求来自同一地区 |
| Warning signs（预警信号）    | 网络突然变慢、网站间歇性打不开。出现这些迹象时要立即采取行动 |
| ICMP flood detection         | 防火墙检测到 ICMP 包数量异常高时，自动拦截                   |
| IDS（入侵检测系统）          | 检测异常的流量量级，如 Snort、Suricata                       |

| 防御方法                                       | 解释                                                         |
| ---------------------------------------------- | ------------------------------------------------------------ |
| Rate limiting（限速）                          | 限制每秒响应的请求数，比如每秒最多回复多少个 ping，超出就丢弃 |
| Firewalls / ACLs                               | 丢弃来自不可信来源的流量，比如直接屏蔽外部 ICMP 包           |
| **Cloud DDoS protection（云端防护）** 最有效的 | 把防护**外包**给云服务商（Cloudflare、Akamai、AWS Shield、NETSCOUT）。它们的带宽远大于单个组织，能在流量到达你之前先吸收、过滤掉 |
| Incident response plan（事件响应计划）         | 事先制定计划和检查清单，确保团队和数据中心知道被攻击时怎么做 |
| 修补系统                                       | 课件提到攻击常利用开放的 ICMP 响应、没有 DoS 防护、过时的操作系统这些弱点 |

### 6.5 计算：发动 DoS 需要多少包？

$$\boxed{\text{Packets/s}=\frac{\text{Link speed (bits/s)}}{\text{Packet size (bits)}}}$$

单位换算（注意 Revision 例题的约定）
- 链路：1 Mbps = $10^6$ bits/s，1 Gbps = $10^9$ bits/s（十进制）
- 包大小：K = 1024；bytes × 8 = bits；"word (16-bit)" × 16 = bits

| 例题 | 包大小（bits） | 链路 | Packets/s |
|---|---|---|---|
| P1-68 | 500 bytes = 4000 | 1.5 / 2 / 10 / 100 Mbps | 375 / 500 / 2500 / 25000 |
| Revision P9 | 1K word (16-bit) = 1024×16 = 16,384 | 50 / 100 Mbps | 3051.75 / 6103.5 |
| Revision Q7 | 256K bytes = 256×1024×8 = 2,097,152 | 500 Mbps | 238.42 |
|  | 512K bytes = 512×1024×8 = 4,194,304 | 5 Gbps | 1192.09 |

**Impact of packet size 与 link speed**

- Link speed ↑（包大小不变）→ 所需包数 ↑：链路越快带宽越大，要填满它就得发更多包。
- Packet size ↑（链路不变）→ 所需包数 ↓：每个包承载更多比特，较少的包就能占满带宽。
- 两者同时变化时（Q7）：要看比值——链路快 10 倍、包大 2 倍 → 包数约增加 5 倍。
- English: The faster the link, the greater the number of packets required, because higher speed offers larger bandwidth and more packets are needed to fill it. Larger packets reduce the number of packets required. The actual number depends on both packet size and link speed.
- 答题时写出假设（Q4 要求 "state your assumptions"）：如 K = 1024；Mbps 取 $10^6$；忽略包头开销；攻击要占满整条链路带宽才算成功。

**Role of Botnet**

- Botnet = network of computer zombies controlled by a master。
- 作用：发动 DDoS（汇集大量 bot 的带宽，超过受害者带宽）、破解密码（分摊尝试次数）、发垃圾邮件；且不容易被追踪。
- 在 DoS 计算题中：所需的总包速率可以分摊到多个 bots，每个 bot 只需发送一小部分。

---

## 7. Cyber Security Planning：Risk Management 与 Compliance🆕必考

### 7.2 Risk Management Process：Identify → Assess → Mitigate → Monitor  

| Step | 内容（课件依据） |
|---|---|
| 1. Identify | 识别所有访问数据的信息系统、资产和网络（P2-53） |
| 2. Assess（含 Analyze） | 审查数据、评估每类风险的等级；Risk = Likelihood of breach × Impact or cost（P2-53）；用 risk score 量化 |
| 3. Mitigate | 设定容忍度：mitigate、transfer、refute 或 accept 风险（P2-53）；设置 controls：encryption、firewalls、password policies、cyber insurance（transfer）、employee training、incident response plan、access control、patch management（P2-54） |
| 4. Monitor | 持续监控合规计划，随着新法规出现或政策更新调整；出事时快速补救（P2-55） |

English answer points: Identify assets/systems/networks that access data → Assess the risk level of each (likelihood × impact) → Mitigate by setting controls, or decide to transfer/accept the risk → Continuously monitor and respond quickly.

### 7.3 计算：Risk Score（P2-57，Revision Q11）

$$\boxed{\text{Risk Score}=\text{Threat Likelihood (TL)}\times\text{Vulnerability Level (VL)}\times\text{Asset Value (AV)}}$$

每项按 1–5 打分 → 范围 1–125，分数越高风险越大。

Revision Q11：TL = 5，VL = 2，AV = 4
Risk = 5 × 2 × 4 = 40。按题目给的区间（1–29 Low，30–59 Medium，60–125 High）→ Medium risk。

解释结果的写法：说明分数落在哪个区间 → 指出主要贡献因素（如 TL 很高说明威胁很可能发生）→ 建议相应行动（Medium：在合理时间内采取 controls 降低风险；High：优先立即处理）。

### 7.4 Compliance：为什么需要合规？（P2-51–56） 
- 定义：adhering to laws, regulations, and standards designed to protect data, systems, and networks from cyber threats。
- Why needed：没有组织能完全免受攻击；数据泄露会损害声誉和财务；泄露引发的法律诉讼越来越多；中小企业是"低垂的果实"，常被当作目标。
- Benefits：Protects reputation；Maintains customer trust；Builds customer confidence and loyalty；帮助识别、准备应对数据泄露；改善安全态势；保护知识产权（商业秘密、产品规格、代码），带来竞争优势。

Compliance 如何留住忠诚客户？（Revision Q12）

- English: Compliance builds trust by ensuring a business protects customer data, respects privacy, and follows fair trade laws. When customers see that a company consistently meets industry regulations and ethical standards, they feel safe doing business with it. This sense of security and reliability directly fosters long-term brand loyalty.

---

## 8. DLM Model（Digital Liability Management，P3-10–13）

DLM，又称 "The Intersection of Policy and Technology"，关注政策与技术的交叉点，以及两者如何共同应对网络世界的关键威胁。

### Four Tiers of Defense
| Tier | 内容 |
|---|---|
| Tier 1 | Senior management commitment and support |
| Tier 2 | Acceptable-use policies and other statements of practice |
| Tier 3 | Secure-use procedures |
| Tier 4 | Hardware, software and network security tools |

记忆：高层支持 → 书面政策 → 操作流程 → 技术工具。

**为什么 Top Management Support 重要？高层应如何体现支持？**
Bottom-up approach：technical expertise；Organizational staying power（组织持久力）；Participant support（参与者支持）
Top-down approach（由高层发起）： issues policies, procedures, sets the goals and expected outcomes, and determines who is **accountable** for each action
Advantages：Strong upper management support、Dedicated funding、clear planning and **organisational culture**

### 为什么只靠 Policy 或只靠 Technology 都会失败？
- 只有 Policy、没有 Technology：没有技术手段去执行和检测，员工违规也没人发现——"**written policies are useless without compliance**"。
- 只有 Technology、没有 Policy：没人规定怎么用、谁负责、怎么配置，员工也会误用或绕过 **misuse or bypass**；技术挡不住 insider threats 和 social engineering。

---

## 9. Cryptography 总论（P4-3–16，P4-43–49，P4-97–101，P5-10–20）🔥

### 9.1 加密如何提供安全？
- Encryption：把 plaintext 用算法和 key 变成 ciphertext；只有持有正确 key 的人能解密。
- Security = strength of algorithm + length of key（P4-14）。算法公开，安全依赖 key。
- Cryptography 实现四个目标（P4-16）：
  - Confidentiality：只有授权者能读
  - Integrity：收到的就是发送的（hashing）
  - Authentication：确认来源（digital signature）
  - Non-repudiation：发送方不能否认（digital signature）

### 9.2 两类加密：Symmetric vs Asymmetric 
| Aspect | Symmetric (Secret-key) | Asymmetric (Public-key) |
|---|---|---|
| Key usage | 同一把 key 加密和解密 | 一对 key：public key + private key |
| Speed | Faster | Slower |
| Key distribution | Challenging（主要问题） | Easier（公钥可公开） |
| Main use | Bulk data encryption | Key exchange、digital signatures |
| 例子 | DES、3DES、AES、RC4 | RSA、Diffie–Hellman、ElGamal、ECC |
| 适用（P4-16） | 硬盘上的数据 | 通信（消息） |

**Secret Key Cryptography（SKC）（P4-19–20，P4-44）**

- 概念：用单一共享 key 加密和解密。主要问题是双方如何在不被别人知道的情况下约定这把 key。
- Advantages
  - Speed：计算高效，适合加密大量数据（bulk data）
  - Simplicity：比非对称更容易实现
  - Wide adoption：SSL/TLS、磁盘加密、文件加密
  - （Revision Q1 补充）适合数据存储保护；fast, secure, requires shorter key
- Disadvantages
  - Key distribution：安全分享 secret key 是主要难题——key 必须经不安全的信道传输
  - Scalability：用户多时，每一对都要独立 key，管理不现实（n 个用户需要 $n(n-1)/2$ 把 key）
  - Key 丢失或被盗，整个加密系统失效
- 主要用于⭐：加密大量数据（bulk data）。

**Public Key Cryptography（PKC）（P4-44–49）**

- 概念：两把不同但数学相关的 key；由公钥推出私钥在计算上不可行。
  - Public key：任何人都可以知道，用来加密消息、验证签名
  - Private key：只有本人知道，用来解密消息、生成签名
- 两种用法
  - Public key encryption（保密）：Bob 用 Alice 的公钥加密 → 只有 Alice 用私钥能解 → Confidentiality
  - Digital signature / authentication：Bob 用自己的私钥签名 → 用 Bob 的公钥能解 → Alice 知道消息来自 Bob → Authentication
- Advantages：解决了 key distribution 问题（不用事先共享秘密）；支持数字签名（authentication、non-repudiation）；扩展性好。
- Disadvantages：Computationally slower；key 很长（RSA 2048 位 ≈ 对称 112 位安全，P4-97）；需要证明公钥属于谁 → 依赖 PKI/CA；受量子计算威胁（Shor 算法）。
- 主要用于：key exchange 和 digital signature。

PKC 解决了 SKC 的什么问题？（Revision Q1）：Key exchange（密钥分发）问题。每个用户有一对 key（private 和 public），只能成对使用，公钥可以公开发布。

PKI/加密能提供电子商务安全的哪些维度？（Revision Q1）：Integrity（消息未被修改）、Non-repudiation（不能否认发送过）、Authentication（验证身份）、Confidentiality（消息未被他人读取）。

### 9.3 Hybrid Model：SSL/TLS 中的 AES + RSA
- 问题：Public key 系统强大但慢；symmetric 系统快但 key 分发不灵活。
- 解决：Hybrid system，结合对称加密的吞吐量和非对称加密的密钥管理。
- 两阶段：① 用 public key cryptography（如 RSA）共享 session key；② 用 session key（如 AES）加密实际消息。

```text
Client                                            Server（有 digital certificate + public/private key）
  | ---- 1. 请求建立会话 ------------------------->|
  | <--- 2. 发回 digital certificate + public key --|
  | 3. Client 生成随机 symmetric session key（如 3486）
  | 4. 用 Server 的 public key 加密 session key（#$%^）
  | ---- 5. 发送加密后的 session key ------------->|  6. Server 用 private key 解密得到 3486
  | ==== 7. 之后所有数据用 session key（AES）对称加密 ====|
```

- 结果：A fast, flexible system。Hybrid system is used for web security as SSL/TLS。
- SSL/TLS 三个目标：Confidentiality（对称加密数据）、Integrity（MAC/hash）、Authentication（证书）。

English answer points: SSL/TLS uses a hybrid model: asymmetric cryptography (RSA) for key management — the server sends its certificate and public key, the client generates a random symmetric session key and encrypts it with the server's public key; only the server can decrypt it with its private key. Then symmetric cryptography (AES) with the session key encrypts the bulk data. This combines the speed of symmetric encryption with the secure key distribution of public-key encryption.

---

## 10. Symmetric Cryptography：DES、AES、RC、Block vs Stream（P4-15，P4-21–42）

**Block Cipher vs Stream Cipher**

| | Block Cipher | Stream (Bit-stream) Cipher |
|---|---|---|
| 方式 | 消息分成固定大小的块，每块用算法和 key 加密 | 每次一个 bit（或 byte）转换成密文 |
| 例子 | DES、AES | RC4（最广泛使用的流密码） |
| 适用 | 文件、存储数据 | 实时数据流 |

**DES vs AES vs RC**

| | DES | AES | RC4 |
|---|---|---|---|
| 类型 | Symmetric block | Symmetric block | Symmetric stream |
| Block size | 64 bits | 128 bits | —（流） |
| Key size | 56 bits（effective） | 128 / 192 / 256 bits | 可变 |
| Rounds | 16 | 10 / 12 / 14 | — |
| 年代 | 1976–77 | 2001 年 NIST 标准化（Rijndael） | — |
| 状态 | 56-bit 太短，易被 brute force | 当前金标准，无已知实际攻击 | 已被视为不安全 |

- AES：Joan Daemen 和 Vincent Rijmen 设计的 Rijndael，取代 DES。Why secure：对差分、线性和代数攻击都有抵抗力，没有针对完整 AES 的实际攻击；用于 SSL/TLS、VPN、加密货币。
- RC (Rivest Cipher)：Ron Rivest 设计的系列。RC4 = stream cipher（已被视为不安全，TLS 1.3 已移除）；RC6 是 AES 候选之一。

**AES-128/192/256 的区别只在 key size 和轮数，block size 永远是 128 bits。**

---

## 11. Hashing、Digital Signature、Digital Certificate（P4-102–124）🔥

### 11.1 Hashing：如何工作、如何提供 Integrity 
- How it works：哈希算法作用于任意长度的 bit string，输出固定长度的短 message digest；设计成消息里每一位都会影响结果。
- Hash function properties（P4-108）
  1. 可以用于任意大小的数据
  2. 输出固定长度
  3. $H(x)$ 容易计算
  4. One-way / pre-image resistant：已知 $h$，找不到 $x$ 使 $H(x)=h$
  5. Collision resistant：找不到 $y\neq x$ 使 $H(y)=H(x)$
- Avalanche effect（P4-111）：输入只改一个字母（over → ouer），digest 就完全不同。
- How it provides integrity：发送方计算消息的 hash 并（签名后）一起发送 → 接收方对收到的消息重新计算 hash → 两个 hash 一致说明消息未被修改；只要改动了任何一位，hash 就会完全不同，篡改即被发现。
- Hash vs Encryption：Hash 输出是短的固定长度，不可逆；Encryption 输出约与明文等长，可解密。

### 11.2 Digital Signature：生成与验证过程 
- 定义：用来对消息进行密码学签名的 message digest（"digital thumbprint"），基于 asymmetric cryptography；只有私钥持有者能生成签名，任何有对应公钥的人都能验证。
- 两个效果：任何改动都能被发现（integrity，靠 hash）；签名者不能否认（non-repudiation，靠 private key）。

生成（Sender = Bob）
1. 对 Message 运行 hash function → 得到 digest
2. 用 Bob 的 private key 加密 digest → 得到 digital signature
3. 把 message + signature 一起发送（如需保密，再用 Alice 的 public key 加密消息——"with message protection"）

验证（Receiver = Alice）
1. 用 Bob 的 public key 解密 signature → 得到 expected digest
2. 对收到的 message 用同一个 hash function 计算 → 得到 digest
3. 两者相等 → 签名有效：消息确实来自 Bob（authentication），且未被修改（integrity），Bob 无法否认（non-repudiation）

```text
Bob:   Message → Hash → Digest → [Bob's PRIVATE key] → Signature ──┐
                                                                  ├─→ 发送
                                       Message ───────────────────┘
Alice: Signature → [Bob's PUBLIC key] → Expected Digest ─┐
       Message   → Hash ────────────────→ Digest ─────────┴→ 比较是否相等
```

各元素的角色
| 元素 | 角色 |
|---|---|
| Private key（发送者的） | 生成签名；只有本人持有 → 提供 authentication 和 non-repudiation |
| Public key（发送者的） | 验证签名；任何人都可以用 |
| Hashing | 生成 digest；保证签名后的消息没被改动（integrity）；而且对短 digest 签名比对整条消息签名快 |
| Digital certificate | 证明这把 public key 确实属于发送者（防止攻击者用自己的公钥冒充） |

Digital signature 和 hash digest 给 public key encryption 增加了什么？（Revision Q2⭐）

- English: Digital signatures and hash digests add authentication, non-repudiation and integrity when used with public key encryption. A hash function is first used to create a digest of the message, so any alteration in transit can be detected. The sender then encrypts the digest with their private key to produce the digital signature; the receiver verifies it with the sender's public key.

### 11.3 Digital Certificate 的作用
- 问题：不能直接用发送者自己给的 public key 来验证——那样它永远会"验证通过"（攻击者可以发自己的公钥）。需要找到真正的那一方（True Party）的公钥。
- Digital certificate：由可信的 Certificate Authority (CA) 签发的电子文件，证明主体的名字（true party）和其 public key 的绑定；CA 相当于电子公证人。新加坡可信 CA：Verisign、GlobalSign、Netrust。
- 验证证书：证书本身带有用 CA 的 private key 签的数字签名 → 用 CA 的 public key 验证 → 通过说明证书真实且未被修改；还要检查有效期，以及是否已被 revoked（证书字段里看不出撤销，要查 CA）。
- Summary：Digital signature 提供 non-repudiation 和 authentication；hashing 确保签名不被篡改；digital certificate 保证用户声称的 public key 确实属于他；只接受有信誉的 CA 签发的证书。

---

## 12. RSA（P4-66–95，P4-117）🔥必考

### 12.1 算法
Key generation
1. 选两个大素数 $p, q$
2. Modulus $n = p \times q$
3. $\phi(n) = (p-1)(q-1)$
4. 选 public key $e$：$1 < e < \phi(n)$，$\gcd(e,\phi(n))=1$（e 与 (p−1)、(q−1) 没有公因子；课件要求 e 取素数）
5. 求 private key $d$：$e \times d \equiv 1 \pmod{\phi(n)}$，即 $\boxed{d=\dfrac{k\,\phi(n)+1}{e}}$，从 $k=1,2,3,\dots$ 试，直到整除
6. 公开 Public key $(n, e)$，保密 Private key $(n, d)$

Encryption / Decryption（$M < n$）
$$\boxed{C = M^e \bmod n}\qquad \boxed{M = C^d \bmod n}$$

Digital signature（RSA）
$$\boxed{S = M^d \bmod n}\ \text{（用私钥签名）}\qquad \boxed{M = S^e \bmod n}\ \text{（用公钥验证）}$$
**authentication ：验证结果等于原消息 → 签名有效。**
**non-repudiation：只有私钥持有者能生成 $S$**。

Revision Q6（I）列出前两个可能的 e：$(p-1)=2$（因子 2），$(q-1)=6$（因子 2、3）。1、2 不可用；3 与 6 有公因子 → ✗；5 ✓、7 ✓ → 前两个可能的 public key 是 5 和 7。

手算大指数的技巧（square-and-multiply）：例如 $17^7 \bmod 33$：$17^2=289\bmod33=25$；$17^4=25^2=625\bmod33=31$；$17^7=17^4\cdot17^2\cdot17=31\cdot25\cdot17 \bmod 33$：$31\cdot25=775\bmod33=16$，$16\cdot17=272\bmod33=8$ ✓。每一步都先取模，数字就不会太大。

### 12.2 RSA Security、Advantages、Disadvantages 

- Security：基于大整数分解难题——已知 $n$ 很难分解出 $p, q$，因此无法从 $(n, e)$ 求出 $d$。需要足够长的 key（推荐 2048 bits；512 弱，1024 可被破）。 	
- Disadvantages：计算慢，不适合加密大量数据（所以只用于 key 管理 → hybrid）；需要很长的 key（同等安全下 ECC 更短，P4-97）；必须用 PKI/CA 证明公钥归属；量子计算（Shor 算法）可破 RSA；M 必须小于 n，长消息要分块。

---

## 13. Diffie–Hellman（P4-51–65，Revision P6）🔥必考

### 13.1 开发原因
- 对称加密的最大问题是 key exchange：两地双方需要完全相同的 key，而 key 要经不安全的信道传输（P4-44）。
- DH 由 Diffie 和 Hellman（1976） 提出（Hellman 建议称为 Diffie–Hellman–Merkle），是第一个展示双方如何在不安全信道上、互不相识的情况下共享秘密 key、而不危及安全的协议（P4-100）。
- 只用于 key exchange，不加密或解密消息（P4-51）。用于 SSL 的电子密钥交换。

### 13.2 安全性：Discrete Log Problem 
只有公钥 $A$、$B$ 在 Internet 上传输，私钥 $a$、$b$ 从不传输；
$y = g^x \bmod p$：已知 $g, x, p$ 容易算出 $y$；已知 $y, g, p$ 非常困难求出 $x$。所以窃听者看到公开值 $A$、$B$ 也推不出私钥 $a$、$b$。

缺点：DH 本身不认证身份，可能遭受 MITM，需要配合证书/签名。

### 13.3 算法步骤
1. 公开参数：素数 $p$，以及 $p$ 的原根（primitive root / generator） $g$（$g < p$）
2. Alice：选私钥 $a$（$a<p$），算公钥 $A = g^a \bmod p$
3. Bob：选私钥 $b$（$b<p$），算公钥 $B = g^b \bmod p$
4. 交换公钥 $A$、$B$（经公开信道）
5. Alice 算 $S = B^a \bmod p$；Bob 算 $S = A^b \bmod p$
6. 两者相等：$S = g^{ab} \bmod p$

为什么双方得到相同的 key：$B^a = (g^b)^a = g^{ab} = (g^a)^b = A^b \pmod p$。

### 13.4 DH 例题
Revision P6 详细步骤（考试写法）
1. Alice and Bob agree on p = 23, g = 5.
2. Alice chooses a = 6：A = 5⁶ mod 23 = 15625 mod 23 = 8（Alice's public key）
3. Bob chooses b = 15：B = 5¹⁵ mod 23 = 19（Bob's public key）
4. Alice computes s = Bᵃ mod p = 19⁶ mod 23 = 2
5. Bob computes s = Aᵇ mod p = 8¹⁵ mod 23 = 2
6. Alice and Bob now share the secret s = 2 without compromising security, as they only exchange public keys over the Internet.

---

## **14. Blockchain、Cryptocurrencies、DeFi🔥**

### 14.1 核心组成  
| Component | 说明 |
|---|---|
| Transactions | 事件记录，用数字签名保护，经验证、排序后打包进 block |
| Immutable ledger | 只能追加（append-only）；每个 block 包含交易、时间戳、自身 hash 和前一个 block 的 hash；第一个是 genesis block |
| Decentralized peers (nodes) | P2P 网络，每个 node 都有一份账本副本 |
| Encryption / cryptography | Hashing（链接区块、保证完整性）+ digital signatures（交易真实性） |
| Consensus mechanism | 所有 node 对账本当前状态达成一致（PoW、PoS 等） |
| Smart contracts（可选） | 部署在链上自动执行的程序 |



### 14.2 Blockchain 类型（P6-30–31，Revision Q13） 
| Type | 说明 | 例子 |
|---|---|---|
| Public | 对所有人开放：任何人都能读、交易、参与共识；代码开源 | Bitcoin、Ethereum |
| Private | 只限单一组织或特定群体；由该组织（中心机构）控制访问、维护账本、可限制读权限；常用于企业内部 | Ripple、Multichain、Corda |
| Consortium | 多个组织共同管理；参与者已知且可信，是一种 private（permissioned）链；适合所有参与者需许可并共同承担责任的场景；常见于金融、供应链、医疗 | R3、Hyperledger Fabric |

### 14.3 Consensus Algorithms：PoW 与 PoS 
| | Proof of Work (PoW) | Proof of Stake (PoS) |
|---|---|---|
| 机制 | 矿工解复杂数学难题（找到满足条件的 hash），最先解出者获得添加下一个 block 的权利 | 验证者投资（抵押）系统中的币，对认为可加入链的 block 下注来验证 |
| 资源 | 大量算力和电力（比特币耗电约为英国的一半，P6-66） | 不需要大量算力，更节能 |
| 奖励 | 矿工可加一笔 Coinbase transaction 给自己发币——这是产生有效比特币的唯一方式 | 验证奖励 |
| 例子 | Bitcoin（基于 SHA-256） | Ethereum（已从 PoW 转到 PoS） |

为什么需要 PoW（P6-63）：任何人都能当矿工，需防止某一方伪造大量节点并散布伪造交易；要求矿工投入计算工作，攻击成本极高。

### 14.4 Blockchain 如何在没有第三方时提供 Transparency 和 Security？
- Transparency：所有交易记录在分布式公共账本上，每个 node 都有副本，参与者都能查看和审计 → accountability。
- Security without third party：
  - Digital signatures（私钥签名）证明交易由所有者发起；
  - Hash 链接使历史记录不可篡改（immutability）；
  - Consensus（PoW/PoS） 让全网节点共同验证交易，而不是依赖银行等中间人；攻击者要篡改，需要控制 >50% 算力（51% attack），成本极高；
  - Decentralization：没有单点故障或单一攻击目标。
- 结果：trust is built into the system itself（P6-98）——各方不需要以传统方式互相信任。

### 14.5 Blockchain 如何为 Business 提供 Efficiency、Transparency、Trust？（P6-82–92）
- Problem：各方（A、B、C、D、银行、审计）各自维护自己的记录 → inefficient, expensive, vulnerable。
- Solution：shared, replicated, permissioned ledger → consensus, provenance, immutability, finality。
- Blockchain for business 四要素：Shared ledger（append-only，在业务网络中共享）、Smart contract（业务条款嵌入交易，自动执行）、Privacy（交易安全、经认证、可验证，可见性适当）、Consensus（各方认可网络验证过的交易）。
- Benefits
  - Efficiency / saves time：交易从几天变为近乎实时结算；smart contracts / dApps 自动化流程，减少人工干预。
  - Removes cost：去除中间人和管理开销，降低交易成本。
  - Transparency / reduces risk：永久、不可变账本提高准确性，减少篡改、欺诈和网络犯罪；可追溯（traceability）。
  - Increases trust：通过共享流程和记录建立信任；提供 non-repudiation。
- 应用：银行金融、供应链、IoT、保险、医疗、投票、云存储、交通等。

English answer points: Blockchain replaces separate, duplicated records with a shared, replicated, permissioned ledger. Transactions are validated by consensus and recorded immutably, so all parties see the same single version of truth (transparency and trust). Removing intermediaries and automating business terms with smart contracts reduces cost and settles transactions in near real time (efficiency), while immutability and cryptography reduce fraud and tampering.

### 14.6 Cryptocurrencies 
Concept（P6-59、P6-73）：基于互联网、用密码学保障和验证交易、并控制新币生成的数字/虚拟货币；利用 blockchain 实现去中心化、透明和不可篡改；不受任何中央机构控制；用公钥/私钥在双方之间直接转账，手续费低。
特性（P6-60）：Irreversible、Pseudonymous、Fast and global、Secure、Permissionless。

Advantages：Decentralization（不需要中间人）、Security（密码学保障安全与隐私）、Faster and cheaper transactions（无中间人，24/7 处理）、Borderless transactions（全球任何地方都能收付）。
Disadvantages：Volatility（价格波动剧烈）、Lack of regulation（几乎不受监管，纠纷难解决）、Lack of acceptance（接受度仍低，用途受限）。

三种主要加密货币对比
| | Bitcoin (BTC) | Ethereum (ETH) | Ripple (XRP) |
|---|---|---|---|
| 推出 | 2009（Satoshi Nakamoto，2008 白皮书） | 2015 年 7 月 | 2012 |
| 定位 / Primary use | Digital currency / 电子资产：无中间人的 P2P 价值转移、支付 | Platform for decentralized applications："the world's programmable blockchain"；运行 smart contracts、dApps、发行代币（DeFi、NFT），ETH 用作支付 | 银行间支付结算/汇款：两种货币或网络之间的中间交换机制，类似 SWIFT |
| 共识 | PoW（SHA-256 挖矿） | PoS（由 PoW 转换） | 独特的分布式共识：节点投票（poll）验证交易，不挖矿 |
| 供应量 | 固定 21 million | 无固定上限 | Pre-mined（逐步释放） |
| Smart contracts | 不支持 | 支持（Solidity） | — |
| 速度 | 分钟级 | 秒级 | 快 |
| 链类型 | Public | Public | 偏 private / 机构使用 |

**Primary use of Bitcoin and Ethereum in the digital world 🆕必考**

- Bitcoin：primarily used as a digital currency and store of value ("digital gold") — peer-to-peer payments and value transfer without banks or other intermediaries; fixed supply of 21 million.
- Ethereum：primarily a programmable blockchain platform — runs smart contracts and decentralized applications (dApps), such as DeFi, NFTs and new tokens; Ether (ETH) is used to pay for transactions and computation on the network.
- 一句话区分：Bitcoin = 数字货币；Ethereum = 运行智能合约和 dApps 的平台。

Bitcoin 的动机与关注点：动机是不信任金融机构 + 降低交易成本；主要关注交易安全 + double spending（双重花费）。比特币用 PoW 解决了 double spending，实现无需第三方的交易验证。

### 14.7 DeFi（Decentralized Finance）
Definition：利用 blockchain 等去中心化技术提供金融服务和产品——lending、borrowing、trading、insurance 等，是传统金融的替代，在公共区块链上用去中心化协议和应用运行。

| Advantages / Benefits | Disadvantages / Risks |
|---|---|
| Decentralization：去除中间人；抗审查，无单点故障 | Volatility：基于高波动加密资产，价格骤跌可致损失 |
| Accessibility：服务没有传统银行关系的人（如发展中国家） | Immature technology：尚未经过长期大规模压力测试，资金可能丢失 |
| Transparency：基于公共账本，更可问责 | Scaling risk：交易慢——Ethereum 约 15 TPS vs Visa 约 65,000 TPS |
| Security：降低欺诈与盗窃风险 | Security（Revision Q14）：平台不受监管，易遭 hack 和漏洞利用 |
| Lower costs：无需中间人 | Complexity：不熟悉加密/区块链的人难以使用 |

Future：DeFi 近年增长迅速，但前景取决于区块链技术的采用、监管变化和生态发展；总体有潜力通过更广泛的金融可及性和普惠革新金融业。

**Smart contracts 对 DeFi 的优势⭐（P6-80，Revision Q16）**

- Eliminating intermediaries：不依赖银行、经纪人、清算所等第三方
- Automated execution：条件满足自动执行（如借款人逾期则自动处置抵押品）
- Trustless environment：由代码约束各方遵守条款
- Security & transparency：交易不可篡改、可验证；公链上代码人人可查，形成可审计记录
- Cost efficiency：去掉中间人，降低费用
- 24/7 availability：协议持续运行，不停机
- Interoperability：合约之间可组合，实现自动做市、DEX、流动性池

### 14.8 计算：Maximum Data Throughput 与交易数量（P6-34–36，Revision Q15）

$$\text{TPB（每块交易数）}=\frac{\text{Block size (bytes)}}{\text{Avg. transaction size (bytes)}}$$

$$\text{TPS}=\frac{\text{Transactions per block}}{\text{Block time (s)}}$$

$$\text{Throughput (Mbps)}=\frac{\text{TPS}\times\text{Tx size (bytes)}\times8}{10^6}$$

| 例题 | 已知 | 计算 | 答案 |
|---|---|---|---|
| P6-34 Ex1 | 每 600 s 一块，1 MB，交易 250 B | 1,000,000/250 = 4000 tx/block；4000/600 | ≈ 6.67 TPS |
| P6-35 Ex2 | 15 s 一块，每块 100 笔 | 100/15 | ≈ 6.67 TPS |
| P6-35 Ex3 | 1000 TPS，250 B | 250,000 B/s × 8 = 2,000,000 b/s | 2 Mbps |
| P6-36 Ex4 | 200 TPS，750 B | 150,000 B/s × 8 = 1,200,000 b/s | 1.2 Mbps |
| P6-36 Ex5 | 1200 TPS，600 B | 720,000 B/s × 8 = 5,760,000 b/s | 5.76 Mbps |
| Revision Q15 | 800 TPS，1K（k = 1024） | 800 × 1024 = 819,200 B/s × 8 = 6,553,600 b/s | 6.5536 Mbps |

> 课件 P6-36 Ex4 中间步骤印成 "12 000 000 bits/second"，正确是 1,200,000；最终答案 1.2 Mbps 无误。
> 注意题目给的 K 是 1000 还是 1024；分钟要先换成秒；1 Mb = $10^6$ bits。
