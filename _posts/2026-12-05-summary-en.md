---
layout: default
title: "Horizon Summary: 2026-12-05 (EN)"
date: 2026-12-05
lang: en
---

> From 72 items, 2 important content pieces were selected

---

**Technology News**
1. [SGLang v1.0.0 Released With New Rust Serving Stack and Breaking Changes](#item-tech-news-1) ⭐️ 8.0/10
2. [Did AI rediscover an advanced elliptic curve cryptographic attack known to the NSA?](#item-tech-news-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SGLang v1.0.0 Released With New Rust Serving Stack and Breaking Changes](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) ⭐️ 8.0/10

SGLang v1.0.0 introduces a new Rust serving stack featuring sgl-router 0.1.0 to replace the legacy sgl-model-gateway, alongside an experimental Rust frontend server enabled via \`SGLANG\_RUST\_SERVER=1\`. The release brings performance gains including up to 59% higher throughput per GPU for DeepSeek-V4.1-Flash PD on GB300 and support for 12 new models like Kimi-K3.1-Pro and ERNIE-5.5-Flash. Upgrading from the 0.5 series introduces breaking changes, such as strict startup validation that rejects unsupported settings and deprecated flags rather than adjusting them with warnings, as well as mandatory admin API keys.

github · Fridge003 · Dec 4, 22:25

**「Background」** SGLang is an open-source serving framework for large language models designed to improve execution efficiency and throughput. The 1.0 release builds upon the capabilities developed throughout the 0.5 series while establishing stricter compatibility rules and cleaner configuration handling.

**「Upgrade and Compatibility Impact」** Developers upgrading from SGLang 0.5 must update launch commands and configuration files because previously tolerated settings, deprecated flags, and single-key admin access are now strictly rejected or require explicit configuration like \`--admin-api-key\`.

**Tags**: `#artificial intelligence`, `#machine learning`, `#llm serving`, `#open source`, `#performance`

---

<a id="item-tech-news-2"></a>
### [Did AI rediscover an advanced elliptic curve cryptographic attack known to the NSA?](https://an.dywa.ng/ecc.html) ⭐️ 8.0/10

An analysis explores whether artificial intelligence has independently rediscovered a sophisticated cryptographic attack on elliptic curves that was previously known to intelligence agencies. The investigation examines the intersection of modern AI capabilities and historical cryptographic intelligence. It highlights expert commentary and public research surrounding advanced algorithms capable of targeting elliptic curve cryptography.

hackernews · cbeuw · Dec 4, 16:00 · [Discussion](https://news.ycombinator.com/item?id=50762585)

**「Background」** The NSA announced recent discoveries impacting the security of certain cryptographic systems in use, specifically elliptic curve cryptography. Observers have noted that the agency&\#x27;s 2015 guidance favored larger parameter sizes like P-384 over 256-bit curves.

**「Community Discussion」** Commenters discuss expert suppositions from Alfred Menezes regarding NSA capabilities and existing algorithms published by DJ Bernstein and Lange that could theoretically reduce the effort required to break certain elliptic curves. Participants also debate whether large language models as of late 2026 are truly capable of independently producing all mathematical results discovered by humans, or if they still rely heavily on public literature.

<details><summary>References</summary>
<ul>
<li><a href="https://an.dywa.ng/ecc.html">Did AI rediscover a cryptographic attack NSA had known since ...</a></li>
<li><a href="https://www.tldrhn.io/day/2026-12-04/50762585-did-ai-rediscover-a-cryptographic-attack-nsa-had-known-since-2015">Did AI rediscover a cryptographic attack NSA had known since ...</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#cryptography`, `#security`, `#elliptic curve cryptography`, `#nsa`

---