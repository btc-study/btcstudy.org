---
title: 'Waystone：比特币密码学升级提议'
author: 'sipa'
date: '2026/12/19 22:30:56'
cover: ''
excerpt: '我们正在讨论的是比特币通往更强密码学的道路上的一段，但也许还没到终点'
tags:
- 量子抗性
---


> *作者：sipa*
> 
> *来源：<https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789>*



感谢在我们更早的[提议帖子](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338)（[中文译本](https://www.btcstudy.org/2026/12/09/design-for-a-bitcoin-cryptography-upgrade/)）以及相关讨论（[升级的必要性](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3578)、[叶子脚本类型](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288)以及[禁用预期](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485)（[中文译本](https://www.btcstudy.org/2026/12/15/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/)））中留下评论的诸位。基于这些反馈，我们对提议本身作了一些变更。新版本用名 “Waystone”。

## Tripwire

最重要的变更是**移除 Tripwire 机制**以及禁用预期。我们最初的目标是一步到位地避免长期依赖于 secp521r1 曲线（也就是 P-521 曲线）的安全假设，所以通过一种花费 NUMS 点的 tripwire 机制来建立一种如果证明它不安全就会禁用它的预期。我们收到了许多反对这种方法的意见，而这样的迁移如果没有共识、没有对新输出的采用，就会止步不前。所以，我们放弃了这种想法。

这样一来，也就不再必须设置备用的 SHRINCS 花费分支，尽管从技术上来说依然可以做到。这也是关注点的切换：我们将以接受 secp521r1（可选搭配 secp256k1）的便利性为优先事项，代价是让未来迁移到更强的密码学（无法排除这种可能）变得更加复杂。最近引发人们怀疑更小椭圆曲线安全性的事态，也是这种优先考虑的理由。

一种 *可选* 的 Tripwire 特性依然是有用的，但不像之前的方法那样会覆盖 secp521r1 的所有用法（除了与 SHRINCS 搭配的那些）， 可选的机制不需要捆绑密码学升级，并且可以单独讨论，甚至可以以后再通过一次单独的共识变更来添加。比如说，可以添加一种新的叶子类型，使用跟下文所属的叶子类型相似的语义，只不过加入了 Tripwire，而最初的叶子类型会保持不变。这也为探索自定义禁用机制的其它形式打开了可能，比如通过 “[矿工锁定](https://groups.google.com/g/bitcoindev/c/aWYtPLVPZ3U/m/htpzI5r3AgAJ?pli=1)” 或者 “[SCRAM](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/100)”，它们允许显式指定触发锁定的 UTXO 。因此，在为了推进核心提议本身的念头下，我们从中完全移除了 Tripwire 。

## 提议

具体来说，我们现在的提议是添加 P2MR 输出（按照 [BIP-0360](https://github.com/bitcoin/bips/blob/01b72c1d9261c9c8fef2708387824180c217ee4f/bip-0360.mediawiki) 的描述），以及一种叶子类型作为它的脚本树叶子。它的语义与 [BIP-0342](https://github.com/bitcoin/bips/blob/01b72c1d9261c9c8fef2708387824180c217ee4f/bip-0342.mediawiki) 的一样，使用完全相同的操作码，包括 `OP_CHECKSIG`、`OP_CHECKSIGVERIFY` 和 `OP_CHECKSIGADD`。但是，所有公钥都有一个前缀字节（如 [CHECKSIGMUX](https://github.com/pqc-workgroup/CHECKSIGMUX/blob/81bcdb2182341e15ad38089888eac635d4da228413d8a03e904558b90e5d54b6/leaf-version-0xc2.mediawiki) 提议所述），以表明该公钥的类型（`secp256k1`、 `secp521r1` 或 `SHRINCS`），或者是混合类型。[堆栈大小限制](https://delvingbitcoin.org/t/handling-pq-signatures-on-the-stack/3128)变更为能够处理更大的 SHRINCS 签名，但仅能用于部分操作码。

可以使用的公钥类型组合有：

1. `secp521r1`（即 P-521）曲线上的基于 Schnorr 的签名方案，公钥大小为 66 字节，签名大小为  131 字节。
2. `SHRINCS`（[BIP-0363](https://github.com/bitcoin/bips/pull/2407) ）签名，使用 48 字节的公钥，无状态签名大小为 5777 字节，带状态签名的大小从 548 到 4615 字节。
3. 混合类型，其公钥和签名是上述 (1) 和 (2) 的结合，其中 `SHRINCS` 签名也涵盖 `secp521r1` 签名（以实现不可熔融性，只要 `SHRINCS` 是不可熔融的）。
4. (1)、(2)、(3) 的变种，带有一个 `secp256k1` [BIP-0340](https://github.com/bitcoin/bips/blob/01b72c1d9261c9c8fef2708387824180c217ee4f/bip-0340.mediawiki) 公钥和签名，等于是在当前服役的方案上获得额外的安全性。

这里面没有单独使用 `secp256k1` 的选项。我们坚决认为，一项明确为了引入更健壮的密码学的提议，如果不削减对 256 比特 ECC（椭圆曲线密码学）的依赖，将无法达成目标。此外，能够在链上观察到哪些资金实际转移到了更强密码学假设中，也是有用的。也就是说，这意味着任何以 “bc1z” 开头地址的地址都是 “即便 secp256k1 安全性被削弱了也依然是安全的”。

![1857](../images/waystone-bitcoin-cryptography-upgrade-proposal/637x500.png)

## 理由

### 为什么要使用 secp521r1（即 P-521）？

Secp521r1 是经过标准化的最大的素数域椭圆曲线。使用一种标准化的曲线，可以降低迁移的阻力，这对其成功极为关键。[近期的发现](https://www.anthropic.com/research/ecdsa-curve-origins)揭晓了该曲线的参数的源头，所以其参数乃经过精心挑选以弱化它的概率极小。

### 为什么不使用 secp384r1（即 P-384）？

一项安全假设一旦进入比特币，就很难移除。 我们宁愿过度谨慎，也要降低在短期内需要再次迁移的可能性。考虑到近期关于椭圆曲线密码学安全性的顾虑，我们认为，secp521r1 所提供的额外安全冗余，是值得的。

### 为什么要显式表示混合公钥类型？

虽然在脚本语言中，直接求值混合类型也是可以做到的（例如，通过为每一种签名方案设置一种单独的操作码，或者直接为每一种签名方案设置公钥前缀字节），这样做会有一些缺点。显式表示可以避免签名类型较弱而带来签名熔融性的顾虑（如果它们真的被攻破的话）。在将现有的逻辑移植到新的输出类型时，这样做所需的变更也更少，所以迁移可以更快、更符合直觉。

### 为什么不使用 ML-DSA 或其它已经标准化的后量子密码学？

近期在基于格的密码学上的突破，以及其它不基于哈希函数的后量子密码学系统未经历练，都带来了一些顾虑：我们今天选择的具体参数，在未来可能被发现是不安全的。虽然我们认为，在未来给比特币添加其它后量子密码学系统，可能是有意义的；但是，今天就要为它们挑选出一个方案和参数、预期它能长期保持安全，我们感觉是不现实的，尤其在时间有限的前提下。

### 为什么要使用 SHRINCS？

SHRINCS（[BIP-0363](https://github.com/bitcoin/bips/pull/2407)）是基于哈希函数的：它的设计使其安全性完全依赖于 SHA256，这是比特币已经依赖、而且根本上依赖的东西。它产生的签名最大体积是 5,777 字节（相比之下， SLH-DSA-SHA2-128s 是 7,856 字节）。这条路径的签名和验证都符合 FIPS 205 标准化算法，允许抗量子的硬件签名模块签名比特币交易。能够可靠地管理状态的签名器，可以使用一条优化的签名路径，所产生的签名只有 548 字节

### **为什么使用 P2MR 构造、而不是 Taproot 构造？**

隔离见证的设计禁止非隔离见证的输出拥有见证数据，并且见证程序的大小被限制在 40 字节。因为我们无意在这种输出类型中提供单独的 secp256k1 签名（当然，也没有强制要求提供哪种签名），一种 Taproot 构造是不可行的。使用更长的见证程序，将要么需要一次硬分叉，要么需要新的一个类似于隔离见证的软分叉，来添加一种新的 wtxid 格式、新的 P2P 消息、交易序列化方法，等等。

### 关于 ECDSA 呢？

我们考虑过同时添加一种 ECDSA 选项，以增加跟现有硬件和软件库的兼容性。但是，似乎好处也不大，因为各个实现都肯定想要支持[密钥派生](https://delvingbitcoin.org/t/exploring-p-521-for-bitcoin-bip-32-schnorr-and-musig2/3723)（比如 [BIP-0032](https://github.com/bitcoin/bips/blob/01b72c1d9261c9c8fef2708387824180c217ee4f/bip-0032.mediawiki)），这样就不可避免需要定制。此外，初步的基准测试表明， ECDSA 的验证显著慢于 Schnorr 。因此，添加它的好处比不过在共识中添加又一种签名方案的复杂性。

新输出的实现将依然能从现有的支持 secp521r1 的代码库中获得很大好处（通常，为了支持 secp256k1，也已经在使用这些代码库），哪怕需要在此基础上添加 Schnorr 和密钥派生。

### 为什么会叫作 “Waystone”？

“Waystone（里程碑）” 是一种放在路边的石头，用于标记道路以及你已经走了多远。我们正在讨论的是比特币通往更强密码学的道路上的一段，但也许不是最后一段。感谢 [@stutxo](https://delvingbitcoin.org/u/stutxo) 的命名建议。

