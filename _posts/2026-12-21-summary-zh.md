---
layout: default
title: "Horizon Summary: 2026-12-21 (ZH)"
date: 2026-12-21
lang: zh
---

> 从 35 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [内蒙古数据中心市场规模分析](#item-tech-news-1) ⭐️ 8.0/10
2. [安全研究员发现 Google Gemini 聊天标题泄露漏洞](#item-tech-news-2) ⭐️ 7.0/10
3. [深入解析存在 17 年之久的 macOS 文件系统漏洞](#item-tech-news-3) ⭐️ 7.0/10
4. [40C3 大会日程表正式发布](#item-tech-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [内蒙古数据中心市场规模分析](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 8.0/10

SemiAnalysis 的中国数据中心模型显示，内蒙古已承诺的数据中心总容量达到 34GW，其中乌兰察布市的已承诺容量约为 25GW。在已承诺的 34GW 容量中，约有 4GW 已交付、4GW 在建、7GW 具有已公布的建设时间表，其余处于早期土地或电力配额流程中，预计 live 容量将在 2026 年至 2028 年间增长三倍。

rss · Semianalysis · 12月20日 05:34

**「背景信息」** 内蒙古的乌兰察布和和林格尔作为“东数西算”工程的国家级枢纽，依托当地丰富的煤炭、风能和太阳能资源以及寒冷气候，吸引了华为、阿里巴巴、苹果和字节跳动等科技巨头布局。

**「影响与兼容性」** 随着机架利用率维持在 65% 以上且隐含负载率升至约 80%，电力输送正成为瓶颈，内蒙古正在建设专用电力基础设施以支持未来扩展，预计 2027 年供电将趋于紧张。

**标签**: `#Datacenters`, `#Infrastructure`, `#Hardware`, `#China`, `#Cloud Computing`

---

<a id="item-tech-news-2"></a>
### [安全研究员发现 Google Gemini 聊天标题泄露漏洞](https://paul.koeck.dev/writeups/gemini-chat-titles) ⭐️ 7.0/10

安全研究员 Paul Koeck 发现并报告了一项 Google Gemini 的严重安全漏洞，该漏洞会公开展示所有用户的实时聊天标题流。经过较长时间的修复周期后，该漏洞最终得到了解决，研究员也因此获得了 31,337 美元的漏洞赏金。

hackernews · sdko · 12月20日 19:52 · [社区讨论](https://news.ycombinator.com/item?id=50980867)

**「背景」** 安全研究员 Paul Köck 发现 Google Gemini 曾通过未经身份验证的通知流暴露其他用户的聊天标题和 ID，且无需登录 Google 账户即可捕获。该漏洞目前已被 Google 修复。

**「影响」** 企业用户和消费者开始担忧自身账号及敏感聊天标题的隐私安全性，部分企业客户计划向 Google 账户代表进一步追问该漏洞是否波及组织内部账号。

**「社区讨论」** 评论者对知名科技公司生产环境出现如此低级的安全失误感到震惊，并对长达 70 天的修复周期表示难以置信。此外，有讨论认为针对此类严重的漏洞，31,337 美元的赏金金额显得相对较低。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://paul.koeck.dev/writeups/gemini-chat-titles">How I Got a Live Feed of Everyone’s Gemini Chat Titles | Paul ...</a></li>
<li><a href="https://tldr.tech/story/9f329ad7-e5d3-48f5-bace-67469aa50c75">How I Got a Live Feed of Everyone’s Gemini Chat Titles | TLDR</a></li>

</ul>
</details>

**标签**: `#security`, `#artificial intelligence`, `#vulnerability`, `#bug bounty`

---

<a id="item-tech-news-3"></a>
### [深入解析存在 17 年之久的 macOS 文件系统漏洞](https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug) ⭐️ 7.0/10

技术分析揭示了一个存在长达 17 年之久的 macOS 文件系统漏洞，该缺陷涉及文件系统压缩、文件标志以及向后兼容性。此问题源于旧版 HFS 压缩机制在过渡到 APFS 期间的遗留实现，当使用特定的 POSIX 文件 API 修改文件标志时容易引发异常。

hackernews · todsacerdoti · 12月20日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50979750)

**「背景」** macOS 长期使用 HFS 压缩（HFS Compression）机制来节省磁盘空间，并在向 APFS 文件系统过渡的过程中保留了这一实现。该机制依赖特定的文件系统标志和资源分支（resource forks），在处理不当或通过某些 POSIX API 清除标志时容易引发兼容性问题。

**「社区讨论」** 评论者指出该漏洞的核心在于文件系统允许在不解压文件的情况下清除“已压缩”标志，或者未能正确拒绝此类操作。还有工程师讨论了苹果在转向 APFS 时保留 resource-fork 风格压缩机制的历史决策，并指出过去曾因使用特定 POSIX API 修改文件标志而遇到类似问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug">A 17 year old macOS bug - blog.yossarian.net</a></li>

</ul>
</details>

**标签**: `#macos`, `#file systems`, `#debugging`, `#operating systems`

---

<a id="item-tech-news-4"></a>
### [40C3 大会日程表正式发布](https://fahrplan.events.ccc.de/congress/2026/fahrplan/) ⭐️ 7.0/10

第 40 届混沌通信大会（40C3）的官方日程表已正式上线。大会涵盖了多场备受关注的技术讲座，其中包括 Filip Pizlo 关于 Fil-C 内存安全机制的演讲以及 Krzysztof Zając 关于恶意域检测的半自动化技术探讨。

hackernews · qwertox · 12月20日 10:20 · [社区讨论](https://news.ycombinator.com/item?id=50975293)

**「背景介绍」** 混沌通信大会（CCC）是欧洲历史最悠久、规模最大的年度黑客和计算机安全会议之一，通常在每年底举行。大会内容涵盖信息安全、密码学、开源技术及技术对社会的影响。

**「社区讨论」** 社区成员对日程表中公布的底层技术议题表示高度期待，但也有与会者反映今年门票抢购异常激烈，多轮预售均未能成功购票。

**标签**: `#conferences`, `#computer security`, `#open source`, `#hardware`

---