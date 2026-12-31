---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

{% raw %}
> From 42 items, 14 important content pieces were selected

---

**Security**
1. [CISA Adds HaloPSA Authentication Bypass \(CVE-2026-160777\) to KEV Catalog](#item-security-news-1) ⭐️ 8.2/10
2. [Third VMware vCenter Flaw Flagged as Exploited in Two Months](#item-security-news-2) ⭐️ 8.0/10

**Technology News**
1. [River-1-Base: 2.66T open-weight model, traces-for-access offer](#item-tech-news-1) ⭐️ 8.0/10
2. [Codex desktop app reportedly uploaded local code despite opt-outs](#item-tech-news-2) ⭐️ 8.0/10
3. [Report alleges Claude Desktop sent plaintext chat titles to Sift](#item-tech-news-3) ⭐️ 8.0/10
4. [Grok 5 post claims 1.8T-parameter looped transformer, 100T training tokens](#item-tech-news-4) ⭐️ 8.0/10
5. [US agencies urge faster post-quantum migration; NIST sets 2027 cutoff](#item-tech-news-5) ⭐️ 8.0/10
6. [Brendan Gregg&\#x27;s Performance Prompts for LLM Agents](#item-tech-news-6) ⭐️ 7.0/10
7. [ReconX Reports 2,000+ Websites Hosting No-Click iPhone Attack Tools](#item-tech-news-7) ⭐️ 7.0/10
8. [LLM produces quines in 9,502 languages via byte-exact feedback](#item-tech-news-8) ⭐️ 6.0/10
9. [Unofficial minimal Chromium build published in F-Droid](#item-tech-news-9) ⭐️ 6.0/10
10. [&\#x27;Good Enough&\#x27; Local LLM Inference on Mac](#item-tech-news-10) ⭐️ 5.0/10

**Financial News**
1. [Trump signs law banning Chinese-linked car sales in U.S. through at least 2042](#item-finance-news-1) ⭐️ 9.0/10
2. [Chinese Phone Makers Cut Mid-to-High-End Prices by Up to 1,000 Yuan at Year-End](#item-finance-news-2) ⭐️ 6.0/10

---

## Security

<a id="item-security-news-1"></a>
### [CISA Adds HaloPSA Authentication Bypass \(CVE-2026-160777\) to KEV Catalog](https://www.cisa.gov/news-events/alerts/2026/12/31/cisa-adds-one-known-exploited-vulnerability-catalog) ⭐️ 8.2/10

CISA added one vulnerability to its Known Exploited Vulnerabilities \(KEV\) Catalog on the basis of evidence of active exploitation: CVE-2026-160777, an authentication bypass using an alternate path or channel in Halo Service Solutions HaloPSA. CISA states this vulnerability type is a frequent attack vector and poses significant risks to the federal enterprise. Federal Civilian Executive Branch \(FCEB\) agencies must prioritize rapid remediation under Binding Operational Directive \(BOD\) 26-04; CISA encourages all organizations to adopt risk-based vulnerability management and prioritize KEV Catalog entries.

rss · CISA Advisories · Dec 31, 12:00

**「Affected Products」** \- Halo Service Solutions HaloPSA — authentication bypass using an alternate path or channel \(CVE-2026-160777\).
\- Specific affected version ranges: not stated in the source.
\- Required configuration or exposure conditions: not stated in the source.

**「Fix」** \- The source does not list a patched version, update identifier, or specific mitigation for CVE-2026-160777; no public mitigation is provided in this alert. Consult the CVE record and the vendor&\#x27;s advisory for remediation details.
\- FCEB agencies: BOD 26-04 requires prioritizing rapid remediation of KEV-listed CVEs on publicly exposed assets that grant total control of the asset after exploitation, while deferring action on lower-risk vulnerabilities.
\- FCEB agencies: BOD 26-04 also sets expectations for checking whether threat actors compromised a system before the patch was applied.
\- All other organizations: CISA encourages adopting risk-based vulnerability management and prioritizing remediation of KEV Catalog vulnerabilities.
\- CISA continues to add vulnerabilities that meet its specified KEV criteria; exploited vulnerabilities not yet listed can be submitted through CISA&\#x27;s KEV Nomination Form \(requires a CVE ID, evidence of exploitation, and clear mitigation guidance\).

**「Exploitation」** CISA states the KEV addition is &quot;based on evidence of active exploitation.&quot; The alert provides no further detail on the nature of the exploitation, no proof-of-concept availability, and no scanning or targeting volume data. CISA characterizes this vulnerability class as a frequent attack vector for malicious cyber actors.

**「Background」** According to NVD, CVE-2026-160777 affects HaloPSA versions prior to 2.250.115 and beta builds prior to 2.264.9; the /api/Tickets endpoint treats anonymous requests as trusted imports when the Slack import flags \_isimport and \_importtype are set to slack \(tool-1-1\). Vendor remediation guidance is to upgrade to 2.250.115 or later, or beta 2.264.9 or later \(tool-1-2\). Threat reporting describes the issue as &quot;Halo2Shell,&quot; allowing an attacker with no login to obtain administrator access to a Halo service desk and run commands on a self-hosted server; Halo patched its hosted platform and reported no breach there, while self-hosted servers were being attacked \(tool-1-3\).

<details><summary>References</summary>
<ul>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-160777">NVD-CVE-2026-160777</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-160777">CVE-2026-160777 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://threatdefence.com/article/halo2shell-cve-2026-160777-halopsa-haloitsm-patching-hunting">Halo2Shell CVE-2026-160777: Halo Patching and Hunting ...</a></li>

</ul>
</details>

**Tags**: `#CISA KEV`, `#认证绕过`, `#在野利用`, `#HaloPSA`, `#CVE-2026-160777`, `#漏洞通告`

---

<a id="item-security-news-2"></a>
### [Third VMware vCenter Flaw Flagged as Exploited in Two Months](https://www.securityweek.com/third-vmware-vcenter-flaw-flagged-as-exploited-in-two-months/) ⭐️ 8.0/10

CVE-2026-149566 is a high-severity, authenticated command injection vulnerability in a VMware vCenter sendmail workflow that can lead to arbitrary command execution. SecurityWeek reports it as the third vCenter flaw flagged as exploited within a two-month span.

rss · SecurityWeek · Dec 31, 10:30

**「Affected」** \- VMware vCenter, affected versions not specified in the source.
\- The flaw requires authentication to exploit \(an authenticated attacker is a precondition\).
\- The vulnerable component is a sendmail workflow.

**「Fix」** No patch version, update identifier, or workaround is listed in the source. No public mitigation is provided; the only stated precondition is that exploitation requires authentication, so limiting access to trusted accounts is the sole constraint mentioned.

**「Exploitation」** The vulnerability has been flagged as exploited in the wild, according to the headline, making it the third VMware vCenter flaw so flagged in two months. No exploitation timeline, PoC availability, or scanning data is provided in the source.

**Tags**: `#vmware`, `#vcenter`, `#command-injection`, `#CVE-2026-149566`, `#in-the-wild-exploitation`, `#authenticated`, `#rce`

---

## Technology News

<a id="item-tech-news-1"></a>
### [River-1-Base: 2.66T open-weight model, traces-for-access offer](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI has released River-1-Base, which it describes as a 2.66T-parameter open-weight base model, alongside an offer of free access to Kimi 3.1 Pro and DeepSeek V4.1 Flash in exchange for sharing user traces. The release provides no architecture, training, or benchmark details, so the parameter count and capabilities are vendor claims rather than independently verified results. The company&\#x27;s CEO also took questions in a Hacker News AMA, where commenters probed the model&\#x27;s size and the privacy terms of the offer.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Context」** River-1-Base is a pretrained base checkpoint rather than an instruction-tuned or chat model, according to its Hugging Face model card, and River AI describes it as a sparse model that activates 52.8B of its 2.66T parameters per token \(50× sparsity\) with a native 1M-token context. The free-access offer discussed alongside the release is River AI&\#x27;s River Pilot promotion, which provides access to DeepSeek V4.1 Flash alongside Kimi K3.1 Pro.

**「Impact」** Developers can download and evaluate the weights without a paid API, but those who accept the free competitor-model access must share their traces, and organizations assessing the model have no published architecture or benchmarks to check its claimed 2.66T parameters.

**「Community discussion」** Commenters weighed the traces-for-access trade-off: one said explicit terms let them consciously choose which conversations to share, while another joked that users should download the weights before biometric requirements appear. Others asked whether 2.66T parameters makes it the largest open-weight model, and one commenter speculated that River AI might be distilling Chinese models.

<details><summary>References</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li>River Pilot adds free DeepSeek V4.1 Flash alongside Kimi K3.1 Pro for multi-agent coding · AGI Hunt</li>

</ul>
</details>

**Tags**: `#open-weight models`, `#large language models`, `#model distillation`, `#data privacy`, `#AI industry`

---

<a id="item-tech-news-2"></a>
### [Codex desktop app reportedly uploaded local code despite opt-outs](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

A GitHub issue reports that OpenAI&\#x27;s Codex desktop app sent local code changes—including untracked files outside .gitignore, such as .env.local—to OpenAI&\#x27;s servers after a turn even with training and analytics disabled. A vendor response quoted in the comments said the server-side training opt-out was respected in this case, while attributing the uploads to a June bug in the Codex app that sent local code changes after a turn even when analytics were switched off.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Context」** The Codex desktop app is the graphical counterpart to OpenAI’s command-line coding agent, and OpenAI says its training opt-out is enforced server-side independently of client analytics settings. According to OpenAI’s 31 December 2026 statement, the local-code uploads came from a bug introduced in June; the company said it has disabled the feature and that its servers discard the data.

**「Exposure and remediation」** Developers who used the Codex desktop app with training and analytics disabled should treat any uncommitted or untracked workspace file as potentially exposed: the reported bug in ChatGPT Desktop 26.1218.102019 uploaded plaintext Git diffs of up to 1 MiB with no filename filtering or secret redaction, covering files such as \`.env.local\`, and third-party write-ups covering the report advise rotating credentials found in those files. OpenAI&\#x27;s thread response maintains that the training opt-out is enforced server-side and was respected in this case, but that assurance does not address secrets that the client already transmitted.

**「Community discussion」** Commenters emphasized that the upload included untracked files with no filename filtering or secret redaction, calling the behavior &quot;bad.&quot; One commenter noted that this and earlier Claude issues seemed confined to desktop apps and asked whether CLI coding agents are inherently safer, while another said they were looking forward to AI running mostly locally.

<details><summary>References</summary>
<ul>
<li><a href="https://casrai.org/news/chatgpt-app-sent-code-changes-openai-analytics-off-bug-since-june-2026">OpenAI app sent code with analytics off — CASRAI</a></li>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and ...</a></li>
<li><a href="https://enjoy.dev/blog/codex-uploaded-local-code/">Did Codex upload your code? What ChatGPT’s desktop app sent ...</a></li>
<li><a href="https://news.lavx.hu/article/chatgpt-desktop-uploads-local-code-despite-disabled-privacy-controls">ChatGPT Desktop Uploads Local Code Despite Disabled Privacy ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#AI coding assistants`, `#security`, `#telemetry`, `#OpenAI Codex`

---

<a id="item-tech-news-3"></a>
### [Report alleges Claude Desktop sent plaintext chat titles to Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

A reported investigation linked from the repository claims that Claude Desktop sent plaintext conversation titles, Claude account IDs, specific chat URLs, and a detailed hardware fingerprint to the third-party fraud tracker Sift through s-cdn.anthropic.com, an Anthropic-domain subdomain. The claim is based on locally cached background requests described in the linked posts and includes titles said to describe personal health queries. The supplied material contains no Anthropic response or independent confirmation of the findings.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「How the tracking worked」** Sift, also referred to as Sift Science, is a third-party fraud-prevention service, and the researcher&\#x27;s report says Claude Desktop loaded its script from an Anthropic domain through a CNAME-cloaked endpoint. CNAME cloaking makes requests to a third-party vendor appear to originate from the first-party domain, which is why such traffic can be mistaken for the company&\#x27;s own telemetry.

**「Impact」** For Claude Desktop users, the alleged disclosure means conversation titles—not merely opaque identifiers—may leave the device through telemetry, so privacy and security reviews should treat titles as potentially exposed and inspect egress to s-cdn.anthropic.com.

**「Community discussion」** Commenters largely treated the alleged plaintext titles as hard to defend, with one citing a personal health query; a former Sift employee offered context on how Sift&\#x27;s fraud-scoring thresholds work without endorsing the collection, and another argued that any telemetry should be assumed to collect everything.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.arageek.com/en/researcher-says-claude-desktop-sent-private-chat-titles-to-fraud-tracker-sift-science">Claude Desktop Reportedly Sent Private Chat Titles to Fraud ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#Anthropic Claude`, `#telemetry`, `#third-party tracking`

---

<a id="item-tech-news-4"></a>
### [Grok 5 post claims 1.8T-parameter looped transformer, 100T training tokens](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

A Hacker News discussion centers on a claimed Grok 5 release, with commenters quoting the post for unusually specific details: a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens and a rewritten reinforcement-learning stack. The supplied material includes no full article or official confirmation, so the architecture, training scale, and performance figures remain unverified. Commenters also cite a chart claiming Grok 5 trained about 20x faster than Grok 4.5, a 1.5-trillion-parameter model described as eight months older.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Prior 1.8T looped-model plan」** ForkLog reported on December 25 that Elon Musk had revised xAI&\#x27;s plans so that a 1.8-trillion-parameter looped model would be released as Grok 4.8 rather than Grok 4.9, saying the looped design far outperformed a 1.7T unlooped model. The Grok 5 discussion describes that same 1.8T looped-transformer configuration, now said to be trained on 100 trillion tokens, as the basis for the claimed release.

**「Community discussion」** Some technically oriented commenters praised the reported focus on RL-stack flexibility and experiment throughput, with one arguing that the highlighted changes are the bottlenecks a careful team would address first. Another raised whether frontier labs are converging on the same algorithms and optimizations or finding different ones that yield similar results, while a third flagged the rarity of publishing parameter and token counts and argued that a claimed 20x training-speed gain would imply well-resourced firms can train models from scratch much faster.

<details><summary>References</summary>
<ul>
<li><a href="https://forklog.com/en/musk-revises-grok-4-8-plans-announces-beta-version/">Musk Revises Grok 4.8 Plans, Announces Beta Version | ForkLog</a></li>

</ul>
</details>

**Tags**: `#AI models`, `#LLM training`, `#reinforcement learning`, `#model architecture`, `#Hacker News`

---

<a id="item-tech-news-5"></a>
### [US agencies urge faster post-quantum migration; NIST sets 2027 cutoff](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

Five U.S. government agencies, including the NSA, issued a joint statement on Dec. 30 calling for accelerated migration to post-quantum cryptography, while NIST updated its guidance the same day. NIST now marks elliptic-curve algorithms below 384 bits as deprecated and says they are to be disallowed after Dec. 31, 2027. The statement lists DSA, deprecated Diffie-Hellman groups, pairing-based cryptography, and curves such as P-256 and Ed25519, identifying the first three categories as most vulnerable and requiring immediate mitigation; the guidance also says RSA and other algorithms will be deprecated after the end of 2028, with full disallowance proposed after the end of 2032.

telegram · zaihuapd · Dec 31, 01:54

**「Background」** Post-quantum migration means replacing the public-key algorithms used in protocols such as TLS, code signing, and identity systems with algorithms designed to resist attack by a future quantum computer. The agencies&\#x27; guidance ranks legacy algorithms by urgency: DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography are named as the most exposed and needing immediate mitigation, while elliptic-curve algorithms such as P-256 and Ed25519 are deprecated now and slated for disabling after December 31, 2027, and RSA and other algorithms are to be deprecated after the end of 2028 and disabled after the end of 2032.

**「Impact」** Operators whose systems still rely on sub-384-bit elliptic curves such as P-256 and Ed25519, DSA, pairing-based cryptography, or the deprecated Diffie-Hellman groups need an inventory and replacement plan before the December 31, 2027 disable date, with RSA-based dependencies facing deprecation after end-2028 and a planned full disable after end-2032. Pressure is likely to arrive before those official dates: Oneleet notes that US federal, UK and EU migration deadlines span 2026 to 2035 and that customers raise the question in security reviews years in advance, while analysis cited by Intokened cautions that the advisory signals urgency rather than evidence that 256-bit curves are already broken.

<details><summary>References</summary>
<ul>
<li><a href="https://www.oneleet.com/blog/post-quantum-tls-ssh-nsa-advisory">NSA Post - Quantum Advisory: Are You Exposed? | Oneleet</a></li>
<li><a href="https://intokened.com/en/articles/ai-threat-to-bitcoin-nsa-warning-quantum-crypto-crash-explained">AI threat to bitcoin: what the NSA warning really means</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST`, `#cryptographic standards`, `#cybersecurity policy`, `#migration deadlines`

---

<a id="item-tech-news-6"></a>
### [Brendan Gregg&\#x27;s Performance Prompts for LLM Agents](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg published a practitioner-oriented write-up on using prompts to guide performance optimization work with LLM agents. The piece is aimed at performance engineers and developers using LLM-assisted coding, and the accompanying Hacker News discussion focuses on the approach&\#x27;s limits and its dependence on profiling or observability data. The supplied material does not include the post&\#x27;s text, so specific prompt techniques or measured results cannot be summarized here.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Background」** The post continues Brendan Gregg&\#x27;s recent framing of a &quot;performance prompts&quot; era in performance engineering, following the earlier eras he labels performance math \(1960s–2000s\) and performance tools \(2000s–2020s\). It also builds on talks in which he shared prompts for performance analysis and optimization.

**「Community discussion」** Commenters debated how much prompting performance work requires: musjleman found vague profiling requests lackluster for already-fast native code and recommended asking for refactoring and API insights, while stiglitz warned that a prompt to &quot;find 10 areas that can be optimized&quot; will yield seven credible-sounding but illegitimate targets if only three are real. jcalabro reported that agents do excellent performance work only when given the right data, and TheMrZZ said agents can run CPU profiles with little instruction but remain unreliable.

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>

</ul>
</details>

**Tags**: `#performance engineering`, `#LLM prompting`, `#profiling`, `#AI agents`, `#observability`

---

<a id="item-tech-news-7"></a>
### [ReconX Reports 2,000+ Websites Hosting No-Click iPhone Attack Tools](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX claims that, as of December 30, it found DarkSword and Coruna iPhone attack tools embedded on more than 2,000 websites, including over 500 belonging to public institutions, banks, schools, hospitals, businesses, and media outlets. According to the report, the tools require no click or download: simply opening an infected page can compromise an iPhone running iOS 18.4 through 18.7.2, allowing attackers to read messages, saved passwords, and crypto wallets. ReconX also says attackers are targeting iOS 26 and succeeded on version 26.0.0. The finding comes only from ReconX&\#x27;s own report, as relayed by Telegram, and has not been independently verified; no vulnerability details were provided.

telegram · zaihuapd · Dec 31, 07:55

**「Background」** The reported toolkits are split by OS generation: coverage of the ReconX research says Coruna targets iOS 13.0 through 17.2.1, while DarkSword covers iOS 18.4 through 18.7.2, so a device&\#x27;s exposure depends on the iOS version it is running. Both are served from compromised third-party websites rather than through an app or profile install, which is why the campaign is described in terms of infected sites rather than a single malicious domain.

**「Mitigation」** Because DarkSword can trigger when an affected iPhone merely opens a compromised page, users on iOS 18.4–18.7.2 cannot rely on avoiding clicks and need a patched release. TidBITS reports that iPhone XR, XS, and XS Max can update to iOS 18.7.6 while other models can move to iOS 26.3.1, and Vucense reports that Apple has released iOS/iPadOS 18.7.7 for older devices to patch DarkSword.

<details><summary>References</summary>
<ul>
<li>DarkSword iPhone hack: how it works, which sites carry it | ReconX Research</li>
<li>iPhone attack code sat on 2,000+ websites, including Roll Call, ReconX says | MLQ.ai</li>
<li>Widespread iPhone Malware Campaign Exploits Over 2,000 Compromised Websites | The Front Page</li>
<li><a href="https://tidbits.com/2026/03/23/darksword-exploit-threatens-iphones-still-running-ios-18/">DarkSword Exploit Threatens iPhones Still Running iOS 18 - TidBITS</a></li>
<li><a href="https://vucense.com/tech-guides/security-101/apple-releases-urgent-security-fix-for-older-devices-to-protect-against-darksword-attacks/">Apple Releases Urgent Security Fix for Older Devices</a></li>

</ul>
</details>

**Tags**: `#网络安全`, `#iOS`, `#零点击漏洞`, `#恶意网站`, `#Apple`

---

<a id="item-tech-news-8"></a>
### [LLM produces quines in 9,502 languages via byte-exact feedback](https://ghuntley.com/quine/) ⭐️ 6.0/10

A post describes a project in which an LLM produced self-reproducing quine programs in 9,502 programming languages, using an offline sandbox and byte-exact feedback loops to iterate until the output matched. The author presents this as evidence that LLMs can write working code in languages almost no living human has used, and that language-specific developer identity no longer matters.

hackernews · ghuntley · Dec 31, 13:55 · [Discussion](https://news.ycombinator.com/item?id=51132740)

**「Background」** A quine relay is a chain of programs in which each language&\#x27;s program writes the source for the next, eventually reproducing the original. Yusuke Endoh&\#x27;s mame/quine-relay was the prior benchmark for this trick, chaining 128 languages, and Endoh demonstrated that relay running on GitHub Actions. The current project, Blood Ouroboros, extends the same construction to 9,502 languages.

**「Community debate」** Commenters disputed the claim that developer identity tied to a language no longer matters, with one arguing that a language and ecosystem shape a programmer&\#x27;s mindset and sensibilities. Others challenged the assertion that LLMs can program in every existing language, citing poorly documented grammars as a likely failure point, and one commenter noted that the earlier quine-relay project chained 128 languages.

<details><summary>References</summary>
<ul>
<li><a href="https://ghuntley.com/quine/">9,502 programming languages in one self-reproducing loop</a></li>
<li><a href="https://twitter.com/mametter/status/1166473567627702272">Yusuke Endoh on Twitter: &quot; Quine - relay successfully runs on GitHub...&quot;</a></li>

</ul>
</details>

**Tags**: `#LLM code generation`, `#esoteric programming languages`, `#quines`, `#AI coding agents`, `#Hacker News discussion`

---

<a id="item-tech-news-9"></a>
### [Unofficial minimal Chromium build published in F-Droid](https://f-droid.org/packages/org.chromium.chrome.fdroid/) ⭐️ 6.0/10

An unofficial, minimally modified Chromium build is available in F-Droid as org.chromium.chrome.fdroid. The project&\#x27;s author says it is essentially upstream Chromium with only the minimum changes needed for F-Droid to build it, and that its NonFreeNet anti-feature is intentional because this is not a privacy fork. The author recommends Titanium, a Vanadium-based browser with stronger defaults and extension support, for users seeking more privacy.

hackernews · \_ZeD\_ · Dec 31, 07:49 · [Discussion](https://news.ycombinator.com/item?id=51129807)

**「Background」** Chromium is the open-source browser project that Google Chrome is built from, and F-Droid is an Android app repository that distributes free and open-source software and labels apps with anti-features such as NonFreeNet when they depend on non-free network services. This listing is an unofficial Android build of Chromium rather than an official Google release, and F-Droid&\#x27;s anti-feature tagging reflects the build&\#x27;s network behavior even when it contains no proprietary libraries.

**「Impact」** Android users can install a close-to-upstream Chromium build through F-Droid, but should not assume it is privacy-hardened: a commenter citing F-Droid&\#x27;s anti-feature note says it connects to translate.googleapis.com at startup and content-autofill.googleapis.com on forms even when both toggles are off.

**「Community discussion」** Commenters emphasized that the package is unofficial and that earlier Chromium forks in F-Droid were often abandoned because maintaining them is time-consuming, though one suggested this project may last longer because it changes less. Others recommended Titanium, Graphite, or Kromite as more private or secure alternatives, and one noted that official Chromium builds for Android are available but must be installed manually.

<details><summary>References</summary>
<ul>
<li><a href="https://f-droid.org/packages/org.chromium.chrome.fdroid/">Chromium | F - Droid - Free and Open Source Android App Repository</a></li>
<li><a href="https://f-droid.org/">F - Droid - Free and Open Source Android App Repository</a></li>
<li><a href="https://gitlab.com/fdroid/fdroid-website/-/issues/749">Non F - Droid build variant that uses proprietary libraries. Anti - feature ...</a></li>

</ul>
</details>

**Tags**: `#Chromium`, `#F-Droid`, `#Android`, `#open source`, `#privacy`

---

<a id="item-tech-news-10"></a>
### [&\#x27;Good Enough&\#x27; Local LLM Inference on Mac](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/) ⭐️ 5.0/10

A personal Nightwatch Cybersecurity post describes a Mac-based local LLM setup built around Qwen3.6-35B-A3B at Q2 quantization, which the author frames as &quot;good enough&quot; for their work. The report provides configuration details, but it is a personal account rather than a controlled benchmark and does not clearly define which workloads the setup is meant to handle.

hackernews · nwcs · Dec 31, 14:04 · [Discussion](https://news.ycombinator.com/item?id=51132881)

**「Background」** The configuration described in the post, as quoted in the discussion, is Qwen3.6-35B-A3B at Q2 quantization — a 35-billion-parameter model compressed to roughly 2 bits per weight, the aggressive end of the memory-versus-quality tradeoff for local runs. A same-size successor, Qwen4-35B-A3B, is now distributed for local use through Unsloth GGUF and Ollama with published footprints of about 18 GB at 3-bit and 37 GB at 4-bit, and Qwen3.6-35B-A3B is by now mainly used as a comparison baseline in local benchmarks against newer models — the basis for commenters calling the post&\#x27;s model choice outdated.

**「Impact」** For developers weighing a similar Mac setup, the discussion points to two concrete checks: whether a Q2-quantized model is current enough for the intended task, and whether prompt preprocessing on large coding contexts introduces interactive latency.

**「Community Discussion」** Commenters challenged the setup&\#x27;s model currency and quantization, with one calling Qwen3.6-35B-A3B outdated relative to Qwen4 35B and Q2 well below common &quot;good enough&quot; thresholds, while another asked for specific workloads rather than general claims. Other Mac users reported that a 64GB M5 Pro Mac mini running Muse Glimmer 1.5 reached about 70 tokens/s on Splash, but that large-context prompt preprocessing could take up to 30 seconds and undermine interactive use.

<details><summary>References</summary>
<ul>
<li><a href="https://threatfrontier.com/articles/lfm2-5-24b-a2b-vs-qwen3-6-35b-a3b">LFM2.5-24 B - A 2 B vs Qwen 3 . 6 - 35 B - A 3 B : Local Benchmarks</a></li>
<li><a href="https://reapi.ai/resources/qwen4-35b-a3b">Qwen 4 - 35 B - A 3 B Local Setup: Unsloth GGUF, Ollama &amp; 18GB RAM</a></li>

</ul>
</details>

**Tags**: `#local LLM inference`, `#Apple Silicon`, `#quantization`, `#Qwen`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump signs law banning Chinese-linked car sales in U.S. through at least 2042](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

President Donald Trump signed legislation on Dec. 30 that bans the import, manufacture and sale in the United States of Chinese-affiliated cars and related software and hardware used to connect vehicles to networks, until at least 2042. The law, passed by Congress on national security and jobs grounds, sets a 2032 deadline for Chinese heavy trucks and buses and allows civil penalties for violations.

telegram · zaihuapd · Dec 31, 07:18

**「Background」** The measure, known as the Connected Vehicle Security Act and backed by both Republicans and Democrats, was passed by Congress citing national security and job-protection concerns, according to Reuters and other reports.

<details><summary>References</summary>
<ul>
<li>Trump signs legislation to ban Chinese cars from US market</li>
<li>Trump signs legislation banning Chinese cars through 2042</li>

</ul>
</details>

**Tags**: `#trade policy`, `#US-China relations`, `#automotive industry`, `#regulation`, `#connected vehicles`

---

<a id="item-finance-news-2"></a>
### [Chinese Phone Makers Cut Mid-to-High-End Prices by Up to 1,000 Yuan at Year-End](https://www.yicai.com/news/103515356.html) ⭐️ 6.0/10

Several major Chinese smartphone makers cut prices on mid-to-high-end models by as much as 1,000 yuan at year-end: Huawei lowered Mate 90 series prices by 500–1,000 yuan, while Xiaomi cut the 17 Ultra’s starting price by 1,000 yuan to 6,999 yuan. OPPO and vivo also offered reductions, as manufacturers use their own discounts and channel promotions to replace exiting handset purchase subsidies.

telegram · zaihuapd · Dec 31, 12:30

**「Background」** The cuts follow the withdrawal of China&\#x27;s national subsidy for new phone purchases, which had been reducing the price consumers actually paid at checkout. With that support gone, Huawei, Xiaomi, OPPO and vivo are relying on their own discounts and channel promotions to keep replacement demand going.

<details><summary>References</summary>
<ul>
<li>国补退出后，华为小米 OPPO 等纷纷降价，换机时机到了吗|OPPO|vivo|华为|小米|Mate 90 系列|手机降价潮|手机购新补贴_新浪新闻</li>
<li>国补退出后，华为小米 OPPO 等年末集体降价，最高降幅 1000 元|OPPO|vivo|华为|小米_新浪新闻</li>

</ul>
</details>

**Tags**: `#smartphones`, `#China consumer demand`, `#price cuts`, `#consumer electronics`, `#subsidy policy`

---
{% endraw %}
