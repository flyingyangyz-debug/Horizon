---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 37 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [Nvidia 芯片的 EUV 产能占用率从 2023 年的 1% 升至 6% 至 9%](#item-tech-news-1) ⭐️ 8.0/10
2. [M4 Max 芯片在 Linux 系统下实现更长续航](#item-tech-news-2) ⭐️ 7.0/10
3. [JSON Huang：利用 GPU 进行并行 JSON 解析的算法探索](#item-tech-news-3) ⭐️ 7.0/10

**财经新闻**
1. [特朗普称美联储为美国最大敌人并再次施压降息](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Nvidia 芯片的 EUV 产能占用率从 2023 年的 1% 升至 6% 至 9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 8.0/10

Nvidia 的人工智能芯片目前消耗了全球 6% 至 9% 的极紫外光刻（EUV）制造产能，较 2023 年的 1% 实现了显著增长。这一数据反映了当前人工智能硬件基础设施建设中极端的资本密集度与供应链约束。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** 极紫外光刻（EUV）技术是制造先进制程半导体的关键工艺，目前全球产能高度集中于极少数供应商手中，是生产尖端处理器和高带宽内存的必要条件。

**「社区讨论」** 评论者指出，高带宽内存（HBM）制造占去了 EUV 产能的大约一半且专供人工智能数据中心，这让依赖传统消费级硬件起步的小型初创公司面临更严重的不对称竞争。此外，社区也对全球最先进光刻技术高度集中于单一荷兰供应商的供应链脆弱性表示担忧。

**标签**: `#artificial intelligence`, `#hardware`, `#semiconductors`, `#nvidia`, `#supply chain`

---

<a id="item-tech-news-2"></a>
### [M4 Max 芯片在 Linux 系统下实现更长续航](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 7.0/10

近期报告显示，在 Apple M4 Max 架构硬件上运行 Linux 系统可以实现高达 2.8 倍的电池续航提升，并在闲置功耗管理上优于 macOS。实测数据显示，Linux 环境下的闲置功耗可降至 2.56W，相比 macOS 的 4.78W 减少了 46%，理论闲置续航时间达 39 小时。这些测试是在低屏幕亮度和 12 秒采样条件下进行的。

hackernews · cwaffles · 12月28日 00:56 · [社区讨论](https://news.ycombinator.com/item?id=51080048)

**「背景」** 苹果的 Apple Silicon 芯片（如 M 系列）采用统一架构和专有的能效核心设计，长期以来在 macOS 下具备出色的能效表现。然而，由于硬件驱动和电源管理的适配复杂性，在苹果自研芯片上运行非官方操作系统（如 Linux）需要专门的移植与内核开发工作。

**「社区讨论」** 评论者认为，如果这些续航数据能够持续保持，配合苹果优秀的硬件做工与 Linux 的高配置性，MacBook 有望成为极为强劲的开发者笔记本。同时，也有用户讨论了不同芯片型号（如 M1 系列）的兼容情况以及对其他品牌 ARM 笔记本硬件的期待。

**标签**: `#Linux`, `#Apple Silicon`, `#Hardware`, `#Power Management`, `#Developer Laptops`

---

<a id="item-tech-news-3"></a>
### [JSON Huang：利用 GPU 进行并行 JSON 解析的算法探索](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

开发者介绍了名为 JSON Huang 的 GPU JSON 解析算法及其在 pleasant 库中的实现细节，展示了利用并行前缀和技术和状态机进行并行计算的方法。作者在讨论中表示，该算法旨在实现超越 simdjson 的原始吞吐量与能效，并正使用性能分析工具优化各个计算阶段。评论指出，对于小文档而言，GPU 解析的传输开销可能会抵消性能收益，其实际效果取决于大文件和批量数据的吞吐阈值。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** 传统的 JSON 解析主要依赖 CPU，而现代高性能 CPU 解析器（如 simdjson）广泛采用 SIMD 指令来加速字符串扫描和结构验证。GPU 解析则需要通过并行前缀和（prefix sum）等原语将串行依赖的文本解析任务转换为可在大规模线程上并发执行的并行步骤。

**「影响」** 当数据已经驻留在 GPU 内存中或处理超大批量 JSON 数据时，该算法有望显著减少数据传输瓶颈并提高吞吐量；但在数据量较小或频繁需要在 CPU 与 GPU 之间传输数据时，PCIe 带宽和初始化开销可能会带来负面影响。

**「社区讨论」** 社区讨论集中在与现有 CPU 解析器（如 simdjson）以及学术项目（如 cuJSON）的对比上，并指出数据传输开销是决定 GPU 方案是否实用的关键门槛。同时，评论者称赞该算法对并行前缀和及状态机的解释非常清晰。

**标签**: `#GPU`, `#JSON parsing`, `#Algorithms`, `#Performance`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普称美联储为美国最大敌人并再次施压降息](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 8.0/10

美国总统特朗普在社交媒体上将美联储称为国家“最危险的敌人”，并再次要求大幅降低利率。美联储此前于 2026 年 12 月 9 日的会议上将联邦基金利率上调 25 个基点至 4.00%至 4.25%的区间。

rss · CNBC Finance · 12月28日 02:29

**「背景」** 美联储主席凯文·沃什（Kevin Warsh）此前辩护称，11 月美国通胀率为 3.7%，仍明显高于美联储 2%的目标，因此有必要维持较高利率以应对通胀。

**标签**: `#Federal Reserve`, `#Interest Rates`, `#Monetary Policy`, `#Economy`, `#U.S. Politics`

---