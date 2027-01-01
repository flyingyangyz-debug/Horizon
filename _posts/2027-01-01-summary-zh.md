---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 41 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [Grok 5 宣布发布，采用 1.8 万亿参数循环 Transformer 架构](#item-tech-news-1) ⭐️ 9.0/10
2. [River AI 发布 2.66 万亿参数开源权重模型 River-1-Base](#item-tech-news-2) ⭐️ 9.0/10
3. [Claude 桌面端被曝通过伪装子域向第三方欺诈追踪器发送明文对话标题](#item-tech-news-3) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Grok 5 宣布发布，采用 1.8 万亿参数循环 Transformer 架构](https://spacexsi.com/news/grok-5) ⭐️ 9.0/10

xAI 发布了 Grok 5 模型，该模型采用 1.8 万亿参数的循环 Transformer 架构，训练数据量达到 100 万亿 Token。官方公布了关于该模型的技术改进以及强化学习（RL）基础设施的详细信息。这些规格展示了该前沿模型在参数规模和训练吞吐量上的重大演进。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 大型语言模型通常依赖 Transformer 架构及其变体进行训练，随着参数量和训练 Token 规模的扩大，对分布式计算和强化学习基础设施的效率提出了极高要求。

**「影响」** Grok 5 显著提升的训练速度和灵活性表明，具备充足资源的研发机构能够大幅缩短从头训练大模型所需的周期。

**「社区讨论」** 评论者注意到 Grok 5 公布的详细技术规格较为罕见，并讨论了其训练速度的大幅提升以及安全护栏在兼顾合规与用户自主性方面的设计。部分用户认为，灵活的强化学习基础设施和更快的训练速度反映了行业内普遍的效率优化趋势。

**标签**: `#artificial intelligence`, `#machine learning`, `#large language models`, `#neural networks`, `#hardware`

---

<a id="item-tech-news-2"></a>
### [River AI 发布 2.66 万亿参数开源权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 9.0/10

River AI 发布了 River-1-Base，这是一个拥有 2.66 万亿参数的开源权重模型。该模型的发布引发了关于其规模的讨论，社区成员指出其体量在当前公开的开源权重模型中极为罕见。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 近年来，超大规模稀疏混合专家（MoE）模型和长上下文架构成为大语言模型提升效率与容量的重要演进方向。

**「社区讨论」** 评论区吸引了自称 River AI 首席执行官的用户参与互动。社区成员对该模型的庞大参数规模表示惊讶，并讨论了其对当前由少数主流闭源厂商主导的市场格局可能产生的影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://news.lavx.hu/article/river-1-base-packs-2-66t-parameters-into-52-8b-active-tokens-at-57-mfu">River - 1 - Base packs 2 . 66 T parameters into 52.8B active... | LavX News</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#machine learning`, `#large language models`, `#open source`

---

<a id="item-tech-news-3"></a>
### [Claude 桌面端被曝通过伪装子域向第三方欺诈追踪器发送明文对话标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

研究与本地缓存证据表明，Claude 桌面端应用程序通过一个伪装成 Anthropic 域名的子域（s-cdn.anthropic.com），将用户的明文聊天标题、账号 ID 以及硬件指纹传输给了第三方欺诈追踪器 Sift。这些未经用户知晓的后台请求包含了诸如个人健康查询等敏感隐私信息。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 是一家提供欺诈检测与防护服务的第三方平台，常被企业用于评估用户行为并判定是否需要进行额外的身份验证。

**「影响」** 使用 Claude 桌面端的用户面临隐私泄露风险，其敏感的对话标题和硬件信息在不知情的情况下被第三方收集，引发了社区对 AI 桌面客户端遥测与数据隐私政策的强烈质疑。

**「社区讨论」** 评论者对该行为表示强烈谴责，认为这种在用户不知情的情况下暗中传输敏感明文隐私数据的做法无法辩护，并有用户指出这凸显了对软件中任何未明示遥测进行严格安全审计的必要性。

**标签**: `#privacy`, `#security`, `#artificial intelligence`, `#anthropic`, `#desktop application`

---