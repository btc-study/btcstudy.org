---
title: '在硬件签名器上为哈希签名加速'
author: 'Blockstream'
date: '2026/12/18 18:27:31'
cover: ''
excerpt: '加速技术的原理和代价'
tags:
- 哈希签名
---


> *作者：Blockstream*
> 
> *来源：<https://blog.blockstream.com/making-hash-based-signatures-up-to-361x-faster-on-hardware-wallets>*



在我们[上一篇文章](https://blog.blockstream.com/hardware-wallets-post-quantum-signatures/)中（[中文译本](https://www.btcstudy.org/2026/09/01/are-hardware-wallets-ready-to-produce-post-quantum-signatures/)），我们测量了在硬件签名器生成基于哈希函数的签名需要花费多长事件。我们也提到，有技术可以加速这个过程，但并未提供具体的数据。本文就是想补上这个空白：在 Jade Plus 硬件签名器上，这些技术最多可以让签名加速 361 倍，具体则取决于所用的签名方案。在下文中，我们会展示这些技术是怎么工作的、代价又是什么。

首先，我们看来未采用加速技术以前，在 Jade Plus 上生成各方案的签名所需花费的时间：

| **Jade Plus**                                                | **规范**                                                     | **密钥生成** | **签名生成** |           |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------ | ------------ | --------- |
| **SLH-DSA-SHA2-128**                                         | [**链接**](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf) | 7,060 ms     | 52,850 ms    |           |
| **SPHINCS+ 2^40**                                            |                                                              |              | 43,280 ms    |           |
| **UXMSS (SHRINCS-L)**                                        | [**链接**](https://github.com/BlockstreamResearch/shrincs-specification/blob/main/shrincs_spec/main.pdf)  <sup><a href='#note1' id='jump-1-0'>1</a></sup> | 1,380 ms     | 1,480 ms     |           |
| **UXMSS (SHRINCS-B)**                                        |                                                              | 13,970 ms    | 14,000 ms    |           |
| **XMSS 2^10**                                                | [**链接**](https://datatracker.ietf.org/doc/html/rfc8391)    | 43,000 ms    | 43,030 ms    |           |
| **SHRINCS-BIP **<sup><a href='#note2' id='jump-2-0'>2</a></sup>（带状态部分使用不平衡的树结构，深度 = 255） | [**链接**](https://github.com/SHRINCS/shrincs-bip/blob/a5891ec5b360a732c097e1d6af1ae59515a2560a/SHRINCS.md) | 10,270 ms    | stateful     | 3,260 ms  |
|                                                              |                                                              |              | stateless    | 41,100 ms |
| **SHRINCS-BIP**（带状态部分使用平衡树结构，深度 = 10）       |           | 19,890 ms                                                    | stateful     | 13,680 ms    |

> 译者注：上表与下图的内容相同，表格提供了超链接。

![../images/making-hash-based-signatures-up-to-361x-faster-on-hardware-wallets/le-baseline.png](../images/making-hash-based-signatures-up-to-361x-faster-on-hardware-wallets/le-baseline.png)

上表中的所有数字都来自简单直接的实现。下文就解释我们可以如何优化这些实现。

## 为什么会有优化空间

两种结构性的特征，使得基于哈希函数的签名是容易加速的：

1. 它们是并行化的。生成一个签名意味着要运行大量的哈希压缩计算，而这些计算是互不干涉的：它们是一个又一个独立的 Winternitz 一次性签名（WOTS）实例（哈希链条），最后才汇集到默克尔树根；同一层级中，各个默克尔树又是相互独立的； 还有少量次数签名（FORS）树，也不共享状态。所以，生成签名的工作可以分散到硬件具有任何计算核心上，这些计算核心彼此之间无需协调，只有计算共同的默克尔根时，才需要交互。
2. 签名生成这个过程会重复密钥生成过程的许多一模一样的工作 —— 签名需要默克尔树上的认证路径，而这棵默克尔树在公钥生成的时候已经构造出来了。所以，一个幼稚的签名器会在每次签名时重新计算同一个位置的树叶和节点，但更高级的签名器可以缓存它们以备复用。 

因为这些属性，我们可以点出基于哈希函数的签名加速方案背后的主要想法：（1）使用尽可能多的计算核心；（2）通过存储中间结果来避免重复工作。所有优化都可以归入这两类中。

### 优化

已经有了许多具体的方案[可以加速基于哈希函数的签名](https://conduition.io/code/fast-slh-dsa/)，但绝大部分方案所要求的硬件资源，都是低功耗的签名器无法满足的。在最新的桌面端 CPU 上，SIMD（单个指令、多个数据）可以使用 “高级向量扩展（AVX）一次性计算 8 个哈希链条。在 AVX2 上，这意味着每秒可以完成大约 1,833 次密钥生成和大约 66 次签名；而 AVX-512 在此基础上还能提供 1.45 倍到 1.9 倍的加速。Intel CPU 的 SHA-NI 指令可以将签名时间再削减  8.7% 、验证时间再削减 23% 。GPU 甚至更强：CUDA 实现比单个 CPU 线程的实现（每 0.67 秒生成一个签名）快上大约  5,105 倍。

但是，硬件签名器既没有 GPU，也没有向量扩展。在这种约束下，就只剩下 4 种技术：

1. **中间状态缓存**。我们可以重复利用已经做过的计算。主要的案例就是 SHA-256  的中间状态 —— 我们可以仅哈希一个固定的前缀（有填充的 PK.seed ）一次，然后将中间哈希状态都缓存起来，后续的每次调用都从这个缓存开始。 <sup><a href='#note3' id='jump-3-0'>3</a></sup>
2. **硬件 SHA 加速**。一些微控制器是有 SHA-256 外围设备（peripheral）的。但如果不精心利用的话，每次哈希都请求然后释放，帮助就不大，因为哈希值比较短，启动成本才占主要部分。但如果为整个操作保持住它，它就能让[每次压缩都便宜几倍](https://github.com/DmitriiKJ/Jade/pull/1)。
3. **多线程**。如果签名器有多个计算核心，我们可以将哈希计算分散到不同核心，预计会得到成比例的加速（排除那些无法并行化的操作）。
4. **持久化缓存**。我们可以重复利用已经完成的多种错做。比如说，在密钥生成种我们要计算默克尔树叶子和节点，这些叶子和节点可以存储起来，以后每次签名都能直接使用。最大的问题是，我们需要多大的缓存空间、签名器又能给我们提供多少空间。

#### 密钥生成

密钥生成只能使用前面加速方案，而不能使用持久化缓存：道理很简单，缓存是重复利用以往计算好的数值，而密钥生成本身就是最先完成的操作，所以没有缓存可以利用。

Jade Plus 运行在双核心的 [ESP32-S3](https://www.espressif.com/en/products/socs/esp32-s3) 微控制器上，这就给了我们最起码的并行能力：两个线程。我们的实现包含了并行化的 WOTS 公钥计算、WOTS 研磨以及构造 FORS 树。

#### 签名生成

至于签名生成，优化的范围就大得多了。硬件 SHA 加速、多线程和中间状态缓存都能使用，而且最后还能使用持久化缓存：签名所需的叶子和节点，在密钥生成时都已知晓。并且，在各种方案的签名生成中，我们还用到了：

- 在 [SLH-DSA](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf) 变种中，我们缓存了顶层树的叶子。顶层树是唯一一棵出现在所有签名的认证路径中的树；缓存 hypertree  的其它层级只能获得大致是线性的加速，但内存占用会指数增加，对硬件签名器来说是无法采用的。
- 在 [UXMSS](https://delvingbitcoin.org/t/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/2158?ref=blog.blockstream.com) 和 SHRINCS 带状态部分使用不平衡树时，我们缓存树的所有叶子。
- 在 [XMSS](https://datatracker.ietf.org/doc/html/rfc8391) 和 SHRINCS 带状态部分使用平衡树时，我们使用 [BDS](https://link.springer.com/chapter/10.1007/978-3-540-88403-3_5) 算法，它让签名从 O(2<sup>h</sup>) 次哈希调用降低到  O(h) ，代价是存储  O(h) 个状态。

## 基准测试

我们为 Jade Plus 实现了这些[优化](https://github.com/DmitriiKJ/Jade/tree/hash_based_hwsha)，并为两种构造运行了密钥和签名生成的基准测试：无状态的哈希签名，比如 SLH-DSA 以及它的缩减的变种；带状态的哈希签名，比如 XMSS 和 UXMSS（使用不同的 OTS 参数）。硬件 SHA 加速和多线程是最先使用的，因为它们对两种操作都有帮助；缓存是最后使用的加速受到，只对签名有帮助。

我们在表格的每一项基准测试中都添加了一个系数（放在括号里面），表示在运行特定的优化之后， 相比我们一开始提供的基准测试结果，加速了多少。

### 硬件 SHA 加速和多线程

使用硬件 SHA 加速和多线程，两个计算核心带来了：

| **Jade Plus**                    | **密钥生成**      | **签名生成**      |                  |
| -------------------------------- | ----------------- | ----------------- | ---------------- |
| **SLH-DSA-SHA2-128**             | 1,485 ms (4.75x)  | 11,560 ms (4.57x) |                  |
| **SPHINCS+ 2^40**                |                   | 9,100 ms (4.75x)  |                  |
| **UXMSS (SHRINCS-L)**            | 548 ms (2.52x)    | 665 ms (2.23x)    |                  |
| **UXMSS (SHRINCS-B)**            | 3,500 ms (3.99x)  | 3,540 ms (3.95x)  |                  |
| **XMSS 2^10**                    | 10,750 ms (4.00x) | 10,750 ms (4.00x) |                  |
| **SHRINCS-BIP** **(unbalanced)** | 2,800 ms (3.67x)  | stateful          | 1,100 ms (2.97x) |
|                   |                  | stateless                        | 10,070 ms (4.08x) |
| **SHRINCS-BIP** **(balanced)**   | 4,890 ms (4.07x)  | stateful          | 3,790 ms (3.61x) |

![../images/making-hash-based-signatures-up-to-361x-faster-on-hardware-wallets/tithreading.png](../images/making-hash-based-signatures-up-to-361x-faster-on-hardware-wallets/tithreading.png)

请注意：ESP32-S3 有一个 SHA-256 外围设备，并且一次只能保持一项认为。所以，一个核心能够在这个加速器上运行哈希计算，但第二个核心就不能了，只能根据软件来运行亚希计算。所以两个核心的表现差别很大。如果两个核心都依赖于软件，那么只得到了 1.6 倍的加速。与加速器能带来大约 4 倍的加速相比，软件能够多使用一个核心最多只能贡献 1/4 的效果。因此，上表中的所有加速几乎都来自这个硬件加速器；只有在无法使用 SHA 外围设备的芯片上，多线程才显得重要。

### 缓存

使用硬件 SHA 和两个核心作为基础，我们添加了持久化缓存，包括：SLH-DSA 中的顶层树叶子、SHRINCS 带状态部分的所有树叶子，以及 XMSS 中的所有中间节点（根据 BDS 算法）。

| **Jade Plus**                    | **密钥生成**      |       | **签名生成** | **所需存储空间** |
| -------------------------------- | ----------------- | ----------------- | ---------------- | ----------- |
| **SLH-DSA-SHA2-128**             | 1,485 ms (4.75x)  |  | 10,070 ms (5.25x) | 8,208 bytes |
| **SPHINCS+ 2^40**                |                    |    | 7,650 ms (5.66x) |             |
| **UXMSS (SHRINCS-L)**            | 548 ms (2.52x)    |    | 118 ms (12.54x) | 3,056 bytes |
| **UXMSS (SHRINCS-B)**            | 3,500 ms (3.99x)  |    | 197 ms (71.07x) | 2,288 bytes |
| **XMSS 2^10**                    | 10,750 ms (4.00x) |   | 119 ms (361.60x) | 737 bytes |
| **SHRINCS-BIP** **(unbalanced)** | 2,800 ms (3.67x)  | stateful          | 64 ms (50.94x)   | 4,112 bytes |
|                  |             | stateless                        | 8,420 ms (4.88x)  | 8,208 bytes       |
| **SHRINCS-BIP** **(balanced)**   | 4,890 ms (4.07x)  | stateful          | 101 ms (135.45x) | 749 bytes   |

![../images/making-hash-based-signatures-up-to-361x-faster-on-hardware-wallets/ble-caching.png](../images/making-hash-based-signatures-up-to-361x-faster-on-hardware-wallets/ble-caching.png)

缓存在带状态方案上有重大效果，但对无状态方案提升不大。因为，正如我们说的，在 SLH-DSA 和 SPHINCS+ 中，只有 hypertree 最顶端的那棵树才有缓存的意义，缓存顶层以下的树只能获得线性加速，但内存占用会指数级上升。最显著的提升是 XMSS ，BDS 将签名时间降低到 119 ms —— 与为优化的版本相比，加速了 361 倍 <sup><a href='#note4' id='jump-4-0'>4</a></sup>。

### 总结

![../images/making-hash-based-signatures-up-to-361x-faster-on-hardware-wallets/ble-summary.png](../images/making-hash-based-signatures-up-to-361x-faster-on-hardware-wallets/ble-summary.png)

## 签名器可以管理多少 “密钥”？

缓存是以存储换速度，所以，我们自然要问关于容量的问题：一个签名器可以持有多少 “密钥”？在这里，一个 “密钥” 意味着为一种签名方案的一个实例持有的所有缓存数值，所以，密钥的数量就是能够放进去的实例的数量。

但是在此之前，我们先看看 Jade 可以分配多少空间给缓存。

### 存储的结构

Jade Plus 签名器中的 ESP32-S3 有 8 MB 的闪存内存（flash memory），是分区的。其中最大的是两个负责 over-the-air（OTA）升级的分区，每个都持有 4 MB 以存储固件。一个单独的非易失性存储（NVS）分区，是我们意图用于缓存的，当前保留了 64 KB 的空间，但可以扩展。不过，OTA 分区对它的应用场景来说其实太大了：固件副本只有 1.4 MB 。各收缩 2 MB，就能给 NVS 腾出 4 MB 的空间。

Jade V1 更紧张一些：固件需要 1.3 MB ，但 ESP32 本身只有 4 MB 的缓存（每个固件分区不到 2 MB），所以，实在要收缩这些分区，虽然能做到，但已经不推荐了。

这就产生了 3 种预算。Jade 要为自己的数据预留 4 KB 的 NVS 空间，剩余空间可以用于缓存：在 Jade V1 上， 可以使用 12 KB（总空间 16 KB）；在普通的 Jade Plus 或者 Jade Core 上，可以使用大约 61 KB（总共 64 KB），并且还有 4 MB 的额外布局空间。

### 结果

根据上文的缓存大小表格，每个密钥需要占用的空间：不使用缓存，一个密钥占用 100 字节；XMSS 状态占用 753 字节；SHRINCS-BIP 方案的带状态部分使用平衡树，751 字节；带状态的 UXMSS 缓存需要  3,140 字节；SHRINCS-BIP 方案的带状态部分使用不平衡树，4,196 字节；XMSS/UXMSS 完整的（带状态 + 无状态）缓存， 分别是 8,945/11,332 字节；SHRINCS-BIP 方案的带状态部分使用 平衡树/不平衡树 的完整缓存，分别是 8,943/12,388 字节。

![../images/making-hash-based-signatures-up-to-361x-faster-on-hardware-wallets/search-team.png](../images/making-hash-based-signatures-up-to-361x-faster-on-hardware-wallets/search-team.png)

![../images/making-hash-based-signatures-up-to-361x-faster-on-hardware-wallets/ey-capacity.png](../images/making-hash-based-signatures-up-to-361x-faster-on-hardware-wallets/ey-capacity.png)

如果加上额外的空间，Jade Plus 可以持有 338 各密钥对，同时缓存 SHRINCS-BIP 的带状态和无状态部分。无法分配这么大空间的签名器最好只为带状态部分缓存：这样依然能存储数十个密钥对，并且签名时间在几百毫秒量级（甚至在单核心上也是如此），而存储成本只是几分之一。在这种情形下，无状态签名依然较慢，这可以接受，因为无状态方案只考虑备用情形；若要缓存它，额外的 8.2 KB 只换来节约 16% 的签名时间。

### 注

1.<a id='note1'> </a>虽然 SHRINCS-L 规范定义了 swn=140 ，这个实现使用 swn=96 以避免过度研磨。 <a href='#jump-1-0'>↩</a>

2.<a id='note2'> </a>SHRINCS-BIP 在上一篇文章中没有经过基准测试。我们在这里加上，是因为这个 BIP 草案已经发布了。 <a href='#jump-2-0'>↩</a>

3.<a id='note3'> </a>因为 SLH-DSA 标准允许中间状态缓存并推荐这样做，所以最初的基准测试（上一篇文章）已经用上了中间状态缓存，所以我们无法展示使用它和不使用它的普通变种的效率差异。 <a href='#jump-3-0'>↩</a>

4.<a id='note4'> </a>有可能 SHRINCS 会支持更大的 XMSS 树（树高 h=15 甚至 20）（用于带状态部分）。对于这样更大的树，我们可以期待比 361 倍更大的加速。 但这样一来，密钥生成和冷签名在低功耗设备上将变得极为昂贵。 <a href='#jump-4-0'>↩</a>