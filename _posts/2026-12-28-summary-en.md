---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 37 items, 4 important content pieces were selected

---

**Technology News**
1. [Nvidia&\#x27;s AI Chips Consume 6 to 9 Percent of Global EUV Capacity](#item-tech-news-1) ⭐️ 8.0/10
2. [M4 Max Linux port achieves superior battery life and idle power management](#item-tech-news-2) ⭐️ 7.0/10
3. [JSON Huang: A GPU-Based Algorithm and Implementation for JSON Parsing](#item-tech-news-3) ⭐️ 7.0/10

**Financial News**
1. [Trump Calls Federal Reserve Country&\#x27;s Greatest Enemy Over Rates](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Nvidia&\#x27;s AI Chips Consume 6 to 9 Percent of Global EUV Capacity](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 8.0/10

Nvidia&\#x27;s AI chips now consume between 6% and 9% of global extreme ultraviolet \(EUV\) lithography manufacturing capacity, representing a significant increase from 1% in 2023. This data insight highlights the expanding semiconductor supply chain footprint required to fuel current AI hardware production. The rapid growth underscores how heavily modern AI infrastructure depends on leading-edge manufacturing nodes.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「Background」** Extreme ultraviolet \(EUV\) lithography is a crucial manufacturing technology required to produce the world&\#x27;s most advanced semiconductor chips, with ASML currently serving as the sole global supplier of these specialized systems. Leading-edge processors and high-bandwidth memory rely on EUV tools to print nanoscale features on silicon wafers.

**「Community Discussion」** Commenters noted that high-bandwidth memory accounts for a substantial portion of EUV usage entirely dedicated to AI data centers, bypassing consumer hardware. Participants also expressed concern over the concentration of critical manufacturing technology in a single company and the capital asymmetry it creates for startups.

**Tags**: `#artificial intelligence`, `#hardware`, `#semiconductors`, `#nvidia`, `#supply chain`

---

<a id="item-tech-news-2"></a>
### [M4 Max Linux port achieves superior battery life and idle power management](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 7.0/10

Reports evaluating Linux on the Apple M4 Max architecture indicate up to 2.8 times the battery life and superior idle power management compared to running macOS. Testing recorded an idle power draw of 2.56 watts on Linux compared to 4.78 watts on macOS, translating to approximately 39 hours of idle battery life versus 21 hours under low screen brightness and 12-second sample intervals. Additionally, the configuration demonstrated zero GPU wakeups for static desktops and isolated background workloads to efficiency cores.

hackernews · cwaffles · Dec 28, 00:56 · [Discussion](https://news.ycombinator.com/item?id=51080048)

**「Background」** Running alternative operating systems like Linux on Apple Silicon requires specialized hardware support and upstream driver development to manage complex power states, interconnects, and ARM-based system-on-chip components.

**「Community Discussion」** Commenters noted that these efficiency gains could make Linux-powered MacBooks highly compelling developer laptops, though participants also shared historical anecdotes of operating systems altering laptop thermal performance and expressed desires for comparable ARM hardware from other vendors.

**Tags**: `#Linux`, `#Apple Silicon`, `#Hardware`, `#Power Management`, `#Developer Laptops`

---

<a id="item-tech-news-3"></a>
### [JSON Huang: A GPU-Based Algorithm and Implementation for JSON Parsing](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

A developer introduced JSON Huang, an algorithm and implementation for parsing JSON on GPUs utilizing parallel prefix sum techniques and monads for state machines. The author released the underlying code via the pleasant repository to share the parallel computation strategy and explore performance trade-offs against CPU parsers. Community discussion noted that while the prefix sum explanation is clear, GPU parsing is primarily viable for large files or batch processing due to memory transfer overhead, and compared the approach to existing projects like cuJSON and StringZilla.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Background」** JSON parsing is traditionally performed sequentially on CPUs, though vectorized libraries like simdjson use CPU SIMD instructions to accelerate throughput. Translating these workloads to GPUs requires parallel algorithms like prefix sum to handle tokenization and structural validation across massive concurrent threads.

**「Impact」** Developers handling large-scale analytical workloads or data pipelines may benefit from keeping structured data GPU-resident to avoid memory transfer bottlenecks, though small documents will likely see no performance gain over CPU parsers.

**「Community Discussion」** Commenters debated the threshold at which GPU parsing outperforms CPU alternatives, pointing out that host-to-device data transfer overhead can eliminate speed gains for smaller files. Participants also discussed related implementations, such as StringZilla and cuJSON, and praised the explanation of parallel prefix sums and monads.

**Tags**: `#GPU`, `#JSON parsing`, `#Algorithms`, `#Performance`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump Calls Federal Reserve Country&\#x27;s Greatest Enemy Over Rates](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 8.0/10

U.S. President Donald Trump publicly criticized the Federal Reserve as the country&\#x27;s most dangerous enemy, renewing demands for lower interest rates to match or fall below those of other advanced economies.

rss · CNBC Finance · Dec 28, 02:29

**「Background」** The central bank raised the federal funds rate to a range of 4.00% to 4.25% at its December 2026 meeting, citing inflation at 3.7% in November compared to its 2% target.

**「Impact」** Financial markets and investors monitor these ongoing political clashes closely for potential effects on the central bank&\#x27;s policy independence and future borrowing costs.

**Tags**: `#Federal Reserve`, `#Interest Rates`, `#Monetary Policy`, `#Economy`, `#U.S. Politics`

---