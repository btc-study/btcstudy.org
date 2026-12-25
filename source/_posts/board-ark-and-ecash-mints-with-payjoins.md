---
title: '使用 Payjoin 进入 Ark（以及 ecash mint）'
author: 'second'
date: '2026/12/25 16:47:00'
cover: ''
excerpt: '标志着 交易 Cut-Through 技术第一次在比特币的生产环境中部署'
categories:
tags:
- PayJoin
- Ark
---


> *作者：second*
> 
> *来源：<https://second.tech/blog/payjoin-boards-board-psbt/>*



在 Bark 软件的 [0.6.2 版本](https://gitlab.com/ark-bitcoin/bark/-/blob/bark-0.6.2/CHANGELOG.md)中，我们开始支持 “payjoin 入场” 特性。也就是说，从现在开始，基于 Bark 的钱包应用，只需稍微花点力气，就能接收 [payjoin](https://payjoin.org/) 请求，并且在同一笔交易中，就能将收款转入 Ark 协议。

几个星期以前，这个功能就已经可以使用了，但我们希望更详细地介绍这个特性、它的有趣用法已经我们是如何实现它的。

## 从外部钱包直接进入 Ark

“[入场](https://second.tech/docs/learn/board)（boarding）” 指的是链上比特币进入 Ark 协议的过程。以前，在 Bark 中，这个过程需要两笔交易来完成：一笔从用户的其它钱包应用发送到他们的 Bark 钱包应用（的链上地址），另一笔是 Bark 构造的、让用户得到 Ark 中的钱币。

（译者注：第一笔交易的收款地址并不是用户排他性控制的地址，而是跟某个 Ark 服务商一同控制的免信任地址。）

使用 payjoin 入场，只需一笔交易就能完成这两件事。任何能够发送 [payjoin v2 (BIP 77)](https://github.com/bitcoin/bips/blob/master/bip-0077.md) 的钱包应用，都可以通过 payjoin 给一个 Bark 钱包应用支付，Bark 将交易输出换成入场输出并联合签名，这样发送者自己的交易就将比特币变成了 Ark 余额。这样可以节约用户的手续费和时间。

> Bark 使用 payjoin 来帮助用户进入 Ark，标志着 “[交易 Cut-Through](https://bitcointalk.org/index.php?topic=281848.0)” 技术第一次在比特币的生产环境中部署。这个想法已经有 13 年历史 —— 让用户将多笔独立的交易合并为一笔，以节约时间和手续费 —— 一直在等待何时的协调方式。“异步 payjoin” 定义了两方的协调，从而让 Bark 的用户可以将本来是两笔的入场交易直接结算为一笔，而且无需付出额外的代价。
>
> —— [Dan Gould](https://x.com/bitgould) ， Payjoin Dev Kit

## 无需管理通道的 ecash 入口

“[Cashu](https://cashu.space/)” 协议中的铸币厂（mint）通常都通过闪电网络来跟比特币交互，所以每家铸币厂（在运行铸币厂时）都必须管理闪电通道和流动性。但如果一家铸币厂使用 Bark 作为其闪电节点后端，就可以用 VTXO 来保管储备金，同时依然能通过闪电网络接收支付和发起支付 —— 完全不用管理真正的通道。

Payjoin 入场也可以应用在铸币厂的链上存款上。如果没有 payjoin 入场，用户存入的资金就会先变成铸币厂的链上钱包中的 UTXO ，然后，铸币厂发起第二笔交易、让资金进入 Ark 。但如果有 payjoin 入场，用户的 *存款交易就是入场交易本身*：只需一笔交易（由用户支付手续费），就可以将链上比特币直接变成铸币厂的 Ark 余额。

> 最近，NUT-30 规范为 Cashu 铸币厂带来了链上支付；并且，使用 Bark 作为后端就意味着，一家铸币厂可以同时支持链上支付和闪电支付，并且只需管理一套余额，无需管理闪电通道、也无需管理两种不同形式的流动性。即将出台的 NUT-31 添加了 payjoin 支持，它跟 Bark 最近的 payjoin 特性完美契合：本来需要两笔交易才能将资金存入铸币厂以及进入 Ark，有了 payjoin 就可以合并成一笔交易。
>
> ——[thesimplekid](https://x.com/thesimplekid) ，CDK

## 新的原语：`board_psbt`

这种新的功能是依靠在 Bark 0.6.2 中加入 `board_psbt` 来实现的；这种方法让 Bark 可以用并非自己构造的交易完成入场。不管是什么 PSBT（待签名的比特币交易），只要它给入场注资地址支付，Bark 就能联合签名并用它完成入场。

这种 `board_psbt` 方法取代了 `board_tx`（后者已经弃用），而给应用实现者的提醒放在[变更日志](https://gitlab.com/ark-bitcoin/bark/-/blob/bark-0.6.2/CHANGELOG.md)中。

因为 Bark 只需要一个 PSBT，入场操作可以组合进任何已经在使用 [PDK (payjoin Dev Kit)](https://payjoindevkit.org/) 和 [BDK (Bitcoin Dev Kit)](https://bitcoindevkit.org/) 的应用中。PDK 负责协调 payjoin，BDK 处理发送者的钱包，而 Bark 符合联合签名入场交易。同一个 PSBT 在它们之间交换，从而，这三个库都不需要为其它两个库专门编写代码。

## Payjoin 入场的工作流程

在[普通入场流程](https://second.tech/docs/learn/board)中，Bark 钱包应用会自己构造并广播 “注资交易”，然后 Ark 服务商联合签名 “退出交易”（它会花费注资交易）。而在 payjoin 入场流程中，发送者的钱包会构造注资交易，Bark 钱包应用只是将输出替换成入场输出，并联合签名，然后将交易返回给发送者的钱包（由后者广播）：

1. 作为接收方的 Bark 钱包应用开启一个  payjoin v2 会话，并使用 payjoin 端点来提出一个支付请求；
2. 发送者钱包应用构造最初的 PSBT 、给接收方地址支付，并通过 payjoin 目录交给接收方。
3. Bark 将收款输出替换成入场注资输出，并调用 `board_psbt` ，后者会跟 Ark 服务商一同根据具体的交易来签名入场。
4. Bark 返回提议的 PSBT。发送者钱包签名后广播这笔交易。
5. 在 6 个区块确认之后，入场 VTXO 就直接在接收方 Bark 钱包应用中激活。

## Bark 如何实现 Cashu 存入

Cashu 的报价协议封装了相同的流程，只是铸币厂作为接收者：

1. 用户的钱包应用向铸币厂要求一个[链上存款报价](https://github.com/cashubtc/nuts/blob/main/30.md)。铸币厂回复一个比特币地址和一个 [payjoin offer](https://github.com/cashubtc/nuts/pull/376) 。
2. 用户的钱包应用构造存款交易，并通过 payjoin v2 发给铸币厂。
3. 铸币厂的 Bark 后端将存款交易中属于自己的输出换成入场注资输出并调用 `board_psbt`、跟 Ark 服务商一同签名。
4. 钱包应用回收 PSBT 后签名并广播。
5. 交易得到确认后，铸币厂得到了存款就是 VTXO，然后可以给用户发行 ecash 。

铸币厂的 payjoin offer 支持在 [CDK PR #2407](https://github.com/cashubtc/cdk/pull/2407) 。

## 在 Bark 推出，在 Cashu 形成规范

`board_psbt` 方法在 Bark 0.6.2 发布，所以，任何基于 Bark 的钱包现在都可以添加 payjoin 入场功能了。而在 Cashu 这边，NUT-30 的 payjoin 扩展还是一个草案（[cashubtc/nuts#376](https://github.com/cashubtc/nuts/pull/376)）；铸币厂实现还是一个开放草案（[CDK PR #2407](https://github.com/cashubtc/cdk/pull/2407)）。

## 启动

如果你纤维给一个 Bark 钱包应用添加 payjoin 入场功能，请先看 [Bark 文档](https://second.tech/docs)和 [0.6.2 更新日志](https://gitlab.com/ark-bitcoin/bark/-/blob/bark-0.6.2/CHANGELOG.md)的  `board_psbt`  条目。使用 [PDK](https://payjoindevkit.org/) 来运行 payjoin 会话。

如果你在运营一个 Cashu 铸币厂，你不需要等待 [payjoin 入场功能合并](https://github.com/cashubtc/cdk/pull/2407)。 [用于 CDK 的 Bark 支付处理器](https://github.com/cashubtc/cdk-payment-processors/tree/main/crates/bark)已经可以激活闪电支付。

（完）



