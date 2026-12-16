---
title: '一些关于 Tripwire 的想法'
author: '0300dbdd1b'
date: '2026/12/16 17:57:00'
cover: ''
excerpt: '对 Tripwire 的支持和反对'
tags:
- 量子抗性
---


> *作者：0300dbdd1b*
>
> *来源：<https://delvingbitcoin.org/t/some-thoughts-on-tripwire/3527/2>*
>
> *文中出现的 “原提议”，除非专门限定，否则指的都是《[一种比特币密码学升级设计](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/1)》（[中文译本](https://www.btcstudy.org/2026/12/09/design-for-a-bitcoin-cryptography-upgrade/)）。*



我一直在关注围绕 “Tripwire” 的讨论，并且希望分享我对这个提议 —— 作为一种强制机制时，以及作为一种可选机制时 —— 的想法。 

“强制” 在这里的意思是，必须要接受这种禁用语义才能使用新的 ECC-only （仅使用椭圆曲线密码学）功能，并不是说采用这种输出类型本身是强制的。

（译者注：“Tripwire” 机制的大致原理是，在链上发布一个 NUMS 点，当且仅当有人能发布这个公钥的签名，就禁用一定范围内的椭圆曲线花费方法。由于该公钥是凭其坐标值特征直接选出的，并非从私钥计算而来，因此，如果有人能发布其私钥，就表明已经有办法在对应大小的椭圆曲线上从公钥直接求解私钥。）

## 为什么要使用 “Tripwire”？

在《[一种比特币密码学升级设计](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/1)》一文（[中文译本](https://www.btcstudy.org/2026/12/09/design-for-a-bitcoin-cryptography-upgrade/)）中，Tripwire 被描述为：

> 一种博弈论机制（game-theoretical mechanism），用于激励会让未来升级变得更容易的用法。

正如 sipa 在[最初的邮件组帖子](https://www.mail-archive.com/bitcoindev@googlegroups.com/msg01763.html)中解释的：

> 实际上并不指望这种断路器会被触发。

真正的期望是，ECC-only 的脚本树叶子最终会通过一系列的软分叉来禁用。Tripwire 只是为了让这种预期变得可信，并且影响用户和（背后的）钱包开发者的行为。

将这种预期嵌入共识中的道理，如 sipa [所解释的](https://www.mail-archive.com/bitcoindev@googlegroups.com/msg01763.html)：

> 未来的生态系统就不会被这些东西困住

今天的协议设计者的意图，并不能保证未来的生态系统会同意禁用 ECC 。

jonasnick [解释说](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/4)：

> 在 Tripwire 触发之前就禁用，并不会造成没收。

支持者们主张，通过让禁用成为这种输出类型的共识规则的一部分，后续真正禁用 ECC 的软分叉就不会有那么大的争议，因为用户们已经同意了被这种规则主导的花费条件。

从这个角度看，Tripwire 建立了一种更强的承诺，但是，这种承诺是不是好的（desirability），还要取决于禁用本身是不是好的。

因此，这里提出两个问题：**建立一种禁用密码学的预期是不是好的**，以及，**Tripwire 是不是一种合适的方法**。

## 钱包和 PQC（后量子密码学）采用

在《[ECC 和 PQC 脚本使用分别的叶子类型](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/8)》帖子中，sipa 主张，如果没有禁用的预期：

> 显然，几乎所有人都会固执于 ECC ，因为它的效率和它所提供的特性
>

这里的顾虑是，钱包开发者可能会只实现 P-521、不实现 SHRINCS 复原路径，因为前者足以构造和花费输出，并且用法更加接近于现有的钱包架构。

key [表达了相关的顾虑](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/108)：

> Tripwire 给了钱包制作者一个从一开始就开发和测试备用花费路径的理由。
>

这跟可能把钱放在那里、几年都不动、并且希望他们的钱包已经代替他们参与了密码学迁移的用户， 关系特别重大。

然而，**在所用的密码学被攻破后会丢失资金的风险，已经提供了一种采用更强密码学的激励**。

在乎量子抗性的用户可以向他们的钱包开发者要求支持 PQC，或者迁移到有这种支持的钱包实现。相应地，钱包开发者也有激励来满足这种需求。

钱包的默认模式、实现标准和工具链，也可以鼓励使用 PQC 复原路径，无需让最终禁用成为悬在 ECC 功能头上的利剑。

用户和钱包开发者并不总会作出最优的安全决策，但光凭这一点，**无法**证明在共识层添加额外的激励是必要的。

而且，这种额外的激励也是有代价的。

在[最初的提议](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/1)中，其中一个支持使用混合签名的理由是这样的：

> 钱包实现问题也让人担心。
>

然而，禁用仅使用 ECC 的叶子，正好会让遭遇这种实现问题的资金变得永远无法花费。

正如 niftynei [指出的](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/16)：

> 用户能够复原钱包的概率，在被削弱乃至被攻破的密码学方案中，也大于其花费方法被完全禁用。
>

Tripwire 并不能保证：

- 存在一个功能正常的 PQC 花费路径。
- 它能够从备份中复原。
- 它等价于 ECC 花费路径的意图安全策略。

一个钱包实现也许会构造出一个不正确的 SHRINCS 叶子、无法备份必要的信息或直接无法正确实现钱包恢复。这样的问题可能一直不会被发现，直到用户真的需要复原路径的那天。

没有禁用的话，一个有故障的 PQC 复原路径还会给用户留下一个出口，就是基于 ECC 的复原选项，取决于那时候的 ECC 安全状况。

永久不可花费的额外风险是**有意为之**的，是这种额外激励机制的一部分。但加入它能否提高整体上的安全性，取决于它改变钱包实现和用户行为的有效性。

这也是 Jonny1000 [提到](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/10)的顾虑：

> 一些用户可能会不顾一切地继续使用 ECC 路径，哪怕已经太晚了，然后弄丢资金。

即便一些用户拥有一条可用的 PQC 花费路径， 可能也会在 ECC 已经变得不安全后继续使用。

禁用，一旦生效，将租值这些用户通过脆弱的仅使用 ECC 的叶子来花费。没有禁用，钱包就需要自己停止使用这些路径。

MattCorallo 为在这种新的输出类型中建立易于理解的安全性预期而[提出的](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/95)另一个理由是：

> “新的地址类型就无条件意味着我的资金是安全的”

也就是说，要担心的不仅是用户的理解，还有几百个钱包开发者作出的关于密码学假设的独立决定。

建立 ECC 将被禁用的共同预期，可以简化一部分决定。不过，看看这三种钱包：

- 所有花费路径都要求 SHRINCS 授权
- 包含单独的 ECC 和 PQC 花费路径
- 只包含 ECC 叶子

这三种模式都可以使用相同的地址格式，但它们的安全属性天差地别。

第一种，在 ECC 被攻破时依然能保持安全性，无论有没有禁用。第二种，将取决于其 ECC 花费路径的机密性和最终是否作废。第三种，在禁用时就会变得无法花费。

如 kloaec [指出的](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/99)：

> 用户不跟操作码打交道，开发者才这样做。

Tripwire 可以减少留给钱包开发者的决策数量，但重大的安全性保证将依然取决于他们的实现和标准。

## 禁用 ECC

进入更强的密码学原语，禁用更弱的，这是**两个独立的决定**。

比特币依然提供 `OP_SHA1` 操作码，哪怕它有已知的碰撞漏洞。碰撞抗性被攻破，与 ECDLP（椭圆曲线离散对数问题）被攻破当然并不等同，但可以使用一种密码学原语不代表应用就要依赖于它。

一种 DSA（电子签名算法）的安全性并不必然是非此即彼的。攻击的成本、被保护的价值、公钥暴露的时长，以及可复用预先计算（reusable precomputation）的可能性，都有关系。

密码学突破可能会让一种 DSA 的某些应用从经济角度看是不安全的，但同时另一些应用在其目标用途中又还是足够安全的。

这是 reardencode [提出的一种角度](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/37)：

> 这些花费路径对于小额资金持有者来说可能依然是非常合适的。

求出一个预先确定的 P-521 NUMS 点的离散对数，毫无疑问将是一种重大的密码分析成就。但是否所有受到影响的花费路径都应该随之变得不可使用，是另一个问题。

明确地要求禁用语义，和因为它捆绑在其它吸引人的功能上而接受它们，也是有区别的。

一些人可能会因为想要更强的密码学或者 P2MR 而迁移，而不是因为他们希望自己的花费路径受制于最终的禁用。

虽然采用这种新的输出类型将构成对这种共识规则的认可，这也**并不必然**表示用户认为禁用是可取的。让 Tripwire 变成独立的可选项，才会让这种选择更加清晰。

对未来禁用的预期，也会创造一种预期，就是生态系统将在合适的时间协调这种禁用。

正如 tidwell [指出的](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/3)：

> 开发者们/Bitcoin Core 将被预期作为一个谕言机（oracle）来触发、执行以及协调 ECC 的禁用。

Tripwire 提供了一种客观的触发器，但并没有解决关于何时可以认为 ECC 已经足够不安全、值得提前推出禁用软分叉的争议。

### 系统性风险

sipa [指出](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/8)：

> 没有它，我们会永远停在 ECC 上。

这个 “它” 指的是内置的禁用 ECC 的预期，但手段不必然是 Tripwire 。

他[在自己关于 ECC 禁用预期的帖子](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/1)中进一步完善了这个论证（[中文译本](https://www.btcstudy.org/2026/12/15/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/)）：需要担心的是比特币所依赖的密码学假设集体，而不单是个体 UTXO 的安全性。

其目标是，随着时间推移逐渐替换密码学假设，而不是无限地堆积假设。

因为，甚至已经迁移到更强密码学的用户也会受到对脆弱 DSA 的广泛依赖的影响。个体的激励和钱包的竞争都不必然能解决这种系统性风险。

然而，继续支持一种 DSA 和继续依赖于它的安全性是两回事。

比特币可以无限期保留 ECC 功能，同时逐渐减少会被 ECC 崩溃影响的资金的数量。

比如说，恰当构造的混合签名，就能抵抗签名伪造，只要其基础签名方案中至少一种是安全的。假设没有替代性的脆弱花费路径，光凭攻破 ECC 是不足以花费这样的输出的。

减少暴露在一个密码学假设下的比特币，并不必然需要从共识中移除对应的功能。

但也要说，自愿迁移**并不保证**这种暴露最终会变得无关紧要。

### 采用

强制 Tripwire 在减少系统性风险上的有效性，也取决于这种新的输出类型的接受程度。

在被提议的 Tripwire 中，现有的输出类型是不受影响的。不愿意接受这种禁用语义的用户可以直接继续使用这些输出。

reardencode [指出](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/37)：

> 这将导致用户（包括我自己）在迁移到这种输出类型这件事上迟疑不定。

这里有两种可能相互竞争的效应：

- 强制 Tripwire 可能会鼓励使用新输出类型的用户采用 PQC 。
- 强制 Tripwire 可能劝退用户采用这种新输出类型。

更宽松的输出类型也许能吸引那些本来会继续使用现有基于 ECC 的输出的用户。但是对应地，如果广泛采用的新输出类型没有对应的 PQC 采用，则可能建立另一种对 ECC 的长期依赖。

并不清楚哪种方法最终能得到更少的系统性风险。

这里面还有经济意义上的可花费性问题。取决于签名的大小和手续费，一些 UTXO 可能使用 ECC 来花费是划算的、但使用 PQC 来花费是不划算的，哪怕他们的 PQC 复原路径是完全可用的。

将引入更强密码学的动作与一个有争议的弃用机制绑定，也可能会拖延对升级本身达成共识。

## ECC 之外

如果关于 Tripwire 的推理成立，那么也可以论证，它应该被推广到 ECC 之外。

实际上，sipa 已经[考虑了推广这种方法](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/1)到未来的签名方案中，建议加入新的计算假设的方案都应该有：

> 自己的 Tripwire 。

这里做了一个区分：基于保守的密码学假设的方案，以及为比特币引入额外、可能最终要放弃的假设的方案。

SHRINCS 被设计成仅仅依赖于 SHA-256，这是比特币已经重度依赖的东西。这也是为什么它被期待作为一个无条件的紧急花费方法，而其它方案则通过额外的、可以禁用的叶子版本来加入。

这种关于预期禁用的理论，也影响了对一项密码学原语是否值得引入的考虑。[反对支持 P-384](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/1)（在 P-521 之外）的部分理由正是最终禁用的额外协调成本。

后量子 DSA 可能自身也变成脆弱的，而它们的广泛采用也会带来类似的系统性风险。

构造一种客观的密码学触发器，在 ECDLP 以外的方案上可能不是那么简单。不同的攻击可能影响不同的参数、密钥和安全属性，并不必然能推广到同一方案的其它实例上。

kanzure [问道](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/97)：

> 如果存在一种同步攻击，能够同时针对所有的签名类型、触发 Tripwire 呢？那会怎么样？

原提案的无条件紧急叶子意在提供独立于（可能多个）禁用事件的办法，只要输出包含了一个这样的叶子，就依然是安全的、可以花费的。

还有一个问题是，如果各个方案的相对安全性可能逐渐变化，该如何处理那些混合方案呢。

Sjors [指出](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/5)：

> 只要我们允许 PQC 混合签名，就无法确定到底哪个会最先被攻破。

这不是在支持将 Tripwire 推广到每一种 DSA 、每一种密码学原语上。只不过，接受它背后的哲学，就会影响未来如何给比特币添加密码学原语。

## 脚本表达能力

另一种考虑是在 Script（比特币脚本）中禁用语义的实际效果。

将 ECC 和 PQC 叶子区别开来，确实会让禁用语义更容易分析。相反，禁用一种 ECC 签名操作码可能会阻断一条同时要求 ECC 和 PQC 授权的花费路径，即便 ECC 崩溃不足以影响它。

但是，这种通过两种叶子版本来施加的限制，也影响了可以在单个叶子内表达的签名检查操作组合。

[ajtowns](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/13) 和 [SomberNight](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/81) 讨论的一个具体例子，是一种结合 k-of-n ECC 阈值花费和 1-of-n PQC 阈值花费的策略。

ajtowns [指出](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/13)：

> 这种模式将不支持（比如说）“k/n ECC + 1/n PQ” 这样的方案。

这种构造需要两个阈值（分别）得到满足。它使用 ECC 多签名阈值来抵抗无法攻破 ECC 的攻击者，同时，用额外的保护措施来对抗能够攻破 ECC、但无法获得 PQC 密钥的攻击者。

但是，在原有的区别 ECC 和 PQC 叶子的提议中，这是无法直接表达出来的。

（译者注：这是因为，在原提议中，ECC 叶子本身无法使用 PQC，而在 PQC 叶子中， ECC 无法单独使用，一个公钥必定要求 PQC 签名，ECC 签名只是可选的附加项；无法单独使用 ECC 签名，自然也就无法使用单独的阈值机制。最多只能在 ECC 和 PQC 一一绑定的多个公钥中实现阈值机制。）

shinobi [指出](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/120)，通过构造单独的 ECC 和 SHRINCS 花费路径，公开地址派生依然可以实现：

> 叶子 A：（每个地址一个不同的 ECC 公钥）以及叶子 B：（所有地址使用相同的 SHRINCS 公钥）

这解决了地址派生问题，但是在使用 SHRINCS 路径时就会有有隐私性上的瑕疵。而且这也无法复现出 SomberNight 所讨论的联合花费条件。

ajtowns 还[建议](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/13)保留这两种叶子版本，但在无条件的叶子版本中允许任意组合 ECC 和 PQC 签名检查。钱包或者标准性规则可以劝阻在这种叶子中仅使用 ECC 的花费。

这将提供更多的灵活性，但也将允许用户构造出不受禁用语义影响的 ECC-only 花费路径，也就削弱了最初的预期。

避免复杂的禁用语义，这本身是有道理的，并且，在这些要求之下，原提议的限制是一种合理的解决方案。

但是，如果没有强制禁用的要求，就可以考虑更加灵活的签名方案组合了。

## 选择性的 Tripwire

让 Tripwire 成为选择性的，可以解决用户必须接受禁用语义才能从新引入的密码学功能中受益的矛盾。

shinobi [建议](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/9)：

> 让这种适用成为完全可选的（而不是强制的）

这可以通过区分叶子版本、签名操作码或者公钥类型来实现，取决于我们需要的颗粒度。

比如说，erickcestari 就[提议](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/122)：

> `OP_TRIPWIRE_<curve>` ：一旦这条曲线的 NUMS 点的一个有效签名出现在链上，从此就让这种脚本失败

结合独立的签名验证操作码，就能解决上面提到的对脚本的一些限制。

但是，**让 Tripwire 变成可选的也会削弱最初支持它的理由**。

钱包开发者可能依然会实现非 tripwire 的 P-521 而不实现 SHRINCS，比特币可能依然会发展出对新加入的曲线的系统性依赖。

广泛的、自愿的采用，可以减少这种依赖，尤其是如果钱包默认使用 Tripwire 的话，但这就会再一次变成应用层的决定。

因此，选择性的 Tripwire 应该从它给个体用户提供的额外的功能性来考虑。

### 避免另一次迁移

避免第二次大规模的链上迁移，可以说是 Tripwire 最有吸引力的好处之一。

不过，带有 PQC 的[P2MR](https://bips.dev/360/) 已经提供了大部分这样的功能（在特定的假设下）。

考虑一个带有两个叶子的输出：

```php-template
Leaf A: <ECC_pubkey> CHECKSIG
Leaf B: <PQC_pubkey> CHECKSIG
```

假设攻击者无法重新构造出 ECC 花费路径以及默克尔证据，钱包可以在 ECC 被认为不安全之后停止使用 ECC 叶子，然后通过 PQC 叶子来花费。

不需要发起中介式的迁移交易、也无需共识强制执行的禁用，只要 PQC 花费路径是安全的、可用的，这种基于哈希函数的承诺就是安全的。

当然，这没有覆盖所有的应用场景。sipa [在他最初的提议中指出](https://www.mail-archive.com/bitcoindev@googlegroups.com/msg01763.html)，这可能意味着：

> 要极为严格地限制公钥分享的范围

公钥分享是许多钱包架构和多方协议的题中之义。所以不单是防止 xpub 或描述符泄露这么简单的问题。

MattoCorallo [指出](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/95)，一项密码分析突破可能包括：

> 一些运行起来很昂贵的预计算步骤

然后就能运行便宜的计算来求解单个私钥。

用户可能没有足够多的警示来停止使用 ECC ，但公钥已经暴露，而此时连短程攻击也变成便宜的了。

对于那些 ECC 花费路径已被潜在攻击者知晓的用户，以及希望保留公钥分享能力的用户，Tripwire 提供了聪明的额外功能，假设禁用会抢在它们被利用之前触发。

此外，用户可以从一开始就同时要求 ECC 和 PQC 授权，代价是每次花费的签名体积更大。

Tripwire 的好处是能够保留便宜的 ECC-only 花费，同时承诺最终会废止可能被利用的花费路径，同时不会毁掉这些 UTXO 。

### 花费路径作废

jesseposner [主张](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/109)：

> Tripwire 并没有强迫你，它只是提供了一种选择。

将未来的废止编码为花费策略的一部分，是一种有用的能力。这种理由可以支持开放这种功能，但**自身并没有证明为什么应该强制使用新的 ECC 功能的用户作出这种承诺**。

废止花费路径的做法，跟弃用密码学的做法，也不是**完全绑定**的。

以前也有提议，比如 [OP_BEFOREBLOCKVERIFY](https://www.learnbitcoin.com/archive/t/2021/op-beforeblockverify-discussing-and-opcode-that-invalidates-a-spend-path-after)，利用了相关的功能， 尽管还有没解决的安全问题（跟重组相关）。 如果作废花费路径的特性这么重要、值得变更共识，那么也许值得研究是否可以安全地引入一种更加通用的机制。

## 我的观点

我反对强制的 Tripwire，但并不完全反对可以自选进入的 Tripwire 机制。

我认为，一个 UTXO 的安全性是它的主人的责任，并且密码学风险的管理应该留在应用层。我更希望更强的密码学原语本身可用，而不是通过加入额外的风险来激励它的采用。

虽然我理解 Tripwire 所顾虑的系统性风险，但我没找到强制包含它的理由。另一方面，让它变成可选的，会打消最初支持它的许多理由，让它变成主要是一种花费路径作废机制。

我认为这种功能是有用的，但如果能安全地实现，一套更通用的机制会更有用。如果没有这样的机制，那我宁愿完全不要它。

<p style="text-align:center">- - -</p>


*注：显然，我使用了 AI 来帮助我修辞和改正语法。但这里表达的视角和结论，都是我自己的，我完全为这些内容负责。*

