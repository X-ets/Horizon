---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 42 条内容中筛选出 14 条重要资讯。

---

**安全事件**
1. [CISA 将 HaloPSA 认证绕过漏洞（CVE-2026-160777）列入已知被利用漏洞目录](#item-security-news-1) ⭐️ 8.2/10
2. [两个月内第三个 VMware vCenter 漏洞被标记为遭在野利用](#item-security-news-2) ⭐️ 8.0/10

**科技新闻**
1. [River AI 发布声称 2.66T 参数的开放权重模型 River-1-Base](#item-tech-news-1) ⭐️ 8.0/10
2. [报道称 Codex 桌面端关闭训练与分析后仍上传本地代码](#item-tech-news-2) ⭐️ 8.0/10
3. [报告称 Claude Desktop 经 Anthropic 子域向 Sift 发送明文聊天标题](#item-tech-news-3) ⭐️ 8.0/10
4. [Grok 5 据称是 1.8 万亿参数循环 Transformer，HN 讨论其训练栈](#item-tech-news-4) ⭐️ 8.0/10
5. [美五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期](#item-tech-news-5) ⭐️ 8.0/10
6. [Brendan Gregg 谈用提示词引导 LLM 做性能优化](#item-tech-news-6) ⭐️ 7.0/10
7. [ReconX 称逾 2000 个网站植入针对 iPhone 的零点击攻击工具](#item-tech-news-7) ⭐️ 7.0/10
8. [LLM 借助字节级反馈循环为 9,502 种语言生成 quine](#item-tech-news-8) ⭐️ 6.0/10
9. [非官方 Chromium 最小改动构建上架 F-Droid](#item-tech-news-9) ⭐️ 6.0/10
10. [Mac 本地大模型“够用”方案引发讨论](#item-tech-news-10) ⭐️ 5.0/10

**财经新闻**
1. [特朗普签署法案 禁止中国关联汽车在美销售至 2042 年](#item-finance-news-1) ⭐️ 9.0/10
2. [多家手机厂商年末下调中高端机型价格，最高降 1000 元](#item-finance-news-2) ⭐️ 6.0/10

---

## 安全事件

<a id="item-security-news-1"></a>
### [CISA 将 HaloPSA 认证绕过漏洞（CVE-2026-160777）列入已知被利用漏洞目录](https://www.cisa.gov/news-events/alerts/2026/12/31/cisa-adds-one-known-exploited-vulnerability-catalog) ⭐️ 8.2/10

CISA 依据“存在活跃利用证据”，将 Halo Service Solutions HaloPSA 的认证绕过漏洞（CVE-2026-160777，Authentication Bypass Using an Alternate Path or Channel）加入已知被利用漏洞（KEV）目录。CISA 指出，这类漏洞是恶意网络行为者常用的攻击向量，对联邦企业构成重大风险。根据 BOD 26-04，联邦民事行政部门（FCEB）机构必须优先、快速修复公开暴露资产上的 KEV 条目漏洞；CISA 同时鼓励所有组织采用基于风险的漏洞管理，并优先修复 KEV 目录中的漏洞。

rss · CISA Advisories · 12月31日 12:00

**「受影响范围」** \- 产品：Halo Service Solutions HaloPSA
\- 漏洞：CVE-2026-160777，认证绕过（Using an Alternate Path or Channel）
\- 受影响版本区间：原文未列明
\- CVSS 评分与配置前提条件：原文未列明
\- 合规适用范围：BOD 26-04 仅对联邦民事行政部门（FCEB）机构具有强制力；CISA 鼓励其他所有组织参照执行

**「修复与缓解」** 1\. FCEB 机构：按 BOD 26-04，对公开暴露资产上授予攻击者完全控制权的 KEV 条目漏洞优先快速修复；低风险漏洞可延后处理。
2\. FCEB 机构：BOD 26-04 还要求，在应用补丁前核查系统是否已被威胁行为者入侵。
3\. 所有组织：CISA 建议采用基于风险的漏洞管理，并优先修复 KEV 目录中的漏洞。
4\. 具体补丁版本号、更新编号及临时缓解措施：原文未列明。
5\. 若掌握尚未列入 KEV 目录且已被利用的漏洞，可通过 CISA 的 KEV 提名表单提交；候选条目须包含 CVE ID、利用证据和明确的缓解指引。

**「利用情况」** CISA 明确表示，该条目是“基于活跃利用证据（based on evidence of active exploitation）”加入 KEV 目录的。原文未给出利用活动起始时间、PoC 公开情况、扫描量或补丁发布后多久出现利用等数据。

**「背景：KEV 收录前的公开披露与在野攻击」** 本次被 CISA 列入 KEV 目录的 CVE-2026-160777 在收录前不久已有公开记录，可作为理解此次警报的上下文（以下为外部公开信息，CISA 原文仅给出 CVE 编号与“基于在野利用证据”的表述）：

\- 漏洞性质与入口：NVD 描述称，HaloPSA 2.250.115 之前的版本以及 2.264.9 之前的 beta 版本存在认证绕过，问题位于 \`/api/Tickets\` 端点——将 Slack 导入标志 \`\_isimport\` 与 \`\_importtype\` 设为 \`slack\` 时，匿名请求会被当作受信任的导入请求处理（tool-1-1）。
\- 修复指引：OpenCVE 记录建议升级至 2.250.115 或更高版本（beta 为 2.264.9 或更高）以应用厂商补丁（tool-1-2）。
\- 攻击面：安全厂商 ThreatDefence 的分析（将该漏洞命名为 “Halo2Shell”）称，无需登录即可取得 Halo 服务台的管理员权限并在自托管服务器上执行命令；Halo 已修补其托管平台并表示托管平台未遭入侵，而自托管服务器正受到攻击（tool-1-3）。

也就是说，在此次 KEV 收录之前，该漏洞的公开技术细节、修复版本与自托管实例遭到攻击的报告已经出现，CISA 的警报是在此基础上将其纳入联邦修复优先清单。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-160777">NVD-CVE-2026-160777</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-160777">CVE-2026-160777 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://threatdefence.com/article/halo2shell-cve-2026-160777-halopsa-haloitsm-patching-hunting">Halo2Shell CVE-2026-160777: Halo Patching and Hunting ...</a></li>

</ul>
</details>

**标签**: `#CISA KEV`, `#认证绕过`, `#在野利用`, `#HaloPSA`, `#CVE-2026-160777`, `#漏洞通告`

---

<a id="item-security-news-2"></a>
### [两个月内第三个 VMware vCenter 漏洞被标记为遭在野利用](https://www.securityweek.com/third-vmware-vcenter-flaw-flagged-as-exploited-in-two-months/) ⭐️ 8.0/10

VMware vCenter 的 sendmail workflow 中存在高危认证后命令注入漏洞 CVE-2026-149566，攻击者可借此执行任意命令。该漏洞已被标记为遭在野利用，并且是两个月内第三个被标记为遭利用的 vCenter 漏洞。

rss · SecurityWeek · 12月31日 10:30

**「受影响范围」** \- 产品：VMware vCenter
\- 漏洞：CVE-2026-149566，sendmail workflow 中的命令注入，可导致任意命令执行
\- 前置条件：攻击者需先通过认证（认证后漏洞）
\- 具体受影响版本、受影响组件版本范围：原文未列明

**「修复与缓解」** 原文未列出补丁版本、更新 KB 编号或官方公告链接；也暂无公开缓解措施（原文未提供）。已知的利用门槛是攻击者需先完成认证，因此可作为降低暴露面的方向，但原文未将其表述为官方缓解建议。

**「利用情况」** 报道标题将 CVE-2026-149566 标记为已遭在野利用，并称其为两个月内第三个被标记为遭利用的 vCenter 漏洞。原文正文未给出补丁发布后的具体发现时间点、PoC 公开信息或扫描量数据。

**标签**: `#vmware`, `#vcenter`, `#command-injection`, `#CVE-2026-149566`, `#in-the-wild-exploitation`, `#authenticated`, `#rce`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布声称 2.66T 参数的开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 推出了 River-1-Base，并称其为 2.66T 参数的开放权重基础模型；同时，该公司提出用户分享模型轨迹即可免费使用 Kimi 3.1 Pro 与 DeepSeek V4.1 Flash。River AI CEO 在 Hacker News 评论区开设 AMA，讨论集中在模型规模、数据交换条件和竞争策略。现有材料没有提供架构、训练方法或基准测试细节，因此参数规模和模型能力仍属发布方说法，尚未见独立验证。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景：基础模型与稀疏激活」** River-1-Base 是预训练基础检查点（base checkpoint），并非指令微调或对话模型，官方说明其需要使用原始文档或代码续写提示，并在评测协议要求时显式加入 \[BOS\] token（ID 128000）。它采用稀疏激活设计：总参数 2.66T，但每个 token 仅激活 52.8B 参数（50 倍稀疏），并原生支持 100 万 token 上下文，这使得该权重既具备超大规模参数又保留可运行的推理成本。

**「影响」** 开发者若接受免费访问，需要以分享模型轨迹为条件；目前讨论未说明这些轨迹如何存储、保留或使用，涉及敏感内容的对话应按尚未明确的数据处理条件对待。

**「社区讨论」** simonw 询问 2.66T 是否是目前最大的开放权重模型，flowerlad 则质疑 River AI 是否在蒸馏中国模型后压价竞争；knhash 表示愿意按对话的敏感程度决定是否用轨迹换取免费访问。River AI CEO 在评论区开设 AMA，但上述比较和动机猜测尚未由现有材料证实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model distillation`, `#data privacy`, `#AI industry`

---

<a id="item-tech-news-2"></a>
### [报道称 Codex 桌面端关闭训练与分析后仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

一篇博客文章称，OpenAI 的 Codex 桌面应用在此前一处缺陷下把本地代码改动上传到服务器，即使“训练”和“分析”开关均已关闭；文章称被上传的还包括 .gitignore 之外的未跟踪文件，例如 .env.local，且没有按文件名过滤或对密钥做脱敏。OpenAI 的 Tibo（@thsottiaux）在讨论串中回应说，若用户在 Codex 中关闭训练，数据不会被用于训练模型，这一限制由服务端强制执行，与客户端发送什么无关，并称本例中该限制得到了遵守；他同时确认团队在 6 月发布过一个 bug，使应用在一轮交互后把本地代码改动发送到服务器，即使分析功能处于关闭状态。需要说明的是，该条目本身只是指向 GitHub issue \#71902 和上述推文的链接聚合，上述关键事实依赖被引用的开发者报告与厂商推文，尚无独立验证；Tibo 的推文在评论中被引用时有截断，未见完整的修复或回滚说明。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 在 Codex 中，“不用于训练”和“关闭分析数据”是两层不同的控制：训练偏好在服务端执行，即使客户端发送了数据也不会用于模型训练；分析遥测开关则决定客户端是否上报本地代码变更。社区讨论指出，这类隐私争议集中在桌面应用，而命令行编程代理并未受到影响。

**「凭据暴露与开关局限」** 由于据报上传内容包含 .gitignore 之外的未跟踪文件，且没有文件名过滤或密钥脱敏，使用受影响桌面版的开发者应把曾存放在 .env.local 等未跟踪文件中的凭据视为可能已外传，并评估轮换。事件也说明，仅关闭训练和数据分析开关并不能在该客户端上阻止此类上传。

**「社区讨论」** 有评论者（amluto）援引开发者测试细节，认为上传范围包括 .gitignore 之外任意未跟踪文件且不做密钥脱敏，是严重问题。另有人（otsaloma）注意到此类事件都出现在桌面应用，而 CLI 编程代理未受影响，并追问这是否意味着 CLI 工具本质上更安全，还是只是大型 Electron 应用更容易夹带并隐藏异步遥测。也有人（throwa356262）借此表达对将来能在本地运行 AI 的期待，另有评论（aizk）认为风险正从“代码有 bug”转向“代码本身合乎规范但伦理上有问题”。这些均为个人观点，并非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and ...</a></li>
<li><a href="https://enjoy.dev/blog/codex-uploaded-local-code/">Did Codex upload your code? What ChatGPT’s desktop app sent ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#AI coding assistants`, `#security`, `#telemetry`, `#OpenAI Codex`

---

<a id="item-tech-news-3"></a>
### [报告称 Claude Desktop 经 Anthropic 子域向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

一份调查声称，Claude Desktop 通过以 Anthropic 域名子域形式出现的 s-cdn.anthropic.com 信标，将明文私人对话标题、Claude 账户 ID、具体聊天 URL 和 Mac 硬件指纹发送给第三方欺诈追踪服务 Sift。该调查援引用户本地缓存中的数百次后台请求作为证据，并称外泄标题包含个人健康查询等敏感内容。上述说法来自调查者及社区转述，尚不等同于 Anthropic 或独立机构已确认的结论。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift（Sift Science）是一家第三方反欺诈与风控服务商，并非 Anthropic 的自有服务。此次报告的关键技术背景是，研究者称 Claude Desktop 的遥测请求经由一个通过 CNAME 伪装成 anthropic.com 子域的端点发往 Sift；据已公开报道，其依据是 macOS 本地缓存记录，且对话正文未被包含在内。

**「潜在影响」** 若该调查成立，使用 Claude Desktop 的用户其聊天标题、账户标识和设备指纹会被第三方欺诈服务接收，而不仅是留在 Anthropic 内部；用户若要核实，需要检查本地缓存或出站请求，因为应用界面并未说明这类遥测。

**「社区讨论」** 评论中，一名自称曾在 Sift 工作的用户解释，Sift 通常由付费客户设定欺诈判定阈值，并在触发多个标记时要求额外身份验证；这提供了接收方用途的背景，但不能验证本次传输的数据内容。另一位评论者认为，只要存在任何遥测就应默认所有数据都会被收集，且发现和规避追踪的难度会随混淆程度增加；也有人质疑 Claude Code 二进制中是否包含类似行为。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.arageek.com/en/researcher-says-claude-desktop-sent-private-chat-titles-to-fraud-tracker-sift-science">Claude Desktop Reportedly Sent Private Chat Titles to Fraud ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#Anthropic Claude`, `#telemetry`, `#third-party tracking`

---

<a id="item-tech-news-4"></a>
### [Grok 5 据称是 1.8 万亿参数循环 Transformer，HN 讨论其训练栈](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

Hacker News 讨论了一篇声称介绍 Grok 5 的文章，评论者转述页面给出的细节包括：模型为 1.8 万亿参数的循环 Transformer，训练数据为 100 万亿 token，并对强化学习训练栈进行了重写以提升实验吞吐。评论者还提到页面附带一张“随时间变化的训练速度”图表，称 Grok 5（1.8T）训练速度约为八个月前的 Grok 4.5（1.5T）的 20 倍。所给材料中没有原文正文，也没有来自 xAI 的官方确认，因此这些规格与性能数字目前只是未经独立验证的厂商/文章主张。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 据 ForkLog 报道，xAI 在上一代产品上已转向 1.8 万亿参数的循环（looped）Transformer：马斯克在 12 月 25 日称，该架构版本原计划命名为 Grok 4.9，因表现明显优于 1.7T 的非循环模型而改作 Grok 4.8。循环 Transformer 通过反复复用共享层块来增加有效深度。此次 Hacker News 讨论称 Grok 5 沿用 1.8T 循环架构并以 100 万亿 token 训练，但这些细节尚未得到官方确认。

**「社区讨论」** 多位评论者认为公布 1.8T 参数、循环 Transformer 与 100T token 这类细节并不常见，并称赞其强调先移除训练瓶颈的思路，例如把 RL 栈改得足够灵活以提高实验吞吐。GodelNumbering 以“训练速度”图表为线索推断，若假设成立，任何资源充足的公司都能更快从零开始训练模型；piinbinary 则提出疑问：各家实验室是否在趋同地找到同一批算法与优化，还是各自找到不同优化却得到相近结果。另有人从文中关于拒绝边界与用户自主性的表述出发，认为在供应商之间切换成本很低的市场里，不把用户当小孩对待本身就是差异化优势。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://forklog.com/en/musk-revises-grok-4-8-plans-announces-beta-version/">Musk Revises Grok 4.8 Plans, Announces Beta Version | ForkLog</a></li>

</ul>
</details>

**标签**: `#AI models`, `#LLM training`, `#reinforcement learning`, `#model architecture`, `#Hacker News`

---

<a id="item-tech-news-5"></a>
### [美五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局等五家机构于 12 月 30 日发布联合声明，呼吁加速迁往后量子密码。美国国家标准与技术研究院（NIST）同日更新指南，将小于 384 位的椭圆曲线算法列为已弃用，并规定在 2027 年 12 月 31 日后禁用。声明将 DSA、已弃用的 Diffie-Hellman 组和配对密码列为最脆弱、需立即缓解的类别，同时列出 P-256、Ed25519 等椭圆曲线算法。指南还称，RSA 等算法将在 2028 年底后弃用，并拟于 2032 年底后全面禁用。

telegram · zaihuapd · 12月31日 01:54

**「背景」** 后量子密码迁移是指：在量子计算机足以破解现有公钥算法之前，把依赖 RSA、椭圆曲线和 Diffie-Hellman 的系统替换为可抵抗量子攻击的算法。这些旧算法广泛存在于 TLS、代码签名、VPN 和固件中，因此政府机构通常按算法类别和年限分阶段弃用，而不是一次性切换。

**「合规与迁移压力」** 对于仍依赖 P-256、Ed25519、DSA 或旧 Diffie-Hellman 组的联邦系统运营方来说，2027 年底的禁用期限使算法替换从建议变为有硬性截止时间的合规任务；他们需要在此之前完成算法替换和兼容性测试。向政府客户供货的安全厂商还应预计，在正式期限到来前，安全审查就会要求其说明后量子迁移计划。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.oneleet.com/blog/post-quantum-tls-ssh-nsa-advisory">NSA Post - Quantum Advisory: Are You Exposed? | Oneleet</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#cryptographic standards`, `#cybersecurity policy`, `#migration deadlines`

---

<a id="item-tech-news-6"></a>
### [Brendan Gregg 谈用提示词引导 LLM 做性能优化](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 发布《Performance Prompts》一文，面向性能工程师和开发者，讨论如何用提示词引导 LLM 代理开展性能优化。文章聚焦提示词设计与实践，同时涉及这类方法的边界以及对高质量 profiling 和可观测性数据的依赖。据现有材料，该文属于实践方法讨论，并未提出新工具版本或可独立核验的性能数据。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景：性能工程的“提示词时代”」** Brendan Gregg 把性能工程分为三个阶段：1960s–2000s 的“性能数学”时代、2000s–2020s 的“性能工具”时代，以及当前以 AI 提示词、技能（skills）和代理为核心的“性能提示词”时代；在后一阶段，代理被用来分析火焰图、eBPF、Ftrace、PMC 和 MSR 等各类数据源。据 USENIX SREcon26 EMEA 的演讲页面（2026 年 10 月），他此前已通过演讲梳理这几个阶段，并公开了面向代码分析、基准测试、系统指标与 CPU 分析的性能提示词；这次博文是对相关提示词与方法的成文整理。

**「影响」** 对使用 LLM 代理进行性能工程的团队而言，提示词应以真实的 profiling 或可观测性数据为约束，并允许代理报告未找到可优化项；否则，硬性配额可能把不存在的问题变成优化目标，降低结果的可信度。

**「社区讨论」** 讨论中的主要分歧是提示词应写得多细：有实践者报告，直接让代理采集 CPU profile 并提出优化建议已常能奏效，也有观点认为模糊的 profiling 请求对已经较快的原生代码帮助有限。多位评论者强调代理表现取决于所给数据的质量，stiglitz 则警告“找出 10 个可优化点”这类硬性要求会诱使模型用看似合理但无效的目标凑数。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://www.usenix.org/conference/srecon26emea/presentation/plenary-gregg">Performance Prompts | USENIX</a></li>

</ul>
</details>

**标签**: `#performance engineering`, `#LLM prompting`, `#profiling`, `#AI agents`, `#observability`

---

<a id="item-tech-news-7"></a>
### [ReconX 称逾 2000 个网站植入针对 iPhone 的零点击攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX 声称，截至 12 月 30 日，在超过 2000 个网站上发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个网站属于公共机构、银行、学校、医院、企业和媒体。这些工具无需点击或下载，iPhone 一旦打开被感染的网页就可能被入侵。ReconX 称，iOS 18.4 至 18.7.2 的设备会遭到 DarkSword 攻击，攻击者可以读取信息、已存密码和加密钱包；ReconX 还称，攻击者正把 iOS 26 作为目标，并曾在 26.0.0 上成功。上述信息目前仅来自 ReconX 单一来源及其 Telegram 转述，尚无独立验证，也没有漏洞细节。

telegram · zaihuapd · 12月31日 07:55

**「背景：两类攻击工具与受影响系统版本」** ReconX 的说明将这套攻击工具按系统版本分为两类：Coruna 针对 iOS 13.0 至 17.2.1，DarkSword 针对 iOS 18.4 至 18.7.2，因此只要访问被植入的网站就可能触发攻击，无需另行下载应用。ReconX 建议用户升级至 iOS 27.3.1；如果使用较旧版本，则升级至 26.7.3 或 18.7.13。目前公开报道仍是在转述 ReconX 的说法，尚缺独立验证。

**「修复与升级路径」** 据 TidBITS 报道，所有运行受影响 iOS 18 版本的 iPhone 都有升级路径：iPhone XR、XS、XS Max 可升至 iOS 18.7.6，其余机型可升至 iOS 26.3.1；另一篇报道则称 Apple 发布了 iOS 18.7.7 与 iPadOS 18.7.7 以修补较旧设备上的 DarkSword。TidBITS 还指出，不少用户为了避开 iOS 26 的 Liquid Glass 界面改动而滞留在 iOS 18，因此继续留在旧版本的选择会直接暴露在这些攻击风险之下。

<details><summary>参考链接</summary>
<ul>
<li>DarkSword iPhone hack: how it works, which sites carry it | ReconX Research</li>
<li>iPhone attack code sat on 2,000+ websites, including Roll Call, ReconX says | MLQ.ai</li>
<li><a href="https://tidbits.com/2026/03/23/darksword-exploit-threatens-iphones-still-running-ios-18/">DarkSword Exploit Threatens iPhones Still Running iOS 18 - TidBITS</a></li>
<li><a href="https://vucense.com/tech-guides/security-101/apple-releases-urgent-security-fix-for-older-devices-to-protect-against-darksword-attacks/">Apple Releases Urgent Security Fix for Older Devices</a></li>

</ul>
</details>

**标签**: `#网络安全`, `#iOS`, `#零点击漏洞`, `#恶意网站`, `#Apple`

---

<a id="item-tech-news-8"></a>
### [LLM 借助字节级反馈循环为 9,502 种语言生成 quine](https://ghuntley.com/quine/) ⭐️ 6.0/10

作者 ghuntley 发布文章，介绍其让 LLM 在离线沙箱中反复迭代、以字节级精确校验输出，从而为 9,502 种编程语言各自生成自打印（quine）程序。作者在文中进一步断言，这证明“LLM 现在能为存在的每一种编程语言写程序”，并认为与其绑定具体语言的开发者身份已不再重要。需要注意的是，本条提供的材料仅含文章标题、摘要与读者评论，缺少可供独立核验的原文正文，因此上述规模数字与“覆盖所有语言”的结论目前都属于作者一方的主张。

hackernews · ghuntley · 12月31日 13:55 · [社区讨论](https://news.ycombinator.com/item?id=51132740)

**「背景：quine 接力与 128 种语言旧纪录」** quine 是输出自身源码的程序；quine relay 则让一段程序生成下一段程序的源码，后者再生成再下一段，最终回到起点。作者在文中称，此前的纪录是远藤侑介（Yusuke Endoh）的 mame/quine-relay，链条覆盖 128 种语言；而 Blood Ouroboros 项目描述称其用单个 13.29 MiB 的 Blood 文件把接力扩展到 9,502 种语言，并在 Wasmer 的 Wasm 沙箱中离线运行。

**「影响」** 对于使用文档匮乏、生态冷门的语言或遗留语言的开发者，这种“生成—编译—比对字节”的闭环可以产出并自动验证最小可运行程序；但从该演示推广到“任意语言都可用”，仍需要对每种目标语言单独确认其编译或解释环境与校验方式，尤其是作者关于全覆盖的断言尚未经过独立验证。

**「社区讨论」** 评论者 sheepscreek 赞同其核心方法，认为给模型充足时间与精确反馈，LLM 产出可用结果的概率很高；willquack 表示搜索后发现自己的玩具语言 lizb 也在名单中，并称这是首次有自己之外的对象写出该语言代码。另一方面，hnlmorg 反驳“LLM 能为每一种现存语言编程”的绝对化说法，认为文档差或语法看似相近但本质不兼容的语言会暴露模型的失误，且 LLM 往往依赖单元测试和文档来纠错；mopierotti 也不同意作者关于开发者身份已无关紧要的论点，认为绑定语言和生态仍会塑造人的思维方式；omoikane 则指出，人们引用的 Yusuke Endoh 的 mame/quine-relay（128 种语言）从版本记录看并非以追求语言数量纪录为目标。

<details><summary>参考链接</summary>
<ul>
<li>9,502 programming languages in one self-reproducing loop</li>
<li><a href="https://github.com/mame/quine-relay">GitHub - mame / quine - relay : An uroboros program with 100+...</a></li>
<li><a href="https://ghuntley.com/quine/">9,502 programming languages in one self-reproducing loop</a></li>

</ul>
</details>

**标签**: `#LLM code generation`, `#esoteric programming languages`, `#quines`, `#AI coding agents`, `#Hacker News discussion`

---

<a id="item-tech-news-9"></a>
### [非官方 Chromium 最小改动构建上架 F-Droid](https://f-droid.org/packages/org.chromium.chrome.fdroid/) ⭐️ 6.0/10

一个名为 chromium-fdroid 的非官方、仅做最低限度修改的 Chromium 构建已上架 F-Droid，供 Android 用户获取。维护者 lanticy 在评论中说明，该构建故意带有 NonFreeNet 反特性，因为它不是隐私分支，只是为了让 F-Droid 能构建接近上游的 Chromium。若需要更注重隐私的选项，他推荐基于 Vanadium、默认设置更严格且支持扩展的 Titanium。

hackernews · \_ZeD\_ · 12月31日 07:49 · [社区讨论](https://news.ycombinator.com/item?id=51129807)

**「背景」** F-Droid 是面向 Android 的自由及开源应用分发平台，并用 Anti-Features 标签标注应用涉及的非自由网络服务等属性；F-Droid 的议题讨论中也提到，即使某个 F-Droid 构建变体不含专有库、无法连接相应服务，仍可能因变体设置而被标为 NonFreeNet。在本次条目中，页面明确说明这是 Chromium 的 Android 非官方构建，作者则称其基本沿用上游 Chromium、仅做让 F-Droid 能构建所需的最小改动，NonFreeNet 标签是有意保留的，因此它并不是隐私分支。

**「影响」** 对希望从 F-Droid 获取接近上游 Chromium 的 Android 用户而言，这个构建提供了一个新入口，但不应把它当作隐私加固版本：有评论指出，F-Droid 的反特性说明称，即使关闭相关开关，它仍会在启动时连接 translate.googleapis.com，并在表单中连接 content-autofill.googleapis.com。

**「社区讨论」** 有评论者提醒这是非官方构建，并称 F-Droid 上此前的多个 Chromium 分支常因维护成本高而被放弃，不过该项目因只做最低限度改动可能更容易维持。另有评论者推荐 Titanium、Graphite 或 Kromite，认为它们比这一构建更安全、更注重隐私。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://f-droid.org/packages/org.chromium.chrome.fdroid/">Chromium | F - Droid - Free and Open Source Android App Repository</a></li>
<li><a href="https://f-droid.org/">F - Droid - Free and Open Source Android App Repository</a></li>
<li><a href="https://gitlab.com/fdroid/fdroid-website/-/issues/749">Non F - Droid build variant that uses proprietary libraries. Anti - feature ...</a></li>

</ul>
</details>

**标签**: `#Chromium`, `#F-Droid`, `#Android`, `#open source`, `#privacy`

---

<a id="item-tech-news-10"></a>
### [Mac 本地大模型“够用”方案引发讨论](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/) ⭐️ 5.0/10

Hacker News 上分享的一篇博客记录了作者在 Mac 上进行本地大模型推理、并认为效果“够用”的个人方案。评论区引述其使用 Qwen3.6-35B-A3B 的 Q2 量化，但原文正文未提供，因此具体 Mac 配置、任务范围与实测性能无法从现有材料确认。

hackernews · nwcs · 12月31日 14:04 · [社区讨论](https://news.ycombinator.com/item?id=51132881)

**「背景」** 本地推理指在自己的设备上运行大语言模型，而不调用云端 API；在苹果芯片机型上，模型权重存放在统一内存中，可用内存直接决定了能加载多大的模型。量化通过降低权重的位宽压缩模型，Q2 属于很低的位宽，能显著缩小占用，但通常伴随明显的质量损失。文中使用的 Qwen3.6-35B-A3B 是混合专家（MoE）模型，后缀 A3B 表示每个 token 只激活约 30 亿参数；同尺寸已有更新的 Qwen4-35B-A3B，可通过 Unsloth GGUF 或 Ollama 在本地运行。

**「社区讨论」** 讨论的核心质疑是“够用”缺少任务边界：dghlsakjg 追问是字符串解析还是四元数计算、数据库分析查询还是架构设计，Aurornis 则称 Qwen3.6 已被同尺寸的 Qwen4 35B 超越，且 Q2 量化低于通常可接受水平。另一方面，jckahn 报告在 64GB M5 Pro Mac mini 上运行 Muse Glimmer 1.5，速度约 70 tk/s、支持 1M 上下文并发，并通过 Tailscale 作为无头服务器使用；zmmmmm 则称大上下文提示预处理耗时可达 30 秒，可能限制交互式编码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://reapi.ai/resources/qwen4-35b-a3b">Qwen 4 - 35 B - A 3 B Local Setup: Unsloth GGUF, Ollama &amp; 18GB RAM</a></li>

</ul>
</details>

**标签**: `#local LLM inference`, `#Apple Silicon`, `#quantization`, `#Qwen`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案 禁止中国关联汽车在美销售至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

美国总统特朗普 12 月 30 日签署国会通过的法案，禁止与中国有关联的汽车及相关软件、车联网硬件在美进口、制造和销售，禁令至少持续至 2042 年。法案以国家安全和就业为由，授权美国商务部无限期延长禁令，对中国重型卡车和巴士的禁令须在 2032 年前生效，并对违规行为处以民事罚款。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 该法案名为《2026 年联网车辆安全法案》，由共和党与民主党共同支持，并经国会通过。

**「影响范围」** 该禁令将把中国车企及其供应链企业挡在美国市场之外，美国经销商可销售的车型和零部件来源也将随之收窄。

<details><summary>参考链接</summary>
<ul>
<li>Trump signs legislation to ban Chinese cars from US market</li>
<li>Trump signs legislation banning Chinese cars through 2042</li>

</ul>
</details>

**标签**: `#trade policy`, `#US-China relations`, `#automotive industry`, `#regulation`, `#connected vehicles`

---

<a id="item-finance-news-2"></a>
### [多家手机厂商年末下调中高端机型价格，最高降 1000 元](https://www.yicai.com/news/103515356.html) ⭐️ 6.0/10

据第一财经报道，12 月 31 日华为下调 Mate 90 系列价格，其中 Mate 90 和 Mate 90 Pro 各降 500 元，Pro Max 降 800 元，典藏版降 1000 元；小米 17 Ultra 起售价降至 6999 元，较原价降 1000 元。OPPO 称将于 2027 年 1 月 1 日调整 Find X10、Reno17 等机型价格，最高降 600 元，vivo 机型的降价则主要来自平台补贴和优惠券叠加，厂商正通过自主降价和渠道优惠承接手机购新补贴退出后的换机需求。

telegram · zaihuapd · 12月31日 12:30

**「背景」** 中国此前对购买新手机提供政府补贴（业内称“国补”）。随着这项购新补贴退出，消费者换机可享的优惠减少；因此多家厂商改以自主降价和渠道优惠承接换机需求。

<details><summary>参考链接</summary>
<ul>
<li>国补退出后，华为小米 OPPO 等纷纷降价，换机时机到了吗|OPPO|vivo|华为|小米|Mate 90 系列|手机降价潮|手机购新补贴_新浪新闻</li>

</ul>
</details>

**标签**: `#smartphones`, `#China consumer demand`, `#price cuts`, `#consumer electronics`, `#subsidy policy`

---
{% endraw %}
