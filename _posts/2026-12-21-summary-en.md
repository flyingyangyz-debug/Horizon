---
layout: default
title: "Horizon Summary: 2026-12-21 (EN)"
date: 2026-12-21
lang: en
---

> From 35 items, 4 important content pieces were selected

---

**Technology News**
1. [Inside Inner Mongolia&\#x27;s 34GW Datacenter Market](#item-tech-news-1) ⭐️ 8.0/10
2. [Security Researcher Discovers Live Feed Vulnerability in Google Gemini Chat Titles](#item-tech-news-2) ⭐️ 7.0/10
3. [A technical analysis of a 17-year-old macOS file system compression bug](#item-tech-news-3) ⭐️ 7.0/10
4. [40C3 Schedule Calendar Released](#item-tech-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Inside Inner Mongolia&\#x27;s 34GW Datacenter Market](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 8.0/10

SemiAnalysis modeling puts Inner Mongolia&\#x27;s total committed datacenter capacity at approximately 34GW as of November 2026, with Ulanqab accounting for 25GW. Of this regional total, about 4GW is delivered, 4GW is under construction, and 7GW has announced construction timelines, with live capacity projected to triple between 2026 and 2028. Ulanqab and Horinger leverage local coal, extensive wind and solar resources, low-cost electricity averaging $0.055/kWh, and cold climates allowing natural PUE below 1.2 for nearly ten months a year.

rss · Semianalysis · Dec 20, 05:34

**「Regional Context and Policy」** Western Inner Mongolia operates on the independent Mengxi power grid and serves as a designated national hub under China&\#x27;s Eastern Data, Western Compute policy. Located 300 to 400 kilometers from Beijing, the region provides hyperscale proximity to major model developers while bypassing capital city resource constraints.

**「Power Transmission Constraints」** Rapid datacenter development has turned Ulanqab into a net power importer since 2025, with local power transmission infrastructure becoming a bottleneck. Dedicated power lines and renewable plants are under construction to support projected loads, with 2027 expected to be a tight year for capacity expansion.

**Tags**: `#Datacenters`, `#Infrastructure`, `#Hardware`, `#China`, `#Cloud Computing`

---

<a id="item-tech-news-2"></a>
### [Security Researcher Discovers Live Feed Vulnerability in Google Gemini Chat Titles](https://paul.koeck.dev/writeups/gemini-chat-titles) ⭐️ 7.0/10

A security researcher discovered a vulnerability that exposed a live feed of Google Gemini chat titles. Following a lengthy fix period spanning 70 days, Google resolved the issue and awarded the researcher a $31,337 bug bounty.

hackernews · sdko · Dec 20, 19:52 · [Discussion](https://news.ycombinator.com/item?id=50980867)

**「Background」** Web applications often use real-time notification feeds or event streams to synchronize state and push asynchronous updates to clients. In collaborative or multi-tenant platforms, improper authorization checks on these channels can inadvertently broadcast private user data across sessions.

**「Impact」** Corporate users of Google Gemini are questioning whether enterprise accounts with independent VPCs and Cloud organizations were included in the exposed live feed, prompting outreach to Google account representatives.

**「Community Discussion」** Commenters expressed astonishment that such an obvious security flaw reached production and criticized the 70-day fix timeline as excessively long. Others debated the adequacy of the $31,337 bug bounty payout given the potential severity of the PR fallout for Google.

<details><summary>References</summary>
<ul>
<li><a href="https://tldr.tech/story/9f329ad7-e5d3-48f5-bace-67469aa50c75">How I Got a Live Feed of Everyone’s Gemini Chat Titles | TLDR</a></li>

</ul>
</details>

**Tags**: `#security`, `#artificial intelligence`, `#vulnerability`, `#bug bounty`

---

<a id="item-tech-news-3"></a>
### [A technical analysis of a 17-year-old macOS file system compression bug](https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug) ⭐️ 7.0/10

A technical analysis details a 17-year-old macOS bug involving file system compression, flags, and backward compatibility. The investigation highlights how long-standing interactions between file flags and legacy compression mechanisms continue to affect the operating system.

hackernews · todsacerdoti · Dec 20, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50979750)

**「Background」** macOS inherited HFS compression mechanisms dating back to early OS X releases, which use resource forks to store compressed file data and rely on specific file flags for transparency.

**「Community Discussion」** Engineers debated whether the underlying issue stems from utility behavior like install\(1\) or the file system allowing the compressed flag to be cleared without decompression. Commenters also discussed the historical decision to reuse resource-fork-style HFS compression during the transition to APFS, which left legacy quirks and compatibility boundaries intact.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug">A 17 year old macOS bug - blog.yossarian.net</a></li>

</ul>
</details>

**Tags**: `#macos`, `#file systems`, `#debugging`, `#operating systems`

---

<a id="item-tech-news-4"></a>
### [40C3 Schedule Calendar Released](https://fahrplan.events.ccc.de/congress/2026/fahrplan/) ⭐️ 7.0/10

The schedule calendar for the upcoming 40th Chaos Communication Congress \(40C3\) has been published. Attendees and community members are reviewing the lineup to plan for the annual European hacker and computer security conference.

hackernews · qwertox · Dec 20, 10:20 · [Discussion](https://news.ycombinator.com/item?id=50975293)

**「Background」** The Chaos Communication Congress is an annual multi-day technical and political conference organized by the Chaos Computer Club, focusing on computer security, cryptography, and technology-related privacy and society issues.

**「Community Discussion」** Commenters expressed frustration over ticket availability, reporting that all presale attempts failed to secure admission. Others highlighted specific anticipated presentations, such as a talk on Fil-C memory safety by Filip Pizlo and a session on malicious domain detection by Krzysztof Zając.

**Tags**: `#conferences`, `#computer security`, `#open source`, `#hardware`

---