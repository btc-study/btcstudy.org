---
title: '穿越噪音：比特币依然安全'
author: 'Blockstream'
date: '2026/12/05 20:44:03'
cover: ''
excerpt: '比特币开发从未短视'
categories:
- 比特币主网
tags:
- 文化
Mathjax: true
---


> *作者：Blockstream*
> 
> *来源：<https://blog.blockstream.com/why-bitcoin-remains-secure>*



最近，来自云服务厂商 Cloudflare 的首席执行官 Matthew Prince 的评论，以及一份来自美国政府机构的联合声明，引爆了人们对人工智能威胁密码学（进而威胁比特币）的恐惧。一些人将关于 RSA 和椭圆曲线密码学（ECC）的模糊警告解读为比特币的生存威胁。

我们认为，这种担忧有些过虑了。

## 比特币所依赖的椭圆曲线并没有被攻破

比特币并不使用 “RSA”。 比特币的数字签名方案依赖于 secp256k1 这条椭圆曲线（在诸多地址类型中，使用的是 ECDSA 方案；在近期增加的 Taproot 地址中，使用的是 Schnorr 签名方案）。Prince 的建议 —— “假设所有使用 RSA 或椭圆曲线密码学的东西” 都在波及范围内 ——  夸大了实情，而且混淆了不同的系统。

