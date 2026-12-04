---
title: 'BIP 89：链码委托'
author: 'Jesse Posner'
date: '2026/12/04 16:44:38'
cover: ''
excerpt: ''
tags:
- BIP
- 联合保管
---


> *作者：Jesse Posner & Jurvis Tan*
>
> *来源：<https://github.com/bitcoin/bips/blob/master/bip-0089.mediawiki>*
>
> *本译本基于该 BIP 的 3a13d60 版本。*



## 摘要

“链码委托（Chain Code Delegation，CCD）” 是一种用于多签名钱包的方法，其中一个有特权的参与者为一个或多个无特权的参与者扣住 BIP32 链码，并在签名时，为每一个需要签名的输入提供标量调整项。这让无特权的参与者可以一起签名交易而无法知晓钱包层面的派生路径、余额和其他花费组合的签名活动。CCD 定义了在签名人不持有链码时，需要验证的调整项交换以及签名动作。

（译者注：BIP32 定义了层级式确定性的密钥派生方法，可以从一个主密钥对派生无数的子密钥。将这样的层级式确定性密钥群看作一棵树，则树上的节点就是所谓的 “扩展 公钥/私钥”，扩展密钥由两部分组成：一部分是密钥，另一部分称作 “链码”；两者并存确保可以继续派生密钥。换言之，被派生的子密钥都是由亲密钥以及链码共同决定的。）

## 动机

在多签名装置中，分享扩展公钥（xpub）或者描述符，会让所有参与者都能扫描区块链并发现对手方的活动。CCD 限制了这种视野，办法是保证无特权的参与者只持有非扩展的密钥对、在签名时只能得到最少量的单笔交易数据。这套流程保证了无特权的签名人可以强制执行一些条款，同时又保护了资金隐私性，这在联合保管（collaborative custody）安排中 —— 钱包主人希望获得对抗托管商的余额隐私性 —— 是非常有用的。

## 术语


在 CCD 中，链码是委托的对象 —— 签名权不是。放弃链码的参与者就是将它委托给其他人。

- “委托人” 是一个将自己的链码委托给另一个人的参与者。他们只持有一个非扩展的密钥对，在签名时，要从请求签名的受托人处收取标量调整项。
- “受托人” 是指接收另一个参与者的公钥并保留一个委托的链码的参与者；要为委托者计算标量调整项。
- “参与者” 指的是能够为钱包中的 UTXO 联合签名的密钥持有者（既包括委托人，也包括受托人）。
- “非硬化的派生” 指的是索引号小于 2^31 的 BIP32 子密钥派生。

## 概述

CCD 的原理是：在启动阶段，受托人剥夺委托人的 BIP32 链码；日后，则传递聚合的标量调整项，它是通向给定的一个输入或找零输出的非硬化派生调整项之和。委托人使用这个调整项来计算子密钥，用于验证和签名，但无法派生和识别其它路径的公钥。

## 概述

### 密钥材料与启动

- **委托人密钥**：每个委托人都生成一个标准的（非扩展的）secp256k1 密钥对，并将公钥交给对手方。委托人**不得**保留和被授予这个密钥的链码。
- **被委托的链码**：一个指定的受托人计算并保留一个跟委托人公钥相绑定的 BIP32 链码，从而形成一个 xpub ；这个 xpub **不得**暴露给委托人。受托人**可以**跟其他受托人分享这个 xpub 。
- **其他参与者**：非委托人的参与者使用传统的扩展密钥，并根据钱包描述符的需要分享公开的那部分。
- **派生路径约束**：受托人为委托人持有一个扩展公钥。所有从此扩展公钥的派生都**必须**是非硬化的，因为硬化派生需要私钥，这是受托人所没有的。

### 记号

使用下列惯例，其中的常量由 <a href="https://www.secg.org/sec2-v2.pdf">secp256k1</a> 定义。我们要指出的是，在其它椭圆曲线上应用此提议并非轻而易举，可能会产生不安全的方案。

- 小写字母变量表示整数或者字节数组。
  - 常量 *p* 指的是域的大小，*0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEFFFFFC2F* 。
  - 常量 *n* 指的是曲线的阶数，*0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEBAAEDCE6AF48A03BBFD25E8CD0364141* 。
