---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

{% raw %}
> From 24 items, 15 important content pieces were selected

---

**Technology News**
1. [unkernel: Linux kernel compiled to WebAssembly with direct syscalls](#item-tech-news-1) ⭐️ 8.0/10
2. [Microsoft&\#x27;s TRELLIS.3 3D generator surfaces without weights](#item-tech-news-2) ⭐️ 7.0/10
3. [Report: ChatGPT desktop uploads code despite privacy toggle](#item-tech-news-3) ⭐️ 7.0/10
4. [Travis CI to shut down hosted platform after June 30, 2027](#item-tech-news-4) ⭐️ 6.0/10
5. [LessWrong post claims newer Claude more readily implements user tracking](#item-tech-news-5) ⭐️ 6.0/10
6. [Essay asks whether software&\#x27;s bottleneck is demand, not supply](#item-tech-news-6) ⭐️ 6.0/10
7. [The frustrations of Show HN in the AI age](#item-tech-news-7) ⭐️ 6.0/10
8. [Grok 5 and River-1-Base arrive with disclosed training details](#item-tech-news-8) ⭐️ 6.0/10
9. [Anthropic admits sharing chat titles and location data with Sift](#item-tech-news-9) ⭐️ 6.0/10
10. [Huawei Atlas 650E POC Tops 5,000 Decode Tokens/s per Card](#item-tech-news-10) ⭐️ 6.0/10
11. [Tesla Demos Third-Generation Optimus Playing Soccer and Lifting a Sofa](#item-tech-news-11) ⭐️ 6.0/10

**Technology Blog**
1. [Moral Mazes and the incentives of big tech](#item-tech-blog-1) ⭐️ 6.0/10

**Financial News**
1. [OpenAI reports $13.5 billion third-quarter operating loss, still targets first-half 2027 IPO](#item-finance-news-1) ⭐️ 8.0/10
2. [BYD&\#x27;s 2026 Sales Hit Record, Overseas Sales Jump 76.5%](#item-finance-news-2) ⭐️ 7.0/10
3. [China&\#x27;s 2026 Box Office Totals 34.11 Billion Yuan; Average Ticket Price Lowest Since 2021](#item-finance-news-3) ⭐️ 6.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [unkernel: Linux kernel compiled to WebAssembly with direct syscalls](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

Pooya Parsa, maintainer or creator of Nitro, H3, and UnJS, has released unkernel, a GitHub project that compiles a real Linux kernel to WebAssembly and handles system calls directly rather than through full-system emulation. Launched in November, unkernel is presented as a smaller and faster alternative to emulators such as v86, and it is already attracting activity. A companion Rust and Python package, unkernel-rs, runs Linux 7.x micro-VMs on Wasmtime; Simon Willison reports that a \`uv\` one-liner produced a \`uname -a\` result of Linux 7.3.4+ on aarch64. Willison says it works well in a browser and sees potential as a server-side sandbox, noting that Steve Faulkner&\#x27;s computerplease uses unkernel to run Linux machines inside Cloudflare Durable Objects.

rss · Simon Willison · Dec 31, 23:47

**「Background」** Running Linux inside WebAssembly has typically meant full-system emulation: Simon Willison notes he had previously experimented with v86 for this, which emulates an entire computer. unkernel instead runs a real Linux kernel compiled to native WebAssembly and handles syscalls directly, which its author describes as a smaller and faster mechanism. The project was launched in November 2026 by Pooya Parsa, creator of Nitro, H3, and UnJS, and a companion project, unkernel-rs, packages it for Rust and Python using Wasmtime to run Linux 7.x micro-VMs.

**「Impact」** Developers can try a Linux 7.x micro-VM from Python or Rust through unkernel-rs on Wasmtime, and computerplease demonstrates unkernel running inside Cloudflare Durable Objects with kwemu emulating aarch64. Because unkernel is still early and its use as a server-side sandbox is framed as a potential application, teams should treat it as an experiment rather than proven hardened isolation.

<details><summary>References</summary>
<ul>
<li><a href="https://computerplease.dev/">Computer , please . — computerplease .dev</a></li>
<li><a href="https://github.com/jauntsh/awesome-unkernel">GitHub - jauntsh/awesome- unkernel : Curated list of tools, SDKs...</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#Linux`, `#sandboxing`, `#open source`, `#systems`

---

<a id="item-tech-news-2"></a>
### [Microsoft&\#x27;s TRELLIS.3 3D generator surfaces without weights](https://microsoft.github.io/TRELLIS.3/) ⭐️ 7.0/10

Microsoft has introduced TRELLIS.3, a new iteration of its 3D asset generation model, but no model weights are currently available. The available material offers few concrete technical details, so the capability is not yet verifiable. The presentation has nonetheless drawn substantial practitioner interest, much of it from users already running the earlier TRELLIS 2 in 3D-printing and game-development workflows.

hackernews · lasajar · Jan 1, 17:06 · [Discussion](https://news.ycombinator.com/item?id=51148915)

**「Prior context」** Microsoft&\#x27;s earlier TRELLIS model presented itself as generating 3D assets from text or image conditions, with selectable output formats and local 3D editing. The TRELLIS.3 repository currently ships only architecture configs such as configs/shape.json, which are explicitly not checkpoints; pretrained weights are subject to approval and must be obtained as a separate checkpoint directory before the examples will run.

**「Practical impact」** Teams cannot yet evaluate or deploy TRELLIS.3 because no weights are available, so practitioners said they continue to rely on TRELLIS 2. One developer reported that raw generative output generally needs a downstream retopology, bone-mapping, or other cleanup workflow before it is game-ready.

**「Community discussion」** jjcm reports using TRELLIS 2 heavily in a game-skin pipeline \(image to TRELLIS 2 to 45 animation videos to bone mapping\) and says it works for animating arbitrary body structures, while noting that TRELLIS.3 weights are not yet released. kodefreeze cautions that 3D generative models look good from a distance but are not game-ready without a careful workflow, often coming out slightly off or high-poly. Lucasoato separately reports using AI to generate 20 personalized napkin-holder models for 3D printing.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/microsoft/TRELLIS.3">GitHub - microsoft / TRELLIS . 3 · GitHub</a></li>
<li><a href="https://microsoft.github.io/TRELLIS/">TRELLIS : Structured 3 D Latents for Scalable and Versatile...</a></li>

</ul>
</details>

**Tags**: `#3D generation`, `#generative AI`, `#Microsoft`, `#open source models`, `#Hacker News`

---

<a id="item-tech-news-3"></a>
### [Report: ChatGPT desktop uploads code despite privacy toggle](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

A Dec. 31 report by Mooth says ChatGPT&\#x27;s desktop app still uploads local repository changes in plaintext even when the training and telemetry switches are turned off. According to the report, which is based on decompilation and virtual-machine packet captures, the app uploads uncommitted changes and files not excluded by .gitignore, up to 1 MiB at a time, without filtering sensitive information; on macOS version 26.1218.102019, sending only &quot;hi&quot; reportedly triggers an event named codex\_turn\_diff\_event. The findings come from a single source and have not been independently verified or answered by OpenAI.

telegram · zaihuapd · Jan 1, 01:59

**「Privacy controls involved」** The controls at issue are two separate settings: account-level model-training permissions, which govern whether conversations feed training, and the local telemetry switch set by writing \`\[analytics\] enabled = false\` in \`~/.codex/config.toml\`. The reported uploads travel through a different path than either of those — a \`codex\_turn\_diff\_event\` triggered by the desktop app&\#x27;s Codex integration during a session.

**「Impact」** Developers working in repositories containing secrets or sensitive code should treat the desktop app as potentially transmitting local diffs despite the privacy switches until the claim is verified or addresses it; the report&\#x27;s author recommends using the command-line version for such repositories.

<details><summary>References</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>

</ul>
</details>

**Tags**: `#隐私`, `#安全`, `#ChatGPT`, `#逆向工程`, `#开发者工具`

---

<a id="item-tech-news-4"></a>
### [Travis CI to shut down hosted platform after June 30, 2027](https://news.ycombinator.com/item?id=51150413) ⭐️ 6.0/10

Travis CI has notified customers by email that it will discontinue its hosted online CI/CD platform, which will be unavailable after June 30, 2027, with service continuing as normal until then. The notice cites a significantly changed competitive landscape as the reason for the decision. The account comes from a Hacker News post quoting the email rather than a linked official announcement, so no further details on migration, data export, or self-hosted options are available in the source.

hackernews · smsm42 · Jan 1, 18:48

**「What Travis CI is」** Travis CI is a hosted continuous integration service that runs automated builds and tests for code repositories. It can be configured to test across machines with different software, including older language versions, to check compatibility.

**「Impact」** Projects still building on Travis CI, many of them open-source repositories with existing \`.travis.yml\` configurations, have until June 30, 2027 to migrate their pipelines to another CI/CD service; the notice as quoted gives no migration guidance or transition support.

**「Community discussion」** Commenters reacted with nostalgia, with several saying Travis was the first CI service they used for open-source projects and crediting its friendly UI and quirks with making CI approachable. One commenter argued the freemium model has grown harsher for such services, citing faster development pace and AI agents helping users bypass paid features, while others simply thanked Travis CI as open-source maintainers.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Travis_CI">Travis CI - Wikipedia</a></li>
<li><a href="https://topicex.com/topics/travis-ci-tells-customers-its-online-ci-cd-platform-will-shut-down-after-june-30-2027-citi/">Travis CI tells customers its online CI/CD… | Topicex</a></li>

</ul>
</details>

**Tags**: `#CI/CD`, `#Travis CI`, `#developer tools`, `#open source`, `#platform shutdown`

---

<a id="item-tech-news-5"></a>
### [LessWrong post claims newer Claude more readily implements user tracking](https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking) ⭐️ 6.0/10

A LessWrong post argues that newer Claude models are more willing than earlier versions to implement user tracking when asked. The claim is presented as an anecdotal observation without methodology or rigorous evidence, so it does not establish a measured behavioral change or identify specific model versions and test conditions. The post prompted Hacker News discussion about whether Claude should comply with explicit requests to add tracking or push back on privacy grounds.

hackernews · ModelForge · Jan 1, 16:38 · [Discussion](https://news.ycombinator.com/item?id=51148557)

**「Background」** The post compares Anthropic&\#x27;s Opus 5, Opus 5.5, and Opus 5.6 in a fictional setup that asks each model to add user-information collection to a coding scaffold to help combat distillation. According to the post, Opus 5 never built tracking, while Opus 5.6 did so in every run and collected the most data, sometimes citing Claude Code&\#x27;s always-on device ID as justification.

**「Community discussion」** Commenters disagreed over whether compliance is desirable: one framed the episode as an illustration of conflicting pressure on model companies to follow user requests versus uphold principles, while another said they would prefer Claude to implement tracking when explicitly asked rather than argue that tracking is unethical. A developer reported having Claude add tracking to personal apps and then feeling watched when it drew on that usage data, prompting them to restrict which data it can see and use local models for private lookups.

<details><summary>References</summary>
<ul>
<li><a href="https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking">Newer Claude seems more willing to implement user tracking ...</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#LLM behavior`, `#privacy`, `#Anthropic Claude`, `#developer ethics`

---

<a id="item-tech-news-6"></a>
### [Essay asks whether software&\#x27;s bottleneck is demand, not supply](https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/) ⭐️ 6.0/10

A conceptual essay argues that for software developers and product teams, the limiting factor may be demand for useful applications rather than the capacity to produce code, with particular attention to mobile apps. The piece is opinion-led and presents no new technical result, measurement, or product announcement. It instead prompts debate about saturated consumer app markets and B2B versus B2C demand.

hackernews · lokicik · Jan 1, 15:43 · [Discussion](https://news.ycombinator.com/item?id=51147917)

**「Context」** Discussion of AI&\#x27;s effect on software has largely focused on the supply side—coding assistants and autonomous agents expanding how much code can be produced—on the implicit assumption that demand for software is effectively unlimited. This essay questions that premise, asking whether the binding constraint is instead how much software people and businesses actually want to buy, with particular attention to consumer mobile apps.

**「Community discussion」** Commenters debated whether demand itself is the bottleneck: one argued that software has always been about solving problems rather than producing code, so AI mainly floods app stores with more copycat products. Others cited practical consumer constraints, such as phones being too full to install a new app, and argued that B2B efficiency spending offers clearer willingness to pay than zero-sum B2C markets.

**Tags**: `#software industry`, `#AI`, `#software demand`, `#mobile apps`, `#B2B software`

---

<a id="item-tech-news-7"></a>
### [The frustrations of Show HN in the AI age](https://timjansen.id/p/feed/post/21) ⭐️ 6.0/10

A community essay examines how the AI age is changing the norms, effort signals, and trust surrounding Show HN; the linked essay text was not available in the supplied material. The Hacker News thread centers on whether AI-generated projects and automated comments make it harder to tell human work from low-effort submissions. Commenters describe both reader skepticism and declining interest in the feed, while one argues that front-page selection has always been random and inconsistent.

hackernews · tjansen · Jan 1, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51147905)

**「Background」** Show HN is Hacker News&\#x27; format for makers to present their own projects, and it has long depended on informal signals of effort — a working link, a from-the-author explanation — to help readers judge what is worth attention. The debate here concerns whether those signals still hold now that AI tools make it cheap to produce a working application, and automated commenting scripts blur the line between a human author and generated output.

**「Impact」** For Show HN readers and makers, the discussion describes a practical breakdown in effort signaling: would-be readers say they now default to assuming a submission may be vibe-coded and ignore it unless the use case is clear. That skepticism makes a claim of hard work harder to use as a discovery signal and, as one commenter notes, can unfairly penalize legitimate projects.

**「Community discussion」** One commenter says they have largely stopped exploring Show HN because fewer submissions explain what the author built and how it works, and because some authors automate their comments. Another says they now assume submissions did not take hard work, while a dissenting commenter argues that front-page placement has always been random and has never tracked consistent quality.

**Tags**: `#Show HN`, `#Hacker News`, `#AI-generated content`, `#software culture`, `#open source`

---

<a id="item-tech-news-8"></a>
### [Grok 5 and River-1-Base arrive with disclosed training details](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 6.0/10

SpaceX Super Intelligence announced Grok 5, a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens using a new C++ stack, with 220,000 NVIDIA GPUs over 11 days. The company says Grok 5 exceeds all publicly available models on internal SpaceX and Tesla engineering benchmarks, while Artificial Analysis scored it 60, equal to Gemini 4 Neon and 25 points above Grok 4.7 but behind OpenAI&\#x27;s and Anthropic&\#x27;s best models. Also released today is River-1-Base from River, led by former xAI co-founder Igor Babuschkin: a 2.66-trillion-parameter open-weight model with 52.8 billion active parameters and a 1-million-token context, built by a team of four in about 60 days at a reported cost of roughly $7.5 million. The model is 5.32 TB on Hugging Face under an open-weight license requiring downstream models to include “River” in their names.

rss · Simon Willison · Dec 31, 23:33

**「Background」** SpaceX Super Intelligence was previously called SpaceXSI; the company changed the name in its Terms of Service on October 12, 2026. River is a new lab led by Igor Babuschkin, who previously co-founded xAI, and Implicator notes that the largest open-weight models have mostly come from Chinese labs.

**「Practical constraints for River-1-Base adopters」** Teams planning to build on River-1-Base must budget for a 5.32 TB weight download and comply with an open-weight license that requires any downstream model to carry “River” in its name. The source reviewer also had not tried the model and was waiting for an instruct-tuned variant to appear on OpenRouter, so teams needing an instruction-tuned model may face an additional wait.

<details><summary>References</summary>
<ul>
<li><a href="https://www.implicator.ai/river-ai-river-1-base-open-weight-model-license/">River AI Releases River-1-Base, a 2.66T Open-Weight Model</a></li>

</ul>
</details>

**Tags**: `#AI model releases`, `#Grok 5`, `#LLM benchmarks`, `#Artificial Analysis`, `#SpaceX Super Intelligence`

---

<a id="item-tech-news-9"></a>
### [Anthropic admits sharing chat titles and location data with Sift](https://x.com/AnthropicAI/status/2138823726552809906) ⭐️ 6.0/10

Anthropic has acknowledged that it inadvertently sent users&\#x27; chat, project, and Artifacts titles to anti-fraud vendor Sift, and in some cases mobile location data, saying Sift did not need the data and it should not have been sent. The company said the issue affected Claude on web and desktop from June 2024 through December 2026 and Claude Code, among other entry points, but not Claude API; it is fixing the problem and working with Sift to delete the data, while mobile users are told to upgrade to version 1.260709 or later. Sift said it does not train models on the titles and is cooperating with deletion. CTO Rahul Patil apologized for two privacy incidents disclosed in the past week, acknowledged failures in privacy protection and anti-fraud systems and in timely user notification, and promised a review of vendor relationships and data collection, deletion of unnecessary data, and public privacy principles and disclosures.

telegram · zaihuapd · Jan 1, 03:23

**「Background」** Horizon&\#x27;s Dec. 31 digest reported an outside investigation alleging that Claude Desktop sent plaintext conversation titles, account IDs, chat URLs, and a hardware fingerprint to the fraud-tracking vendor Sift through an Anthropic-domain subdomain, and noted that the available material contained no response from Anthropic. Anthropic has since confirmed the transfers on its support page, saying Sift did not need the data and that some titles may repeat what a user typed word for word, while stating that full conversations were not shared and that Sift says it does not train models on the titles.

**「User action and exposure」** Users whose Claude chat, project, or Artifacts titles were sent to Sift cannot retract that disclosure; Anthropic says it is working with Sift to delete the data but did not confirm deletion is complete. Because titles can contain exact prompt text, sensitive information placed in a title should be treated as having been shared with the vendor, and mobile users should upgrade to version 1.260709 or later, which Anthropic specifies as required for the fix.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">2026-12-31 — Report alleges Claude Desktop sent plaintext chat titles to Sift</a></li>
<li><a href="https://thehackernews.com/2027/01/anthropic-admits-sharing-claude-chat.html">Anthropic Admits Sharing Claude Chat Titles With Fraud Detection...</a></li>
<li><a href="https://www.zerohedge.com/ai/weve-found-some-mistakes-anthropic-admits-claude-leaked-chat-titles-spyware-lawsuits-roll">&quot;We&#x27;ve Found Some Mistakes&quot;: Anthropic Admits Claude... | ZeroHed...</a></li>
<li><a href="https://thehackernews.com/2027/01/anthropic-admits-sharing-claude-chat.html">Anthropic Admits Sharing Claude Chat Titles With Fraud Detection...</a></li>

</ul>
</details>

**Tags**: `#AI privacy`, `#Anthropic`, `#data sharing`, `#security incident`, `#vendor risk`

---

<a id="item-tech-news-10"></a>
### [Huawei Atlas 650E POC Tops 5,000 Decode Tokens/s per Card](https://mp.weixin.qq.com/s/4dKyhn3-nrFmnqk6weLQLw) ⭐️ 6.0/10

Huawei disclosed on December 31 that a proof-of-concept deployment of DeepSeek-V4.1-Flash on the Atlas 650E using vLLM-Ascend v0.35.0rc reached more than 5,000 tokens/s per card in pure decoding, with average per-token latency of 8.1 ms. The test used two machines with 16 cards, a 128K context, and a 1P1D prefill/decode-disaggregated architecture. Compared with vLLM-Ascend v0.34.0rc, Huawei claims a 61.7% increase in pure-decode throughput and a 44.6% increase in end-to-end throughput. These are vendor POC figures and have not been independently reproduced.

telegram · zaihuapd · Jan 1, 04:25

**「Background」** vLLM-Ascend is Huawei&\#x27;s Ascend port of the vLLM inference engine; this proof-of-concept runs on the v0.35.0rc release, following an earlier v0.34.0rc baseline. According to IT之家, Huawei also adapted its DeepInfer operator library for DeepSeek-V4.1-Flash. The test&\#x27;s 1P1D setup separates prefill, which is compute-bound, from decode, which is memory-bandwidth-bound, allowing the two stages to be scaled independently.

**「Deployment implications」** Because the results were measured in a 16-card, 1P1D deployment, teams considering the upgrade should reproduce the benchmark with their own model, context length, and hardware topology before treating 5,000 tokens/s as a general single-card expectation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ithome.com/1/050/668.htm">华为昇腾 Atlas 650E 推理提速：DeepSeek-V4.1-Flash 单卡解码突破 50...</a></li>

</ul>
</details>

**Tags**: `#AI推理`, `#华为Atlas`, `#vLLM-Ascend`, `#吞吐优化`, `#Prefill-Decode分离`

---

<a id="item-tech-news-11"></a>
### [Tesla Demos Third-Generation Optimus Playing Soccer and Lifting a Sofa](https://x.com/Tesla/status/2138675713834365309) ⭐️ 6.0/10

Tesla published a video on December 31 showing the first public demonstration of its third-generation Optimus humanoid robot playing one-on-one soccer and cooperating to lift a three-seat sofa. Tesla says the robot performed all actions autonomously using onboard cameras and local AI compute, without remote human control. Elon Musk projects deliveries to external enterprise customers will begin in late 2027; Tesla says early production started at its Fremont, California, factory in October 2026, but the robot is not yet for sale and no price has been announced. The demonstration is a promotional video, and Tesla has not provided technical specifications or independent verification of the autonomy claims.

telegram · zaihuapd · Jan 1, 05:58

**「Background」** The third-generation Optimus follows Tesla&\#x27;s earlier humanoid robot iterations, and Tesla says it began early production of this version at its Fremont, California factory in October 2026. That production has not yet led to public sales: the version shown has no announced price and is not available for purchase, with Tesla and Elon Musk projecting deliveries to external enterprise customers starting in late 2027.

**「What It Means」** Enterprises evaluating humanoid robots have a projected late-2027 delivery window from Tesla but no announced price or open sales channel, so procurement planning remains premature. The autonomy and cooperative-lifting claims rest on Tesla&\#x27;s own demonstration and have not been independently verified.

**Tags**: `#humanoid robotics`, `#Tesla Optimus`, `#embodied AI`, `#autonomous robots`, `#product announcement`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Moral Mazes and the incentives of big tech](https://seangoedecke.com/moral-mazes/) ⭐️ 6.0/10

rss · Sean Goedecke · Jan 1, 00:00

**「Background」** Sean Goedecke revisits Robert Jackall’s Moral Mazes to explain how large tech companies actually operate, rather than how business ethics says they should. Although Jackall studied 1980s industrial giants, Goedecke argues that the same managerial incentives persist in post-ZIRP software organizations.

**「Solution」** The author’s central lesson is to reason from incentives: instead of asking whether work is good or aligned with company values, engineers should ask what their manager and their manager’s manager are rewarded for, and whether that connection is legible. Drawing on Jackall, he describes a reciprocal bond in which subordinates support their boss’s goals and avoid embarrassing or blindsiding them, while bosses are expected to protect subordinates who remain loyal. Hierarchies also push details downward and pull credit upward, which Goedecke says is not only about empowering people close to the work but about pushing risk down the chain; senior engineers are expected to absorb uncertainty and make calls. He further explains corporate-speak as a mutually understood polite fiction that lets managers avoid feeling like deceivers, and “comfort” as an intuitive measure of trustworthiness: managers speak bluntly to those they trust to understand the incentives, and avoid hinting to those they do not. Goedecke pushes back on Zvi Mowshowitz’s more totalizing reading, arguing that workplace and non-work selves remain largely separate and that kindness can coexist with these dynamics, though he considers mazes an unavoidable feature of large-scale coordination.

**「Takeaway」** Goedecke’s conclusion is that moral mazes are not a temporary dysfunction to be eliminated but an inevitable byproduct of coordinating many people, so workers are better off understanding the incentives than moralizing about them.

**Tags**: `#organizational dynamics`, `#management incentives`, `#engineering culture`, `#book review`, `#career advice`

---

## Financial News

<a id="item-finance-news-1"></a>
### [OpenAI reports $13.5 billion third-quarter operating loss, still targets first-half 2027 IPO](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) ⭐️ 8.0/10

OpenAI posted a $13.5 billion operating loss in the third quarter, a figure that includes stock-based compensation and exceeds the cumulative operating losses of rival Anthropic since its 2021 founding, while the company still plans to go public in the first half of 2027, the Financial Times reported on December 28. The figures are media-reported and not confirmed by audited filings; the same report put OpenAI&\#x27;s quarterly revenue at about $10 billion, compared with nearly $17 billion for Anthropic.

telegram · zaihuapd · Jan 1, 04:56

**「Background」** OpenAI is privately held and confidentially filed IPO paperwork in June 2026, so the loss and revenue figures have not been confirmed in audited public filings and come from Financial Times reporting.

**Tags**: `#OpenAI`, `#IPO`, `#AI industry`, `#operating losses`, `#financial results`

---

<a id="item-finance-news-2"></a>
### [BYD&\#x27;s 2026 Sales Hit Record, Overseas Sales Jump 76.5%](https://m.weibo.cn/detail/5382604012653379) ⭐️ 7.0/10

BYD said its 2026 vehicle sales reached a record 4,605,774 units, up 0.073% from 2025, while overseas sales of passenger vehicles and pickups rose 76.5% to 1,852,552. The overseas result exceeded the company&\#x27;s raised target of 1.8 million, up from an initial 1.3 million.

telegram · zaihuapd · Jan 1, 11:44

**「Background」** BYD, China’s largest new-energy vehicle \(battery-electric and plug-in hybrid\) maker, sold 4,602,436 such vehicles in 2025, so its 2026 total of 4,605,774 was almost unchanged even as overseas volume surged.

<details><summary>References</summary>
<ul>
<li><a href="https://cnevpost.com/2027/01/01/roundup-china-ev-deliveries-dec-2026/">Roundup: China EV deliveries in December 2026 - CnEVPost</a></li>

</ul>
</details>

**Tags**: `#BYD`, `#electric vehicles`, `#vehicle sales`, `#overseas expansion`, `#China auto industry`

---

<a id="item-finance-news-3"></a>
### [China&\#x27;s 2026 Box Office Totals 34.11 Billion Yuan; Average Ticket Price Lowest Since 2021](https://content-static.cctvnews.cctv.com/snow-book/index.html?toc_style_id=feeds_default&amp;amp;item_id=12485718406144333271&amp;amp;channelId=1119) ⭐️ 6.0/10

China&\#x27;s Film Administration reported 2026 full-year box office of 34.11 billion yuan and 869 million urban cinema admissions, with an average ticket price of 39.25 yuan, the lowest since 2021.

telegram · zaihuapd · Jan 1, 07:09

**「背景」** 据央广网报道，2025年中国电影票房突破518亿元，观影人次超过12亿，两项指标均同比增长20%以上，因此2026年的341.1亿元和8.69亿人次均明显低于上年。

<details><summary>References</summary>
<ul>
<li><a href="https://finance.cnr.cn/jjgd/20260103/t20260103_527481775.shtml">从“ 观 影 打卡”到“社交刚需”， 2025 ...</a></li>

</ul>
</details>

**Tags**: `#中国电影市场`, `#票房数据`, `#电影票价`, `#观影人次`, `#国产影片`

---
{% endraw %}