> 译者注：“RSA” 是一种被广泛使用的公钥密码学系统，可用于非对称加密和数字签名，其安全假设是所谓的 “离散对数难以计算/质数分解难题”，即简单来说，人们之所以无法从一个 RSA 公钥反算出其私钥，是因为难以知晓一个很大的数是哪两个质数的乘积，并非理论上无法做到，而是所需使用的运算资源过于庞大/时间太长。
>
> 就译者所知，在近期关于 RSA 的风言风语中，唯一公开了的相关工作是谷歌在 2026 年 11 月出版的六篇论文（据称在人类研究员给出提示后不再干预、完全由 AI 完成）中的两篇。其一为《[Unconditional Integer Factorization in Time](http://github.com/google-research/google-research/tree/master/cogentic_research_papers/integer_factorization) $L_{N}[1/3, O(1)]$》 ，其二为《[Discrete Logarithms in Finite Fields of Fixed Characteristic in Sub-Quasi-Polynomial Time](https://github.com/google-research/google-research/tree/master/cogentic_research_papers/discrete_logarithm)》。
>
> 译者没有能力阅读和评价这些论文。后者应与 RSA 无关，因为 RSA 并不是在 “Small Characteristic（小特征）” 的有限域上工作的。硬件签名器厂商 Ledger 的 CTO Charles Guillemet 则[解释](https://x.com/P3b7_/status/2125717404374475179)说前者的工作并不是提出一种更快的因式分解算法，而是为已知最快的算法（“数域筛法”）的计算复杂性首次作出完整的证明。

更早的关于 AI 攻破 RSA 的谣言可以追溯到 [AI 公司 Anthropic 的一组研究论文](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf?ref=blog.blockstream.com)。但正如 Adam Back [指出的](https://x.com/adam3us/status/2128378072122695864?ref=blog.blockstream.com)：这些论文没有攻破任何东西，甚至跟 RSA 无关。

而作为比特币签名的基础的 “椭圆曲线离散对数问题” 和用在挖矿和地址派生中的 SHA-256 哈希函数，在所有已知的攻击下，目前还是安全的。

> 译者注：部分人士声称新的进展可以降低求解椭圆曲线离散对数问题（从椭圆曲线公钥求解私钥）的计算难度，其说法是，可以将 256 比特的椭圆曲线公钥的比特安全性从 128 位（256 的 1/2）降低到 85 位（256 的 1/3）。
>
> 此处涉及的概念是 “比特安全性”，指的是运行已知最优的算法，攻破一个密码系统所需的计算量。比如 “128 比特的安全性”，指的是要运行 “2 的 128 次方这么多次基本运算”。译者只确定（有多个信源交叉求证）256 位的椭圆曲线公钥在目前确实只能提供 128 比特的安全性。至于如何削减到只有 85 位，这些人士没有明说。如果这些人士认为与上文提到的谷歌 AI 论文有关，那可能是一种误解。
>
> 即便只有 85 位，在当前的计算机算力下，也可以认为是安全的。在这一点上，良好的比特币地址使用习惯（不要重复使用地址）可以提供安全性好处。

比特币也不使用 ML-DSA —— 这是 NIST（美国国家标准与技术研究院）标准化的一种基于 “格” 的（lattice-based）签名方案，Anthropic 的论文提到了这种方案；量子计算机也还在实验阶段。有能力反算 256 比特 ECC 公钥的计算机还遥不可及，即便是以最乐观的时间线来估计，也还需要好几年时间，所以我们可以作出有针对性的准备。

> 译者注：已知足够大体量的量子计算机可运行 “Shor 算法”，在多项式时间内求解离散对数难题（此种对计算复杂度的削减或者说计算时间的加速，比近期引发讨论的这些进展更加接近 “破解” 一词的字面含义）。这种算法在 1994 年由 Shor 提出，但能够运行它的这么大规模的量子计算机还不存在。原文在这里强调的是，哪怕按最乐观的估计，也还要好几年才能开发出这样的量子计算机。

## 官员们没有发现迫切的威胁

而这份关于近期 AI 发现的[联合公开声明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities?ref=blog.blockstream.com)，则来自 NSA（美国国家安全局）、CISA（网络安全与基础设施安全局）和美国国家网络安全主任办公室。这份安全声明说，美国的 AI 公司们 “*已经披露了影响部分服役中密码学安全性的发现* ”，但并没有指出是哪些发现。它的结论是：“*与这些技术公司商讨后，我们当前的评估是，近期 SI 的进步并未对密码学造成迫近且广泛的威胁* ”。

这些机构依然希望我们马上开始升级，呼吁行业和政府 “*迅速升级我们的电子基础设施* ”。Amazon、Anthropic、Google、Microsoft、OpenAI 以及 Oracle [在同一天表态支持该声明](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography?ref=blog.blockstream.com)，呼吁各组织尽快迁移到 NIST 后量子密码学标准。

Adam 的解读是一样的。本周在 Strive 接受采访时，他[说](https://x.com/IIICapital/status/2128588893859488191?ref=blog.blockstream.com) CISA 的建议 “*似乎非常清楚，就是对当前的算法没有影响* ”。

## 比特币的后量子升级已经在路上

今天，九位比特币开发者，其中包括 Blockstream 研究部门的 [Jonas Nick](https://x.com/n1ckler?ref=blog.blockstream.com) 和 [Tim Ruffing](https://x.com/real_or_random?ref=blog.blockstream.com) ，[自告奋勇](https://x.com/murchandamus/status/2128599459823259731?ref=blog.blockstream.com)将比特币的后量子签名方案当成最优先事项，并计划在 2027 年 1 月结束之前形成一系列草案。这些开发者是以个人签名的，也表示他们 “并未知晓任何具体的攻击，也没有获知未公开的信息”。

这些工作延续了我们很长时间来一直在做的时。Blockstream 研究部门一直关注最保守的后量子升级路线：基于哈希函数的签名方案。

- [**SHRINCS**](https://blog.blockstream.com/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups)，这是 [Jonas Nick](https://x.com/n1ckler?ref=blog.blockstream.com) 和 [Mikhail Kudinov](https://x.com/kudinov_mikhail?ref=blog.blockstream.com) 提出的、为比特币的约束而优化的基于哈希函数的签名（[中文译本](https://www.btcstudy.org/2026/03/25/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/)）。
- Blockstream 研究部门已经测试了[现有硬件签名器生成后量子签名的能力](https://blog.blockstream.com/hardware-wallets-post-quantum-signatures)（[中文译本](https://www.btcstudy.org/2026/09/01/are-hardware-wallets-ready-to-produce-post-quantum-signatures/)）。
- 今年 8 月，SHRINCS 研讨团队为之提出了[第一个 BIP 草案](https://groups.google.com/g/bitcoindev/c/HbVboXIFiG8?ref=blog.blockstream.com)，供社区审核
- 在近期[在 MARA Foundation 的访谈中](https://x.com/n1ckler/status/2123496846094114864?ref=blog.blockstream.com)，Nick 和 Kudinov 直接回答了对这个方案的批评，并给出了形成一个 BIP 的计划。目标是让比特币的持有者拥有一种能够抵抗量子计算的地址类型，可以在实际派上用场之前迁移。

## 比特币开发从未短视

我们严肃看到后量子和 AI 风险，因为比特币的安全性必须能够对抗未来的强大敌手。这就是为什么我们偏爱高可靠性的基于哈希函数的设计，而不是更少被审核的替代分案；这也是我们一直双管齐下，推进传统优化和量子可靠性研究的原因。

比特币一贯使用保守的、公开审核过的密码学，它的后量子也会沿着相同的道路前进。

想要了解我们为比特币准备应对量子计算机的全景，请看我们的 [quantum 主题页](https://blockstream.com/quantum/)。

以及：

- [在 SHRINCS 挑战赛中帮助我们缩减比特币的后量子签名大小](https://blog.blockstream.com/shrincspl-us-challenge)
- [阅读 SHRINCS 论文](https://eprint.iacr.org/2025/2203?ref=blog.blockstream.com)

（完）