---
title: 'Hashcover：以最小成本帮助比特币挺过 ECC 崩溃'
author: 'hashcover'
date: '2026/12/14 16:42:51'
cover: ''
excerpt: '一个重要目标是让其自身的安全性能够长于其依赖的任何一个密码系统的寿命'
tags:
- 量子抗性
---


> *作者：hashcover*
> 
> *来源：<https://hashcover.org/>*



对比特币来说，一个重要目标是让其自身的安全性能够长于其依赖的任何一个密码系统的寿命。虽然我们还没找到任何关于 ECC（椭圆曲线密码学）崩溃的可靠证据，但谨慎和未雨绸缪是有道理的。

**Hashcover** 是一项提议，意图让比特币准备好应对 ECC 被发现弱点的可能性 —— 并且是以侵入性尽可能小的方式。这是由其他比特币开发者所提出的[一项更早的提议](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade)（[中文译本](https://www.btcstudy.org/2026/12/09/design-for-a-bitcoin-cryptography-upgrade/)）的子集。

我们认为，使用范围更小、更简单的提议，让用户有更多的灵活性来处理可能需要迁移到新的密码系统的情形，对比特币是更好的。

本提议的主要目标是，在一个新的语境下保持比特币现有的安全保证和功能性；同时，由于在这个新的语境下，可以使用基于哈希函数的签名方案，用户可以自选添加它来获得**额外的安全性**。

## 设计哲学

1. 正确的方法是以尽可能小的变更来解决 ECC 出故障的可能性。
2. secp256k1 即使其安全性被削弱了，也依然是很有用的。
3. P2MR 在其所属的领域是一个有用的概念。
4. 其它密码学方案可以渐进地考虑，但不应该在没有清晰的理由时包含进这项 “修复措施” 中。
5. 使用基于哈希函数的签名方案不应要求用户接受与这种新方案无关的新假设或规则。

## 细节

Hashcover 是一个简单的提议，在比特币中实现两项变更

1. Pay-to-merkle-root（ `P2MR`）：一种方法，可以高效地将脚本树隐藏为一个哈希值。
2. [SHRINCS](https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md) 签名验证：一种紧凑的基于哈希函数的签名方案，具有量子计算抗性。
   - 具体的操作码格式和执行语义还在开发中。

但是本提议将不会再包含其它重大变更。

## 路线图

- 开发初步实现以及所有配套的 BIP
  - BIPs: [`bitcoin-hashcover/bips`](https://github.com/bitcoin/bips/compare/master...bitcoin-hashcover:bips:p2mr-checkshrincs)
  - 实现：[`bitcoin-hashcover/bitcoin`](https://github.com/bitcoin-hashcover/bitcoin/tree/p2mr-checkshrincs) ，[`rbitcoin`](https://github.com/rbitcoin-org/rbitcoin)
- 全面测试
- 等待更多 信息/社区共识

## 其它提议有何缺点？

本提议的作者们认为，第一种引入 SHRINCS 的提议有有一些缺点，哪怕在[恢复支持 secp256k1 曲线之后](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/6)。

### tripwire

“tripwire” 是一个复杂的、新奇的设计，其动机并不明确。

（译者注：“tripwire” 机制是，如果有人能发布一个 NUMS 点的 私钥/签名 —— 表明已经有设备能够从公钥直接求解私钥，就自动触发整个网络禁止使用 ECC 来花费钱币。）

即使 secp256k1 被发现了一个弱点使得 tripwire 会被触发，也并不必然表示这条曲线就毫无用处。相反，有可能甚至是大额资金都依然能在此方案下安全地保管，其它依赖于它的现有系统（比如 MuSig2 和各种 layer 2 构造）也是如此。

SHRINCS 的见证数据体积是非常打的，所以用起来很昂贵。如果 tripwire 触发，用户们将被迫进入这种用法，在许多情形下都是没有必要的。而且，基于哈希函数的签名的编程能力也是相当有限的。

tripwire 提议也是不清晰的；其支持者们暗示它只是一种督促工具，用来让钱包开发者们在钱包中内置 SPHINCS 花费路径，但无意真正被使用。但是，它依然是一种具体的机制，可能被滥用来禁用所有新输出类型中的 secp256k1 花费方法。

本提议的作者们认为，tripwire 主要关系的是有争议的 “冻结/烧掉 钱币” 的辩论，从根本上来说跟新功能是可以分离的，并且最好安排在别的场合。

### P-521 ECC

加入 P-521 ECC，在现在这个时间是没有必要的，而且如果真的有需要，也可能单独完成。它也可能不是我们要 “升级” 去的正确 ECC 原语。应该考虑将我们已在使用的 Koblitz 曲线[推广到](https://x.com/GrapheneOS/status/2130889592043929944)更大的数域。

### 为什么不留在现有的输出类型？

原有提议的一些支持者们说，“如果你不喜欢这个新的提议，你可以继续使用现有的输出类型呀”。

“沉默不语” 是有真实后果的，尤其是如果某个用户担心 ECC 安全性被削弱的可能性、又不同意原有提议的哲学的话。

留在 segwit v0 地址（P2WPKH/P2WSH）意味着要依赖于 ECDSA、无法用上 Taproot 所带来的好处（Ark、安全保险柜、继承方案，等等）。ECDSA 的安全证据也比 Schnorr 要弱。

留在 taproot 地址、但另一些人迁移到新的输出类型，会将一个匿名集分裂成两个，从而导致每个人的隐私性都恶化。它也基本上意味着更多暴露在稳态的 ECC 弱点中，因为 taproot 地址的顶层公钥没有哈希值遮挡。

比特币开发的讨论，也一贯倾向于只添加新的脚本功能到最新的输出类型中。也许隔离见证 v0 和 v1 地址，也会在本提议（以及类似提议）合并后被认为是 “遗留脚本”，这样，如果用户想要从未来的升级中受益，就要接受更加严格的用法语义。

### 更简单的路径

我们认为，直接在相似的比特币脚本语境中给用户提供一种新的 SHRINCS 验证操作码，有许多好处：简化变更、钱包实现保留选择性、任何现有的脚本编程能力都可以使用 P2MR 。

## 实现哲学

我们将为本提议准备一种基于 `Bitcoin Core` 代码库的实现。我们希望保持一种极简的、可以 rebase 的代码变更，当且仅当本提议被广泛采用。

## 链接

- [`bitcoin-hashcover/bitcoin`](https://github.com/bitcoin-hashcover/bitcoin/tree/p2mr-checkshrincs)：实现，基于 `Bitcoin Core` 的一个分支
- [`bitcoin-hashcover/bips`](https://github.com/bitcoin/bips/compare/master...bitcoin-hashcover:bips:p2mr-checkshrincs)：BIP 草案
- [`rbitcoin`](https://github.com/rbitcoin-org/rbitcoin) ：第二种实现
- [`libbitcoin-system#2242`](https://github.com/libbitcoin/libbitcoin-system/pull/2242) ：Libbitcoin 的 Hashcover 支持
- [SHRINCS](https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md) ：签名方案规范
- [原有提议](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade) ：本工作所针对的 Delving Bitcoin 帖子
- [hashcover.space](https://hashcover.space/) ：SHRINCSnet（Hashcover signet）的区块浏览器网站
- [GitHub](https://github.com/bitcoin-hashcover) ：其它内容

## 参与者署名

如果你是在一个比特币实现（或者相关实现）上拥有卓越 PoW 的工程热，我们欢迎你帮助编辑 BIP、测试实现并开发基础设施。请联系我们。

（译者注：具体名单此处不附。）

（完）