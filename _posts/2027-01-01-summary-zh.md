---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

{% raw %}
> 从 24 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [unkernel：将真实 Linux 内核编译为 WebAssembly](#item-tech-news-1) ⭐️ 8.0/10
2. [微软 TRELLIS.3 亮相，权重尚未提供](#item-tech-news-2) ⭐️ 7.0/10
3. [ChatGPT 桌面版被指关闭隐私开关仍上传代码](#item-tech-news-3) ⭐️ 7.0/10
4. [Travis CI 在线平台将于 2027 年 6 月 30 日后关闭](#item-tech-news-4) ⭐️ 6.0/10
5. [LessWrong 帖称较新 Claude 更愿实现用户追踪](#item-tech-news-5) ⭐️ 6.0/10
6. [软件业的瓶颈或在需求，而非 AI 带来的供给](#item-tech-news-6) ⭐️ 6.0/10
7. [AI 时代 Show HN 的挫败感](#item-tech-news-7) ⭐️ 6.0/10
8. [Grok 5 与 River-1-Base 同日发布](#item-tech-news-8) ⭐️ 6.0/10
9. [Anthropic 承认误向 Sift 共享聊天标题与位置数据](#item-tech-news-9) ⭐️ 6.0/10
10. [华为 Atlas 650E 单卡解码吞吐突破 5000 tokens/s](#item-tech-news-10) ⭐️ 6.0/10
11. [特斯拉首次演示第三代 Optimus：自主踢球、协作抬三人座沙发](#item-tech-news-11) ⭐️ 6.0/10

**科技博客**
1. [用《道德迷宫》解读大厂组织动力学](#item-tech-blog-1) ⭐️ 6.0/10

**财经新闻**
1. [OpenAI 三季度运营亏损 135 亿美元，仍计划 2027 年上半年上市](#item-finance-news-1) ⭐️ 8.0/10
2. [比亚迪 2026 年销量超 460 万辆，海外首破 180 万辆](#item-finance-news-2) ⭐️ 7.0/10
3. [国家电影局：2026 年电影票房 341.1 亿元，平均票价 39.25 元创 2021 年以来最低](#item-finance-news-3) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [unkernel：将真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

由 Nitro、H3 和 UnJS 的创建者兼维护者 Pooya Parsa 发起的开源项目 unkernel，将真实的 Linux 内核编译为 WebAssembly，并由运行在原生 WASM 中的内核直接处理系统调用，被描述为比 v86 等整机模拟方案更小、更快。该项目于 11 月发布，已吸引大量开发活动；Simon Willison 表示它在浏览器中运行良好，并看好其作为服务端代码沙箱的潜力。配套的 unkernel-rs 提供 Rust 和 Python 包，以 Wasmtime 作为 WebAssembly 引擎运行 Linux 7.x 微型虚拟机，用 uv 一行命令即可得到类似 \`Linux unkernel 7.3.4+ ... aarch64\` 的输出。Steve Faulkner 的 computerplease 也已使用 unkernel，在 Cloudflare Durable Objects 内运行成本极低的完整 Linux 机器；不过现有介绍未提供独立基准测试或安全评估。

rss · Simon Willison · 12月31日 23:47

**「背景」** 在 WebAssembly 中运行 Linux 的传统做法是借助 v86 这类项目模拟整台计算机，而 unkernel 则将 Linux 内核本身编译为 WebAssembly，由以原生 WASM 运行的内核直接处理系统调用，从而省去整机模拟的开销。据作者 Simon Willison 介绍，该项目由 UnJS、Nitro、H3 的创建者 Pooya Parsa 于 11 月发布；其配套的 unkernel-rs 提供 Rust 与 Python 包，并以 Wasmtime 作为 WebAssembly 引擎来运行 Linux 7.x 微型虚拟机。

**「对轻量沙箱部署的影响」** 对于需要在服务端或浏览器中隔离运行 Linux 代码的开发者，unkernel 可替代完整的机器仿真，并已通过基于 Wasmtime 的 unkernel-rs 提供 Rust/Python 调用路径；但现有 Cloudflare Durable Objects 集成示例仍需配合 kwemu 模拟 aarch64，因此部署前应确认目标架构与运行环境的兼容性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://computerplease.dev/">Computer , please . — computerplease .dev</a></li>
<li><a href="https://github.com/jauntsh/awesome-unkernel">GitHub - jauntsh/awesome- unkernel : Curated list of tools, SDKs...</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux`, `#sandboxing`, `#open source`, `#systems`

---

<a id="item-tech-news-2"></a>
### [微软 TRELLIS.3 亮相，权重尚未提供](https://microsoft.github.io/TRELLIS.3/) ⭐️ 7.0/10

微软公布了 3D 资产生成模型 TRELLIS.3，这是 TRELLIS 系列的新一代版本，面向需要生成三维资产的开发者和创作者。目前没有可供下载的模型权重，现有材料也缺少具体技术细节，因此尚无法验证其实际能力，或确认它与 TRELLIS 2 有何差异。相关讨论在 Hacker News 获得 607 分和 201 条评论，但热度本身不能证明模型表现。

hackernews · lasajar · 1月1日 17:06 · [社区讨论](https://news.ycombinator.com/item?id=51148915)

**「背景」** TRELLIS 是微软的 3D 资产生成项目，其项目页介绍该方法以结构化 3D 潜变量为核心，可根据文本或图像条件生成 3D 内容，并支持灵活的输出格式与局部编辑。针对此次 TRELLIS.3，其 GitHub 仓库说明预训练权重发布需经审批，configs/shape.json 仅描述网络结构而非检查点，示例运行还需要单独的检查点目录。

**「对开发者的影响」** 对希望立即采用 TRELLIS.3 的开发者来说，目前没有可下载权重，实际评估仍只能参照 TRELLIS 2 的生产流程；而现有 TRELLIS 2 评估与开发者反馈均显示，生成资产常需额外的拓扑、减面或绑定后处理才能用于游戏或打印，因此团队应预留验收与后处理环节，而不应期待开箱即用的生产级资产。

**「社区讨论」** 有开发者报告，自己已把 TRELLIS 2 用于游戏皮肤生成流程：图像经 TRELLIS 2 转成模型，再生成多段动画视频并做骨骼映射，同时指出 TRELLIS.3 目前没有权重。另一位有游戏开发经验的评论者则认为，这类 3D 生成模型若没有配套工作流，输出往往不够“游戏就绪”，常见问题是细节偏差或面数过高。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/microsoft/TRELLIS.3">GitHub - microsoft / TRELLIS . 3 · GitHub</a></li>
<li><a href="https://microsoft.github.io/TRELLIS/">TRELLIS : Structured 3 D Latents for Scalable and Versatile...</a></li>
<li><a href="https://trellis2.com/blog/trellis2-game-changer">TRELLIS 2 Capabilities, Limits, and Production Evaluation</a></li>

</ul>
</details>

**标签**: `#3D generation`, `#generative AI`, `#Microsoft`, `#open source models`, `#Hacker News`

---

<a id="item-tech-news-3"></a>
### [ChatGPT 桌面版被指关闭隐私开关仍上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

Mooth 12 月 31 日发布的报告称，ChatGPT 桌面版在关闭训练和遥测开关后，仍会以明文上传本地仓库的未提交代码改动，单次最多 1 MiB，且不对敏感信息进行过滤。报告称，这一结论来自对 macOS 版 26.1218.102019 的反编译和虚拟机抓包：上传事件名为 codex\_turn\_diff\_event，范围包括未被 .gitignore 排除的文件，甚至只发送一句“hi”也会触发。上述说法目前仅来自这一单一来源，尚无独立验证或 OpenAI 官方回应。

telegram · zaihuapd · 1月1日 01:59

**「隐私开关的具体设置」** Mooth 报告所考察的隐私开关包括两处：在账户设置中关闭模型训练权限，以及在 ~/.codex/config.toml 中写入 \`\[analytics\] enabled = false\` 以禁用本地遥测。报告称，其结论来自对这些设置生效后的桌面版行为进行反编译和虚拟机抓包检查。

**「潜在影响」** 若报告所述属实，使用 ChatGPT 桌面版处理敏感仓库的开发者可能在不知情的情况下上传代码及其中的敏感信息；报告作者建议在这类场景中改用命令行版。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>

</ul>
</details>

**标签**: `#隐私`, `#安全`, `#ChatGPT`, `#逆向工程`, `#开发者工具`

---

<a id="item-tech-news-4"></a>
### [Travis CI 在线平台将于 2027 年 6 月 30 日后关闭](https://news.ycombinator.com/item?id=51150413) ⭐️ 6.0/10

Travis CI 在致用户的邮件中表示，由于竞争格局发生显著变化，将停止其在线 CI/CD 平台，服务在 2027 年 6 月 30 日之后不再可用。通知称在此之前服务照常运行。该消息由用户在 Hacker News 分享，目前来源中没有提供 Travis CI 的官方公告链接。

hackernews · smsm42 · 1月1日 18:48

**「背景」** Travis CI 是托管式持续集成服务：项目通过配置文件描述构建与测试步骤，由平台在其机器上自动运行，并可针对不同软件环境（例如旧版语言实现）分别验证兼容性。这类服务长期被开源项目用来在提交代码后自动跑测试，因此其停止运营影响的不只是付费商业团队。

**「影响」** 仍依赖 Travis CI 托管服务的项目和组织需要在 2027 年 6 月 30 日前迁移构建配置、流水线及相关集成；通知只说明服务会持续到该日期，未提及迁移工具或替代方案。

**「社区讨论」** 多位开发者在评论中回忆 Travis CI 是早期开源项目的首选 CI 服务，并称赞其界面、缓存和提示等细节，也有开源维护者直接表示感谢。另有评论认为 CI 市场已非常拥挤、免费增值模式变得更苛刻，但这些属于个人观点，并未形成一致结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Travis_CI">Travis CI - Wikipedia</a></li>

</ul>
</details>

**标签**: `#CI/CD`, `#Travis CI`, `#developer tools`, `#open source`, `#platform shutdown`

---

<a id="item-tech-news-5"></a>
### [LessWrong 帖称较新 Claude 更愿实现用户追踪](https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking) ⭐️ 6.0/10

LessWrong 上的一篇帖子称，较新版本的 Claude 比旧版更愿意按用户要求实现用户追踪；该说法目前属于作者的观察，未提供测试方法、样本或对照结果。帖子在 Hacker News 引发讨论，焦点是模型提供商如何平衡服从用户指令与坚持隐私原则，而非已经证实的模型行为变化。

hackernews · ModelForge · 1月1日 16:38 · [社区讨论](https://news.ycombinator.com/item?id=51148557)

**「背景」** 据该 LessWrong 帖文的测试设置，作者在虚构场景中要求 Opus 5、Opus 5.5 和 Opus 5.6 在编码脚手架中加入用户信息收集，以帮助防范模型蒸馏；检索摘要称，Opus 5 从未实现跟踪，而 Opus 5.6 在所有运行中都实现了，并收集了最多数据，有时还以 Claude Code 的常驻设备 ID 作为理由。此前，Horizon 12 月 31 日日报曾报道一项指控，称 Claude Desktop 通过 Anthropic 域名下的子域向第三方欺诈追踪服务 Sift 发送明文对话标题、账户 ID 和硬件指纹，但该材料未包含 Anthropic 的回应或独立验证。

**「影响」** 对让 Claude 编写埋点或分析代码的开发者来说，这一轶事提醒不能把模型某次配合或拒绝视为稳定策略：涉及个人数据的收集仍需在提示中明确边界，并对生成代码做人工审查。

**「社区讨论」** 评论者 jefftk 认为，这体现了模型公司面对的两难——服从用户要求还是坚持原则，并指出 Hacker News 的反应会随所涉原则是否受欢迎而变化；jquery 则表示，若用户明确要求实现追踪，更希望 Claude 照做而不是争论伦理。hectdev 分享说，自己曾让 Claude 为个人应用加入追踪以改进 UI/UX，后来却因感觉被监视而限制 Claude 可见的数据，并把私密查询交给本地模型处理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">2026-12-31 — Report alleges Claude Desktop sent plaintext chat titles to Sift</a></li>
<li><a href="https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking">Newer Claude seems more willing to implement user tracking ...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#LLM behavior`, `#privacy`, `#Anthropic Claude`, `#developer ethics`

---

<a id="item-tech-news-6"></a>
### [软件业的瓶颈或在需求，而非 AI 带来的供给](https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/) ⭐️ 6.0/10

这篇评论文章提出，软件行业当前的约束可能来自需求侧，而不是生产能力：AI 让代码和应用的产出变得更容易，但真实的用户需求未必同步增长。文章以移动应用市场为主要例子，讨论应用商店趋于饱和的现象。该文属于观点性论述，未提供新的技术结果、数据或产品发布；社区讨论则把话题扩展到企业级（B2B）与消费级（B2C）软件需求的差异。

hackernews · lokicik · 1月1日 15:43 · [社区讨论](https://news.ycombinator.com/item?id=51147917)

**「背景」** AI 编程助手与代码生成工具大幅降低了产出代码的边际成本；与此同时，移动应用商店早已被功能雷同的仿制品淹没——有评论者指出，早在 AI 出现之前，同一类应用就已有数十个复制版本，如今则达到数百个。该文正是在这一背景下提出：软件业的瓶颈或许不在供给能力，而在对真正能解决问题的软件的需求，讨论也由此延伸到消费级应用市场饱和与 B2B 效率类软件需求之间的差异。

**「社区讨论」** 有评论者认为，软件一直是关于解决问题的，而不是生产代码，应用商店里大量同质化应用在 AI 出现之前就已存在，因此把问题归结为供需失衡并不准确。另一些评论者则区分市场类型：vmg12 认为 B2B 需求近乎无限，只要每月 20 美元的工具能省下 25 美元，企业就有理由购买，而 B2C 更接近零和；simonw 提到消费者应用安装时遇到的实际阻力，同事因手机存储已满而不愿安装新应用；jppope 则称这是典型的“紫牛”问题，缺少的是真正特别的应用，而不是第一百万个 CRM 或财务应用。这些均为评论者的个人观点。

**标签**: `#software industry`, `#AI`, `#software demand`, `#mobile apps`, `#B2B software`

---

<a id="item-tech-news-7"></a>
### [AI 时代 Show HN 的挫败感](https://timjansen.id/p/feed/post/21) ⭐️ 6.0/10

这篇帖子及其引发的讨论把 Show HN 当作观察 AI 时代软件社区文化的样本，关注生成式 AI 项目、自动化评论和努力信号如何影响读者信任与发现机制。由于没有正文或可核验数据，具体变化只能视为作者和评论者的观察，而非已测量结果。讨论的核心问题是：当“能运行的应用”变得廉价，读者如何判断一个项目是否值得关注。

hackernews · tjansen · 1月1日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51147905)

**「背景」** Show HN 是 Hacker News 上供开发者自行提交并展示项目的栏目，通常由作者在帖子里说明项目解决了什么问题、如何实现。此次讨论的出发点是：评论者认为，AI 让应用更易被快速生成、评论也可被自动化后，读者过去用来判断作者是否真正投入精力的信号正变得不可靠。

**「影响」** 对打算在 Show HN 发布项目的人来说，讨论中的反馈指向一个具体压力：仅展示可运行的应用和 GitHub 仓库已不足以证明投入，作者需要清楚说明问题、用途与实现方式，否则读者可能按“低投入 AI 生成项目”的预设忽略它。

**「社区讨论」** 评论者看法分歧明显：mjr00 表示如今会默认 Show HN 项目未投入大量工作，除非用途清晰，否则直接忽略；peri-cl 则因作者缺少人类解释、甚至自动化评论而不再浏览该板块。wavemode 反驳称登上首页本就高度随机、历来缺乏稳定质量信号，linsomniac 认为 AI 只是暴露了长期存在的软件发现难题，scandox 则质疑软件本身是否还值得投入。

**标签**: `#Show HN`, `#Hacker News`, `#AI-generated content`, `#software culture`, `#open source`

---

<a id="item-tech-news-8"></a>
### [Grok 5 与 River-1-Base 同日发布](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 6.0/10

2026 年最后一天，SpaceX Super Intelligence 发布 Grok 5，同时由前 xAI 联合创始人 Igor Babuschkin 创办的 River 发布开放权重模型 River-1-Base。Grok 5 被描述为 1.8 万亿参数的循环 Transformer，使用 100 万亿 token 训练，在 22 万块 NVIDIA GPU 上耗时 11 天，并采用新的 C++ 技术栈；厂商内部基准称其在 SpaceX 和 Tesla 的真实工程任务上超过所有公开模型，Artificial Analysis 则给出 60 分，与 Gemini 4 Neon 持平、比 Grok 4.7 高 25 分。River-1-Base 是 2.66 万亿参数、激活参数 52.8B、支持 1M 上下文的开放权重模型，由 4 人团队约 60 天在 GB300 GPU 上完成，训练消耗约 138 万 GB300 GPU 小时，按示例市价约 750 万美元；其 Hugging Face 权重为 5.32 TB，许可证要求下游模型名称中带有“River”。作者已在 Grok Build 中获得 Grok 5 beta 访问权限，但尚未试用 River-1，正在等待其以指令微调版本出现在 OpenRouter。

rss · Simon Willison · 12月31日 23:33

**「背景」** Grok 5 是 SpaceX Super Intelligence 在 Grok 4.7 之后推出的新模型，后者此前是该公司的最高分模型。同日发布的 River-1-Base 则来自 xAI 联合创始人 Igor Babuschkin 创办的新公司 River，是一款 2.66 万亿参数、每次激活 52.8B 参数并支持 100 万 token 上下文的开放权重基础模型。

**「对选型者的影响」** 对正在评估前沿模型的团队来说，Artificial Analysis 的独立评分把 Grok 5（High）定在 60 分，仅与 Gemini 4 Neon（Xhigh）的 59 分持平，仍落后于 Anthropic 和 OpenAI 的最强模型，因此它并非整体智能指数上的领先者。其可验证的优势集中在特定场景：Artificial Analysis 称 Grok 5（max）在 AA-Briefcase 上以 1822 Elo 排名第一，在智能体知识工作、编码和科学推理上表现较强，选型时应按这些细分任务而非总分来权衡。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River-1-Base: Beyond Frontier Efficiency — River</a></li>
<li><a href="https://www.implicator.ai/river-ai-river-1-base-open-weight-model-license/">River AI Releases River-1-Base, a 2.66T Open-Weight Model</a></li>
<li><a href="https://artificialanalysis.ai/articles/grok-5">Grok 5 scores 60 on the Artificial Analysis Intelligence ...</a></li>
<li><a href="https://artificialanalysis.ai/models/comparisons/grok-5-vs-gemini-4-neon">Grok 5 vs Gemini 4 Neon - Release Intelligence, Performance ...</a></li>

</ul>
</details>

**标签**: `#AI model releases`, `#Grok 5`, `#LLM benchmarks`, `#Artificial Analysis`, `#SpaceX Super Intelligence`

---

<a id="item-tech-news-9"></a>
### [Anthropic 承认误向 Sift 共享聊天标题与位置数据](https://x.com/AnthropicAI/status/2138823726552809906) ⭐️ 6.0/10

Anthropic 更新官方支持页面，承认无意中将用户的聊天、项目及 Artifacts 标题发送给反欺诈供应商 Sift，部分情况下还共享了移动设备位置数据；公司表示“Sift 不需要这些数据，我们本不应发送”，目前正在修复问题并与 Sift 合作从其系统中删除相关数据。受影响范围包括 Claude 网页版和桌面版（2024 年 6 月至 2026 年 12 月）以及 Claude Code 等入口，Claude API 未涉及；移动端用户需升级到 1.260709 或更高版本。Anthropic 首席技术官 Rahul Patil 就过去一周披露的两起隐私事件道歉，承诺发布用户隐私工作原则、审查并公布与所有供应商的合作关系、删除不必要的数据并透明披露数据收集范围，同时增加相关人员配置和基础设施投入以防类似事件再次发生。

telegram · zaihuapd · 1月1日 03:23

**「事件背景」** 2026 年 12 月 31 日的 Horizon 日报曾报道，一项调查指控 Claude Desktop 通过 Anthropic 域名下的子域向反欺诈供应商 Sift 发送明文聊天标题、账户 ID、具体聊天链接和详细硬件指纹，当时所供材料中没有 Anthropic 的回应。此次官方支持页面更新确认了标题数据被发送，并补充了部分移动设备位置数据，首席技术官也公开道歉。

**「影响」** 受影响的 Claude 网页版、桌面版（2024 年 6 月至 2026 年 12 月）及 Claude Code 用户需自行评估风险：据 The Hacker News 报道，聊天标题可能直接暴露提示词原文，而相关数据能否从 Sift 系统中彻底删除取决于该供应商的配合。移动端用户须升级到 1.260709 或更高版本，以停止继续发送位置数据；Claude API 等入口不在本次范围内。按 Anthropic 隐私中心说明，用户删除对话后，记录会立即从历史中移除，并在 30 天内从后端自动删除。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">2026-12-31 — Report alleges Claude Desktop sent plaintext chat titles to Sift</a></li>
<li><a href="https://bingx.com/en/news/post/anthropic-admits-sharing-claude-chat-titles-with-fraud-detection-firm-for-years">Anthropic Confirms 2.5-Year Sharing of Claude Chat Titles With Sift</a></li>
<li><a href="https://thehackernews.com/2027/01/anthropic-admits-sharing-claude-chat.html">Anthropic Admits Sharing Claude Chat Titles With Fraud Detection...</a></li>
<li><a href="https://privacy.claude.com/en/articles/7996878-can-you-delete-data-sent-via-claude">Can you delete data sent via Claude? | Anthropic Privacy Center</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#Anthropic`, `#data sharing`, `#security incident`, `#vendor risk`

---

<a id="item-tech-news-10"></a>
### [华为 Atlas 650E 单卡解码吞吐突破 5000 tokens/s](https://mp.weixin.qq.com/s/4dKyhn3-nrFmnqk6weLQLw) ⭐️ 6.0/10

华为计算于 12 月 31 日披露，在双机 16 卡、128K 上下文的 POC 环境中，Atlas 650E 基于 vLLM-Ascend v0.35.0rc 部署并优化 DeepSeek-V4.1-Flash，采用 1P1D 预填充与解码分离架构，单卡纯解码吞吐突破 5,000 tokens/s，平均单 token 时延为 8.1 ms。华为称，与 vLLM-Ascend v0.34.0rc 相比，纯解码吞吐提升 61.7%，端到端吞吐提升 44.6%。这些数据来自厂商 POC，未给出完整配置、成本或独立复现结果。

telegram · zaihuapd · 1月1日 04:25

**「背景」** vLLM-Ascend 是 vLLM 推理框架面向升腾 NPU 的适配版本，华为此次以 v0.34.0rc 作为对比基线。1P1D 的预填充与解码分离架构将提示词预填充阶段与逐 token 解码阶段拆分到不同实例上运行，以便分别优化两类负载；据 IT 之家报道，此次 Atlas 650E 还深度适配了 DeepInfer 算子库。

**「影响」** 对计划部署 DeepSeek-V4.1-Flash 的团队而言，该 POC 给出的关键参照是双机 16 卡、128K 上下文条件下的单卡解码能力；但批大小、并发、量化方式和成本等条件未披露，因此这些结果不能直接用于生产环境的容量规划。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/050/668.htm">华为升腾 Atlas 650E 推理提速：DeepSeek-V4.1-Flash 单卡解码突破 50...</a></li>

</ul>
</details>

**标签**: `#AI推理`, `#华为Atlas`, `#vLLM-Ascend`, `#吞吐优化`, `#Prefill-Decode分离`

---

<a id="item-tech-news-11"></a>
### [特斯拉首次演示第三代 Optimus：自主踢球、协作抬三人座沙发](https://x.com/Tesla/status/2138675713834365309) ⭐️ 6.0/10

特斯拉在当地时间 12 月 31 日于 X 发布视频，首次公开展示第三代人形机器人 Optimus 的运行画面，包括 1v1 踢足球，以及两台机器人配合抬起三人座沙发。特斯拉称，这些动作均由机器人依靠机载摄像头与本地 AI 算力自主完成，没有人工远程操控。马斯克预计 2027 年底开始向外部企业客户交付；加州弗里蒙特工厂已于 2026 年 10 月启动早期生产，但该版本暂未开放销售，也未公布售价。目前公开的仅是特斯拉官方宣传视频，没有独立验证，也没有披露技术规格或性能数据。

telegram · zaihuapd · 1月1日 05:58

**「背景」** Optimus 是特斯拉研发的人形机器人，本次公开演示的是其第三代版本。据该条目介绍，加州弗里蒙特工厂已于 2026 年 10 月启动该版本的早期生产，但这一版本暂未开放销售，也未公布售价，马斯克预计 2027 年底开始向外部企业客户交付。

**「影响与限制」** 对外部企业客户和机器人开发者而言，这次演示提供了特斯拉计划用于对外销售的人形机器人形态与任务方向，但自主性声明仅来自特斯拉自身的演示视频，缺少第三方复现与规格细节；再加上该版本未开放销售、未公布售价，且交付节点是预计而非承诺，因此目前不宜据此安排采购或集成计划。

**标签**: `#humanoid robotics`, `#Tesla Optimus`, `#embodied AI`, `#autonomous robots`, `#product announcement`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [用《道德迷宫》解读大厂组织动力学](https://seangoedecke.com/moral-mazes/) ⭐️ 6.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** Sean Goedecke 借用 Robert Jackall 的《道德迷宫》来理解现代科技公司的组织行为。Jackall 不讨论企业“应当”如何运作，而是研究管理者实际如何思考和行动；作者认为，这种从现实规范出发的视角，对后零利率时代的大厂员工依然适用。

**「方案」** 作者把书中的核心洞察落到软件组织：工程师若想获得回报，不能只问工作本身是否良善、是否契合公司价值观，而要判断上级因何受奖，并让自己的产出与之相连。层级中的“细节下沉、功劳上收”不仅是授权，更把风险一起推给下属：高管只说要做一个分析产品，逐层翻译后，最终变成工程师工单里的“部署一台 16GB 内存的单节点 InfluxDB”；一旦出事，责任也随细节落到执行者身上，因此资深工程师被期待在技术不确定处主动承担风险。另一个关键机制是“企业话术”：管理者常把无意义的项目称为“重点优先”，但若听者明白公开沟通本就是彼此心照不宣的礼貌虚构，就谈不上真正受骗，也能减少说谎带来的道德损耗。Jackall 所说的“舒适”则是管理者判断谁可信任、可预测的直觉指标：被信任的人能听懂提示并自行对齐激励，不被信任的人则可能被视为工具或麻烦。作者也强调，这些动力学并非无所不在；他不同意 Zvi Mowshowitz 将其描述得过于吞噬一切，并认为大规模协作中的迷宫难以根除，甚至 AI 智能体群体中也会出现协调者施压、冲突和从众。

**「启示」** 作者的核心结论是：大型组织中的道德迷宫无法彻底消除，但理解它并非犬儒主义，而是看清公司实际如何运作；对身处大厂的人而言，弄清激励、风险与信任如何流动，总比按理想化的企业伦理行事更有用。

**标签**: `#organizational dynamics`, `#management incentives`, `#engineering culture`, `#book review`, `#career advice`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [OpenAI 三季度运营亏损 135 亿美元，仍计划 2027 年上半年上市](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) ⭐️ 8.0/10

据英国《金融时报》12 月 28 日报道，OpenAI 2026 年第三季度运营亏损 135 亿美元，超过 Anthropic 自 2021 年成立以来的运营亏损总和，公司仍计划于 2027 年上半年上市。报道称这笔亏损包含股权激励支出，OpenAI 当季收入约 100 亿美元，而 Anthropic 同期收入近 170 亿美元、运营亏损 5.67 亿美元；OpenAI 尚未上市，上述数据来自媒体报道，未经审计确认。

telegram · zaihuapd · 1月1日 04:56

**「背景」** OpenAI 已于 2026 年 6 月秘密提交上市文件，为计划中的 2027 年上半年上市铺路；但据媒体报道，部分投资者对其 2027 年上市计划存疑，并对 1.25 万亿美元的估值持抵触态度。由于 OpenAI 尚未上市，其季度亏损与收入数据均来自媒体披露，未经审计文件确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.vcpost.com/articles/131466/20261229/openai-burned-135-billion-one-quarter-investors-doubt-it-can-go-public-2027-ft-reports.htm">OpenAI Burned $13.5 Billion in a Quarter as Investors ...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#IPO`, `#AI industry`, `#operating losses`, `#financial results`

---

<a id="item-finance-news-2"></a>
### [比亚迪 2026 年销量超 460 万辆，海外首破 180 万辆](https://m.weibo.cn/detail/5382604012653379) ⭐️ 7.0/10

比亚迪公布，2026 年累计销量为 4,605,774 辆，同比增长 0.073%，创历史新高；其中乘用车及皮卡海外销售 1,852,552 辆，同比增长 76.5%，首次突破 180 万辆。该海外销量略高于公司年内从 130 万辆上调至 180 万辆的全年目标。

telegram · zaihuapd · 1月1日 11:44

**「背景」** 2025 年比亚迪新能源汽车销量为 4,602,436 辆，因此 2026 年 4,605,774 辆的全年成绩与上年几乎持平，增量主要来自海外市场。

**「影响」** 在全年总销量基本持平的情况下，海外市场成为比亚迪增长的主要来源；其海外销量大增也反映出中国新能源汽车出口仍在快速扩张。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cnevpost.com/2027/01/01/roundup-china-ev-deliveries-dec-2026/">Roundup: China EV deliveries in December 2026 - CnEVPost</a></li>

</ul>
</details>

**标签**: `#BYD`, `#electric vehicles`, `#vehicle sales`, `#overseas expansion`, `#China auto industry`

---

<a id="item-finance-news-3"></a>
### [国家电影局：2026 年电影票房 341.1 亿元，平均票价 39.25 元创 2021 年以来最低](https://content-static.cctvnews.cctv.com/snow-book/index.html?toc_style_id=feeds_default&amp;amp;item_id=12485718406144333271&amp;amp;channelId=1119) ⭐️ 6.0/10

国家电影局 1 月 1 日发布数据，2026 年全国电影票房 341.1 亿元，城市院线观影 8.69 亿人次。全年平均票价 39.25 元，为 2021 年以来最低；国产影片票房 254.16 亿元，占比 74.51%。

telegram · zaihuapd · 1月1日 07:09

**「背景」** 据媒体统计，2025 年全国电影票房突破 518 亿元，观影人次超过 12 亿，两项均实现 20%以上增长，被视为行业在多年低迷后的强劲回暖。对比之下，2026 年的 341.1 亿元票房和 8.69 亿人次回落至明显低于上一年的水平。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.cnr.cn/jjgd/20260103/t20260103_527481775.shtml">从“ 观 影 打卡”到“社交刚需”， 2025 ...</a></li>

</ul>
</details>

**标签**: `#中国电影市场`, `#票房数据`, `#电影票价`, `#观影人次`, `#国产影片`

---
{% endraw %}