- 大写字母的变量指的是曲线上的点；曲线在模 *p* 的整数中满足 *y<sup>2</sup> = x<sup>3</sup>  + 7* 。
  - *is_infinite(P)* 返回一个 *P* 是不是无限远的点（布尔值）。
  - *x(P)* 和 *y(P)* 是范围 *0..p-1* 之间的整数，指的是一个点 *P* 的 X 坐标值和 Y 坐标值（假定它不是无限远的点）。
  - 常量 *G* 指的是基本点，*x(G)* = *0x79BE667EF9DCBBAC55A06295CE870B07029BFCDB2DCE28D959F2815B16F81798* 且 *y(G)* = *0x483ADA7726A3C4655DA4FBFC0E1108A8FD17B448A68554199C47D08FFB10D4B8* 。
  - “点加法” 指的是常用的[椭圆曲线群运算](https://en.wikipedia.org/wiki/Elliptic_curve#The_group_law)。
  - “[一个标量和一个点的乘法（·）](https://en.wikipedia.org/wiki/Elliptic_curve_point_multiplication)” 指的是群运算的重复运用。
- 函数和运算：
  - `||` 指的是字节数组拼接。
  
  - 函数 *x[i:j]* ，如果 *x* 是一个字节数组且*i, j  ≥ 0* ，则返回一个 *(j - i)* 字节长的数组，它是 *x* 的第 *i* 个字节（含）到第 *j* 个字节（不含）的拷贝。
  
  - 函数 *bytes(n, x)*，如果 *x* 是一个整数，返回 *x* 的 n 字节长的编码，大端序。
  
  - 常量 *empty_bytestring* 指的是空字节数组。即此式恒为真： *len(empty_bytestring) = 0* 。
  
  - 函数  *xbytes(P)*，当 *P* 是一个点且 *is_infinite(P)* 为假时，返回 *bytes(32, x(P))* 。
  
  - 函数 *len(x)* ，当 *x* 是一个字节数组时，返回该数组的长度。
  
  - 函数 *has_even_y(P)* ，当 *P* 是一个点且 *is_infinite(P)* 为假时，返回 *y(P) mod 2 == 0* 的布尔值。
  
  - 函数 *with_even_y(P)* ，当 *P* 是一个点时，如果 *is_infinite(P)*  或 *has_even_y(P)* 为真时，返回 *P* ；否则，返回 *-P* 。 
  
  - 函数 *cbytes(P)* ，当 *P* 是一个点且 *is_infinite(P)* 为假时，返回 ` a || xbytes(P)`，其中 *a* 是一个字节，如果 *has_even_y(P)* 为真，其值为 *2*；否则，其值为 *3* 。
  
  - 函数 *int(x)*，当 *x* 是一个 32 字节长的数组，返回一个 256 比特的无符号整数，该整数的大端序编码形式即 *x* 。
  
  - 函数 *lift_x(x)*，当 *x* 是一个整数且在 *0..2<sup>256</sup>-1* 范围内，如果 *x(P) = x*  <sup><a href='#note1' id='jump-1-0'>1</a></sup> 且 *has_even_y(P)* 为真，则返回点 *P* ；如果 *x* 大于 *p-1* 或者这样的点不存在，则传出错误。
  
    函数 *lift_x(x)* 等价于下列伪代码：
  
    - 如果 *x > p-1* ，传出错误。
    - 令 *c = x<sup>3</sup> + 7 mod p* 。
    - 令 *y' = c<sup>(p+1)/4</sup> mod p* 。
    - 如果 c ≠ y'<sup>2</sup> mod p ，则传出错误。
    - 如果 *y' mod 2 = 0* ，则令 *y = y'* ；否则，令 *y = p - y'* 。
    - 返回唯一的点 *P* ，满足 *x(P) = x* 且 *y(P) = y* 。
  
  - 函数 *cpoint(x)* ，当 *x* 是一个 33 字节的数组（压缩序列化），设 *P = lift_x(int(x[1:33]))* ；如果 *lift_x* 函数传出失败，则本函数也传出失败；如果 *x[0] = 2* ，则返回 *P* ；如果 *x[0] = 3* ，则返回 *-P* 。
  
  - 函数 *hash256<sub>tag</sub>(x)* ，其中 *tag* 是一个 UTF-8 编码的标签名，而 *x* 是一个字节数组，返回 32 字节的哈希值 *SHA256(SHA256(tag) || SHA256(tag) || x)* 。
  
  - 函数 *hash512<sub>tag</sub>(x)*，其中 *tag* 是一个 UTF-8 编码的标签名，而 *x* 是一个字节数组，返回 64 字节的哈希值 *SHA512(SHA512(tag) || SHA512(tag) || x)* 。

- 其它：
  
  - 元组的书写方式是在括号内列出元素，以逗号分割，例如 *(2, 3, 1)* 就是一个元组。

### 调整项计算


为了产生 CCD 调整数据，受托人计算一个各参与者不同的标量；这个标量凝聚了剩余路径中的非硬化派生调整项。令受托人保留的、在深度 d 的扩展公钥为 P，令目标索引向量  I = (i<sub>d+1</sub>, …, i<sub>n</sub>) ，其中每个 i<sub>k</sub> 都 < 2<sup>31</sup> 。

算法 *ComputeBIP32Tweak(P, I)* ：

- 输入：
  - *P* ：深度 d 处的基本公钥
  - *I = (i<sub>d+1</sub>, …, i<sub>n</sub>)* ：有顺序的非硬化子密钥索引号序列
- 令 *t = 0* 且 *E = P* 。
- 对 *I* 中的每个索引号 *i*（从左到右）：
  - 在 *E* 和子密钥索引号 *i* 上运行 BIP32 非硬化派生 *CKDpub* ，产生子扩展公钥 *P<sub>child</sub>*  以及它的标量调整项 *δ* （来自 BIP32 的术语是 parse<sub>256</sub>(*I<sub>L</sub>*) ）。
  - 令 *t = (t + δ) mod n* 。
  - 令 *E = P<sub>child</sub>* 。
- 如果 *I* 是空的，令 *P′ = P* ；否则令 *P′ = P<sub>child</sub>* （来自最后一轮迭代的值）。
- 返回 *(t, P′)* 。

任何使用硬化派生（索引号 ≥  2<sup>31</sup>）的尝试都**必须**传出错误。受托人**可以**在抽取 t 之后丢弃 P′ ，除非另有规定。

（译者注：在 BIP32 中，密钥派生几乎总是以亲密钥和链码为材料，经过基于哈希函数的消息认证码函数产生一个秘密值，然后以此秘密值为调整项，加入亲密钥使之成为子密钥。本节算法相当于给出了一种通用的方法，为一个扩展公钥计算其下一定深度的子公钥的调整项，既能用于委托了链码的公钥，也能用于未委托链码的扩展公钥。因为本算法对 I 中元素的每一次迭代实际上都是往下深化一层，因此 BIP 作者说这里的 t “聚合/凝聚” 了剩余路径中的非硬化派生调整项。）

### 委托捆绑包


CCD 需要受托人为输入和（可选）找零输出提供各参与者不同的调整项。仅在委托人希望计算正在花费的比特币数量时，才需要找零输出调整项。

受托人**必须** —— 在每次签名会话时 —— 为每个委托人提供一个元组 (P<sub>i</sub>, t<sub>i</sub>) 的集合，其中 P<sub>i</sub> 是披露给委托人的某参与者的公钥，而 t<sub>i</sub> 是 *ComputeBIP32Tweak* 所返回的聚合调整项。标量 t<sub>i</sub> **必须**编码为 32 字节的大端序整数。

携带此包裹的传输渠道不在本提议的范围内；实现者**可以**使用 PSBT 专用键、RPC 载荷或者定制的消息，只要委托人可以鉴别数据的来源。当委托人预期要验证交易输入或者对找零输出强制执行花费条款时，受托人**应该**附加使用调整后的公钥构造出来的见证脚本（或者充分的脚本模板信息）。

委托人使用得到的 CCD 调整项捆绑包，用于验证（详见 “*委托人输入和找零验证* ”）和生成签名（详见 “*委托人签名*”）。被签名的消息是由标准的签名协议单独提供的，并非 CCD 专属捆绑包的一部分。

### 签名模式

本BIP 支持两种模式：

- **非盲化模式**。委托人会收到子公钥调整项和消息。委托人制知道具体的字密钥以及它要签名的交易；不会知道更大的地址空间。
- **盲化模式**。委托人只会收到一个盲化的挑战值和奇偶校验比特。委托人不会知道消息，也不会知道用来生成签名的子密钥。

两种模式都能产生有效的 BIP340 签名。

#### 非盲化签名

关于非盲化签名，委托人可以使用调整后的密钥，正常生成签名。

**委托人输入和找零验证（可选）**

在签名之前，委托人**可以**验证自己收到的数据。

比如说，输入验证可以向委托人保证，其被要求用于签名的每个调整过的密钥，都跟他们识别到的一个钱包输入相对应。找零验证则让他们可以确定净流出以及强制执行花费花费条款。

两种检查都依赖于相同的调整项捆绑包，前文有述。

**输入验证**

对每一个输入，受托人**应该**揭晓描述符模板、未调整的参与者公钥、输入见证脚本，以及每个参与者的调整项。然后，委托人应用下述流程。

算法 *InputVerification(D, W, T)* ：

- 输入
  - *D* ：以未调整的参与者公钥 *P<sub>i</sub>* 表示的钱包条款或者描述符模板
  - *W* ：为被审核的输入披露的见证脚本
  - *T* ：将每个 *P<sub>i</sub>*  映射为一个 32 字节的大端序调整项标量 *t<sub>i</sub>* 
- 对于 *D* 中引用的每一个参与者公钥 *P<sub>i</sub>* ：
  - 从 *T* 中检索 *t<sub>i</sub>* ；如果条目缺失或者格式不对，则传出失败。
  - 如果验证者控制着对应的私钥 *d<sub>i</sub>* ，令 *d′<sub>i</sub> = (d<sub>i</sub> + t<sub>i</sub>) mod n* ，以及，*P′<sub>i</sub> = d′<sub>i</sub> · G* ；否则，令 *P′<sub>i</sub> =  P<sub>i</sub> + t<sub>i</sub> · G* 。
  - 令 *D'* 为通过将 *D* 中的每个 *P<sub>i</sub>* 替换成 *P'<sub>i</sub>* 而形成的描述符  。
  - 从 *D′* 中派生见证脚本 *W′* 。
  - 如果 *W′ = W*，返回 `true`；否则，返回 `false` 。  

成功验证一个输入表明，委托人正在为一个属于这个钱包的脚本签名，并且聚合调整项跟预期的花费条款一致。

**找零输出验证**

在揭晓了找零输出时，委托人可以执行一种类似的检查，以保证目的地脚本与描述符目标一致，从而计算流出资金数量。令 D 为用未调整公钥表达的见证脚本、W 为得到的见证脚本、T 为调整项映射：

算法 *ChangeOutputVerification(D, W, T)*：

- 输入
  - *D* ：以未调整的参与者公钥 *P<sub>i</sub>* 表示的钱包条款或者描述符模板
  - *W* ：为找零输出披露的见证脚本
  - *T* ：将每个 *P<sub>i</sub>*  映射为一个 32 字节的大端序调整项标量 *t<sub>i</sub>* 
- 对于 *D* 中引用的每一个参与者公钥 *P<sub>i</sub>* ：
  - 从 *T* 中检索 *t<sub>i</sub>* ；如果条目缺失或者格式不对，则传出失败。
  - 如果验证者控制着对应的私钥 *d<sub>i</sub>* ，令 *d′<sub>i</sub> = (d<sub>i</sub> + t<sub>i</sub>) mod n* ，以及，*P′<sub>i</sub> = d′<sub>i</sub> · G* ；否则，令 *P′<sub>i</sub> =  P<sub>i</sub> + t<sub>i</sub> · G* 。
  - 令 *D'* 为通过将 *D* 中的每个 *P<sub>i</sub>* 替换成 *P'<sub>i</sub>* 而形成的描述符  。
  - 从 *D′* 中派生见证脚本 *W′* 。
  - 如果 *W′ = W*，返回 `true`；否则，返回 `false` 。  

成功验证表明这个找零输出锁定在了（由 CCD 调整项所暗示的）调整过的参与者公钥中，也即保持了意图的花费条款。 

委托人可以对交易执行额外的应用专属的验证（例如，收款方地址、数额以及合规性检查），使用消息 *m* 。在后面的安全盲化模式中，这样的条款可以通过零知识证据来强制执行（证据包含了关于 *m* 的谓词）。这样的策略的规范不在本 BIP 范围内。

**委托人签名**

只持有自己的基本私钥 `x` 和公钥 `P` 的委托人使用委托调整项捆绑包来为每个输入派生签名密钥。委托人**可以**先对得到了调整项的每个输入和找零输出调用 *InputVerification* 和 *ChangeOutputVerification* ， 从而在签名之前确认资金流出或花费策略要求。

算法 *DelegatorSign(t, x, m)* ：

- 输入
  - *t* ：本签名会话的聚合调整项（标量模 *n* ）
  - *x* ：委托人的基本私钥
  - *m* ：待签名的消息（比如说，是由所需的 SIGHASH 策略产生的交易摘要）
- 令 *x′ = (x + t) mod n* 。
- 使用私钥 *x'* 来生成目标花费策略所需的签名 *σ* 。
- 返回 *σ* 。

受托人负责将 *σ* 插入外围的协议中（例如，PSBT、交易见证或者适配器签名的交换项）。

#### 盲化签名

委托人既不知道消息、挑战值，也不知道用于 BIP340 签名的公钥，只知道一个盲化的挑战值 e' 。

本盲化签名协议说明了一个委托人如何生成一个盲化的碎片 Schnorr 签名，受托人可以将它解盲为一个标准的 [BIP340](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki) 签名，来自一个可能调整过的 X-only 公钥。记号、算法模式以及测试向量的风格都来自【BIP‑327】以及 [FROST Signing BIP](https://github.com/siv2r/bip-frost-signing) 。这里的设计沿用《Concurrently Secure Blind Schnorr Signatures》（[ePrint 2022/1676](https://eprint.iacr.org/2022/1676)）中的 “普通” 盲化 Schnorr 流程，但不使用该论文中的 “并发强化（concurrency hardening）”。

输出的签名是一个有效的 BIP340 Schnorr 签名，来自一个 X-only 公钥，这个公钥是对签名人的普通公钥应用一连串的普通（比如 BIP32）调整和 X-only（例如 Tapscript）调整所得到的。因此，本协议与 [BIP341](https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki) 兼容。委托人既不知道消息、挑战值，也不知道用于 BIP340 签名的公钥，只知道一个盲化的挑战值 e' 。

这种普通协议**不是**并发安全的。签名人**不得**同时运行多个盲化签名会话或者在多个会话之间切换状态。在上一个盲化签名请求还未处理完成时，签名人**必须**拒绝任何新的盲化 nonce 请求；或者说，在接受新的请求之前，**必须**不可逆地抛弃任何运行中的（还没产生一个签名的）盲化 nonce 承诺（并且绝不复用）。

为了获得（[ePrint 2022/1676](https://eprint.iacr.org/2022/1676)）中的并发安全性，受托人必须先发送 (m, a, b) 的加密形式，在签名人承诺盲化 nonce 之前；稍后，受托人在加密的元组中包含一个零知识证据，它与产生的挑战值相绑定。这个证据可以额外编码关于 *m* 的花费条款谓语（花费限制、速率控制，等等）。这种变体的完整规范不在本 BIP 的范围内。

以下章节完整说明了这种非并发的盲化签名协议。

**概述**

- **回合 1（盲化 nonce）**。 委托人运行 *BlindNonceGen* 以产生 *blindsecnonce* 和 *blindpubnonce* ，并发送 *blindpubnonce* 给受托人。
- **回合 2（挑战）**。受托人使用消息 *m*、*blindpubnonce* 、基础公钥 *pk*，以及一个普通和 X-only 调整项的清单，来运行 *BlindChallengeGen*，以产生一个 *session context* （在本地保存，用于解盲）、一个 *blindchallenge* 以及两个布尔值  *pk_parity*  和 *nonce_parity* 。受托人 发送 *blindchallenge* 、*pk_parity* 和 *nonce_parity* 给签名人。
- **回合 3（盲化签名）**。 委托人使用 *sk*、*blindchallenge*、*blindsecnonce*、*pk_parity* 以及 *nonce_parity* 来运行 *BlindSign* ，返回  *blindsignature* 。受托人通过在存储的签名会话以及 *blindsignature* 上调用 *UnblindSignature* ，得到最终的 BIP340 签名 *sig* 。

*BlindSign* **不得**使用相同的 *blindsecnonce* 重复执行。作为一种防御措施，实现**应该**在 *BlindSign* 读取一次之后，用 0 覆盖 *blindsecnonce* 的头 64 个字节。

**密钥调整**

调整语境（Tweak Context）

“调整语境” 是一种数据结构，由下列元素组成：

- 点 *Q* ，表示可能经过调整的公钥：它是一个椭圆曲线点
- 累积的调整项 *tacc* ：一个整数，满足 *0 ≤ tacc < n*
- 数值 *gacc* ：1 或者 -1 模 n

我们写成“令  *(Q, gacc, tacc) = tweak_ctx* ”，来为一个调整语境中的元素分配名称。

算法 *TweakCtxInit(pk)* ：

- 输入：
  - 基本公钥 pk：一个 33 字节的数组
- 令 *Q = cpoint(pk)*
- 如果 *is_infinite(Q)* 为真，传出失败
- 令 *gacc = 1*
- 令 *tacc = 0*
- 返回 *tweak_ctx = (Q, gacc, tacc)*

算法 *ApplyTweak(tweak_ctx, tweak, is_xonly_t)* ：

- 输入
  - *tweak_ctx* ：一个调整语境数据结构
  - *tweak* ：一个32 字节的数组
  - 调整模式 *is_xonly_t* ：一个布尔值
- 令 *(Q, gacc, tacc) = tweak_ctx*
- 如果 *is_xonly_t* 为真且 *has_even_y(Q)* 为假：
  - 令 *g = -1 mod n*
- 否则：
  - 令 *g = 1*
- 令 *t = int(tweak)* ；如果 *t ≥ n* ，传出失败
- 令  *Q' = g⋅Q + t⋅G*
  - 如果 *is_infinite(Q')* 为真，传出失败
- 令 *gacc' = g⋅gacc mod n*
- 令 *tacc' = t + g⋅tacc mod n*
- 返回 *tweak_ctx' = (Q', gacc', tacc')*

**盲化 Nonce 生成**

算法 *BlindNonceGen(sk, pk, aggpk, m, extra_in)* ：

- 输入
  - 基本签名私钥 *sk* ：一个 32 字节的数组（可选参数）
  - 基本公钥 *pk* ：一个 33 字节的数组（可选参数）
  - 辅助输入 *extra_in* ：一个字节数组，满足 *0 ≤ len(extra_in) ≤ 2<sup>32</sup>-1* （可选参数）
- 令 *rand'* 为一个 32 字节的数组，是重新均匀随机采集的
- 如果出现了可选参数 *sk* ：

  - 令 *rand* 为 *sk* 和 *hash256<sub>CCD/aux</sub>(rand')* 的按字节 XOR 结果  <sup><a href='#note2' id='jump-2-0'>2</a></sup>
- 否则：
  
  - 令 *rand = rand'*
- 如果没有出现可选参数 *extra_in* ：
  - 令 *extra_in = empty_bytestring*
- 令 *k' = int(hash256CCD/blindnonce(rand || bytes(1, len(pk)) || pk || bytes(4, len(extra_in)) || extra_in )) mod n*
- 如果 *k' = 0* ，传出失败。
- 令 *R' = k'⋅G*
- 令 *blindpubnonce = cbytes(R')*
- 令 *blindsecnonce = bytes(32, k' || pk)*  <sup><a href='#note3' id='jump-3-0'>3</a></sup>
- 返回 *(secnonce, pubnonce)*

**会话语境（Session Context）**

“会话语境” 是一种数据结构，由下列元素组成：

- 基本公钥 *pk* ：一个 33 字节的数组
- 盲化因子 *blindfactor* ：一个 32 字节的数组
- 挑战哈希值 *challenge*：一个 32 字节的数组
- nonce 公开值 *pubnonce* ：一个 33 字节的数组
- 调整项的数量 *v* ，*0 ≤ v < 2^32* 
- 具体的调整项 *tweak<sub>1..v</sub>* ： *v* 个 32 字节的数组
- 调整模式 *is_xonly_t<sub>1..v</sub>* ：*v* 个布尔值

我们写作 “令 *(pk, blindfactor, challenge, pubnonce, v, tweak1..v, is_xonly_t1..v) = session_ctx* ”，从而为一个会话语境中的元素分配名称。

算法 *GetSessionValues(session_ctx)* ：

- 令 *(pk, blindfactor, challenge, pubnonce, v, tweak1..v, is_xonly_t1..v) = session_ctx*
- 令  *tweak_ctx0 = TweakCtxInit(pk)* ；如果赋值不成功，就传出失败
- 对于 *i = 1 .. v* ：
  - 令 *tweak_ctxi = ApplyTweak(tweak_ctxi-1, tweaki, is_xonly_ti)* ；如果赋值不成功，就传出失败
- 令 *(Q, gacc, tacc) = tweak_ctxv* 
- 令 *a = int(blindfactor)* ；如果 *a ≥ n*，则传出失败
- 令 *b = int(blindfactor)*；如果 *b ≥ n* ，则传出失败
- 令 *e = int(challenge)* ；如果 *e ≥ n* ，则传出失败
- 令  *R = cpoint(pubnonce)* ；如果赋值不成功，就传出失败
- 返回 *(Q, gacc, tacc, a, e, R)*

**盲化挑战值生成**

算法  *BlindChallengeGen(m, blindpubnonce, pk, tweak1..v, is_xonly1..v, extra_in)* ：

- 输入：
  - 消息 *m* ：一个字节数组
  - 盲化的 nonce 公开值 *blindpubnonce* ：一个 33 字节的数组
  - 基本公钥 *pk* ：一个 33 字节的数组
  - 调整值 *tweak<sub>1..v </sub>* ：*v* 个 32 字节的数组
  - 调整模式 *is_xonly<sub>1..v</sub>* ：*v* 个布尔值
  - 辅助输入 *extra_in* ：一个字节数组，满足 *0 ≤ len(extra_in) ≤ 2<sup>32</sup>-1* （可选参数）
- 如果 *extra_in* 未出现：
  - 令 *extra_in = empty_bytestring*
- 令 *(Q, gacc, tacc) = TweakCtxInit(pk)*
- 对于  *i = 1 .. v* ：
  - 令 *(Q, gacc, tacc) = ApplyTweak((Q, gacc, tacc), tweaki, is_xonlyi)* ；如果赋值不成功，就传出失败
- 令 *cpk = cbytes(Q)*
- 取出 32 个随机字节，作为 *rand*
- 令 *z = hash512CCD/blindfactor(rand || bytes(1, len(cpk)) || cpk || bytes(1, len(blindpubnonce)) || blindpubnonce || bytes(8, len(m)) || m || bytes(4, len(extra_in)) || extra_in)*
- 令 *a' = int(z[0:32]) mod n* ；如果 *a' = 0*，就传出失败
- 令 *b' = int(z[32:64]) mod n* ；如果 *b' = 0*，就传出失败
- 如果 *has_even_y(Q)* 为真，令 *g = 1*，否则  *g = −1 mod n*
- 令 *pk_parity = (g⋅gacc mod n == 1)*
- 令 *X' = cpoint(pk)* ；如果 *pk_parity* 为真，令 *X = X'* ，否则 *X = −X'*
- 令 *R' = cpoint(blindpubnonce)*
- 令 *R = R' + a'⋅G + b'⋅X* ；如果 *is_infinite(R)* 为真，传出失败
- 令 *nonce_parity = has_even_y(R)*
- 如果 *nonce_parity* 为真：
  - 令 *a = a'* , *b = b'*
- 否则：
  - 令 *a = n − a'* , *b = n − b'*
- 令 *e = int(hashBIP0340/challenge(xbytes(R) || xbytes(Q) || m)) mod n*
- 令 *e' = (e + b) mod n*
- 令 *session_ctx = (pk, bytes(32, a), bytes(32, e), cbytes(R), tweak1..v, is_xonly1..v)*
- 返回 *(session_ctx, bytes(32, e'), pk_parity, nonce_parity)*

**盲化签名**

算法 *BlindSign(sk, blindchallenge, blindsecnonce, pk_parity, nonce_parity)* ：

- 输入：
  - 私钥 *sk* ：一个 32 字节的数组
  - 盲化挑战值 *blindchallenge* ：一个 32 字节的数组 *e'*
  - 秘密 nonce 值 *blindsecnonce* ：一个字节数组，其头 32 字节是 *k* （剩余字节由实现定义）
  - *pk_parity* ：布尔值（来自 *BlindChallengeGen*）
  - *nonce_parity* ：布尔值（来自 *BlindChallengeGen*）
- 令 *d' = int(sk)* ；如果 *d' = 0* 或者 *d' ≥ n*，则传出失败
- 令 *P = d'⋅G* ；如果 *is_infinite(P)* 为真，则传出失败
- 如果 *pk_parity* 为真，令 *d = d'* ，否则令 *d = n - d'*
- 令 *e' = int(blindchallenge)* ；如果 *e' ≥ n*，则传出失败
- 令 *k' = int(blindsecnonce[0:32])* ；如果 *k' = 0* 或 *k' ≥ n*，则传出失败
- 如果 *nonce_parity* 为真，令 *k = k'* ，否则令 *k = n - k'*
- 使用 64 个零字节覆写 *blindsecnonce[0:64]*  <sup><a href='#note4' id='jump-4-0'>4</a></sup>
- 令 *R' = k'⋅G* ；如果  *is_infinite(R')* ，则传出失败  <sup><a href='#note5' id='jump-5-0'>5</a></sup>
- 令 *s' = (k + e'⋅d) mod n*
- 如果 *VerifyBlindSignature(cbytes(P), cbytes(R'), blindchallenge, bytes(32, s'), pk_parity, nonce_parity)* 返回了失败，就抛弃
- 返回 *blindsignature = bytes(32, s')*

算法 *VerifyBlindSignature(pk, blindpubnonce, blindchallenge, blindsignature, pk_parity, nonce_parity)* ：

- 输入：
  - *pk* ：32 字节的压缩公钥
  - *blindpubnonce* ：签名人的 33 字节的  *R' = k'⋅G*
  - *blindchallenge* ：32 字节的 *e'*
  - *blindsignature*：32 字节的 *s'*
  - *pk_parity, nonce_parity* ：布尔值
- 令 *P' ' = cpoint(pk)* ；如果 *pk_parity* 为真，令 *P = P'* ，否则令 *P = -P'* ；如果  *is_infinite(P)* 为真则传出失败
- 令 *R' ' = cpoint(blindpubnonce)* ；如果 *nonce_parity* 为真，令  *R = R'*，否则令 *R = -R'* 。
- 令 *e' = int(blindchallenge)*, *s' = int(blindsignature)*
- 如果 *s'⋅G == R + e'⋅P* ，就返回成功

**解除盲化**

算法 *UnblindSignature(session_ctx, blindsignature)* ：

- 输入：
  - *session_ctx* ：如前定义
  - *blindsignature* ：由签名人返回的， 32 字节的 *s'*
- 令 *(Q, gacc, tacc, a, e, R) = GetSessionValues(session_ctx)* ；如果赋值不成功，就传出失败
- 如果 *has_even_y(Q)* 为真，令 *g = 1* ，否则 *g = −1 mod n*
- 令 *s' = int(blindsignature)* ；如果 *s' ≥ n* 则传出失败
- 令 *s = (s' + a + e⋅g⋅tacc) mod n*
- 返回 BIP340 签名 *sig = xbytes(R) || bytes(32, s)*

## 安全考虑

- 暴露任何委托的调整项标量 `t` 只会让特定的（用该标量派生的）子密钥可以签名；通常来说，这样的子密钥是短命的，在暴露之后很快就会被使用。
- 受托人**必须**保证每一个委托路径都是非硬化的，以及 *ComputeBIP32Tweak* 产生了正确的调整项 `t` ；不正确的标量可能会让委托人无法产生签名。
- 委托人**必须**验证找零输出，在得到了调整数据时（比如，通过 *ChangeOutputVerification*），以避免授权意料之外的脚本
- 在两次 BlindSign（盲化签名）调用种复用相同的 k' （盲化 nonce 秘密值的前 32 字节），将使他人能够复原委托人的基础私钥
- 在使用盲化签名模式时，在同一个签名器上并行开启多个会话可能允许攻击者知晓基础私钥。如果需要并发，请使用并发安全的变体（加密 + ZK）（未在本 BIP 中明说）。

## 测试向量

提供了一个 [JSON 测试向量集合](https://github.com/bitcoin/bips/blob/master/bip-0089/vectors)，以及一个 [python 参考实现](https://github.com/bitcoin/bips/blob/master/bip-0089/reference.py)。该实现使用 [secp256k1lab](https://github.com/secp256k1lab/secp256k1lab/) 库的一个自制复刻（编号为 [https://github.com/secp256k1lab/secp256k1lab/commit/a265da139aea27386085a2a8760f8698e1bda64e a265da139aea27386085a2a8760f8698e1bda64e](https://github.com/secp256k1lab/secp256k1lab/commit/a265da139aea27386085a2a8760f8698e1bda64ea265da139aea27386085a2a8760f8698e1bda64e) ）。

可以在[此处](https://github.com/jurvis/chaincode-delegation)找到开发中的 CCD 的案例代码。

## 变更日志

- **1.0.0** (2026-08-13) ：提升到 “已部署” 状态。
- **0.1.3** (2026-02-02)：升级 secp256k1 库和许可文件；修复类型检查器和过滤器问题；厘清 “委托人/ 受托人” 术语、派生路径约束、签名模式以及验证范围。
- **0.1.2** (2025-12-03) ：更新以反映 BIP 编号分配
- **0.1.1** (2025-11-30) ：修复致谢的拼写、BIP3 格式要求，并使用 “Chain Code”（加入空格）
- **0.1.0** (2025-10-14) ：公开 BIP 草案

## 致谢

- 感谢 Arik Sosman 和 Wilmer Paulino 的初步讨论以及检验这个想法
- 感谢 Sanket Kajalkar、Jordan Mecom、Gregory Sanders、ZmnSCPxj、Yuval Kogman 以及 John Cantrell 的代码和设计审核。

## 版权

本 BIP 以 BSD 3-Clause 许可发布。

## 脚注

1.<a id='note1'> </a>给定 *0..p<sub>-1</sub>* 范围内的 *x* 作为一个候选的 X 坐标值，将要么存在恰好两个有效的 Y 坐标值；要么根本不存在有效的 Y 坐标值。如果是后者，那么这个 *x* 就不是一个有效的候选 X 坐标值，也就是说，根本不存在 *P* 能使得 *x(P) = x* 。给定一个候选的 *x* ，有效的 Y 坐标值是 *c = x<sup>3</sup> + 7 mod p* 的平方根，可以通过 *y = ±c<sup>(p+1)/4</sup> mod p* 计算出来（[Quadratic residue](https://en.wikipedia.org/wiki/Quadratic_residue#Prime_or_prime_power_modulus)）（只要它存在）。检查的办法是用平方和与 *c* 比较。 <a href='#jump-1-0'>↩</a>

2.<a id='note2'> </a>这个随机数据会被哈希（使用一个唯一的标签），作为预防该随机性与签名私钥相混淆的情形。它会与私钥作 XOR 运算（而不是在一个哈希运算中结合），以减少暴露给实际私钥的操作数量。 <a href='#jump-2-0'>↩</a>

3.<a id='note3'> </a>这里指定的算法假设了 *blindsecnonce* 被存储为一个 65 字节的数组，使用的序列化方法是 *blindsecnonce = bytes(32, k') || pk* 。参考实现和测试向量使用了同样的格式。但是，因为 *blindsecnonce* 本无意通过线路来传输，所以实现之间的兼容性无需顾虑，这种存储 *blindsecnonce* 的方法只是一种建议。

本质上，*blindsecnonce* 是签名人的一个本地数据，包含了二元组 *(k', pk)* ，实现可以选择任何合适的格式来携带它，从 *BlindNonceGen*（第一个通信回合）传递给 *BlindSign*（第三个通信回合）。尤其是，实现可以选择将 *blindsecnonce* 隐藏在内部状态中，而不是通过一个 API 显式暴露，以防止调用者意外地重复使用一个 *blindsecnonce* 。 <a href='#jump-3-0'>↩</a>

4.<a id='note4'> </a>这可以帮助防范意外的 nonce 复用。一个全零的 *blindsecnonce* **必须** 导致后续的 *BlindSign* 调用失败。 <a href='#jump-4-0'>↩</a>

5.<a id='note5'> </a>这项检查不通过的概率可以忽略不及。 <a href='#jump-5-0'>↩</a>