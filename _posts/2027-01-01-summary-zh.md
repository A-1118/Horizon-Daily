---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 23 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [River AI 发布 2.66T 参数开放权重模型 River-1-Base](#item-tech-news-1) ⭐️ 8.0/10
2. [ChatGPT 桌面端关闭训练与分析后仍上传本地代码](#item-tech-news-2) ⭐️ 8.0/10
3. [Grok 5 发布：1.8 万亿参数，重写 RL 训练栈](#item-tech-news-3) ⭐️ 8.0/10
4. [研究者称 Claude Desktop 经 Anthropic 子域向 Sift 发送明文会话标题](#item-tech-news-4) ⭐️ 7.0/10
5. [AI 审计科学论文：如何区分诚实错误与欺诈](#item-tech-news-5) ⭐️ 7.0/10
6. [Brendan Gregg 谈 LLM 辅助性能优化的提示方法](#item-tech-news-6) ⭐️ 7.0/10
7. [unkernel：将真实 Linux 内核编译为 WebAssembly](#item-tech-news-7) ⭐️ 7.0/10
8. [五家美国联邦机构呼吁加快淘汰部分公钥加密算法](#item-tech-news-8) ⭐️ 7.0/10
9. [Nimony 6.0.0 发布：Nim 的新实现](#item-tech-news-9) ⭐️ 6.0/10
10. [Mac 本地推理“够用”之争：Q2 量化模型引发讨论](#item-tech-news-10) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布 2.66T 参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 发布了 River-1-Base，称其为 2.66T 参数的开放权重模型。目前公开信息未包含基准测试结果、许可证条款、训练细节或独立验证，因此其规模与能力尚无法核实。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** River AI 将 River-1-Base 定位为开放权重的基础模型，而非指令微调或聊天模型；其发布页称该模型总参数为 2.66 万亿，每个 token 激活 52.8B 参数，并支持原生 1M-token 上下文。Hugging Face 上的模型说明也提醒，使用时应采用原始文档或代码补全提示，并在评测协议需要时显式加入 \[BOS\] token。

**「对使用者的影响」** River AI 提出的“免费使用 Kimi 3.1 Pro 与 DeepSeek V4.1 Flash，但需共享模型调用轨迹”方案，意味着使用者需在获得免费算力与交出对话数据之间做取舍。评论者 knhash 表示愿意接受，但会自行筛选可交出的对话；由于来源未给出许可条款、训练细节或独立验证，使用者在下结论前应自行确认权重获取条件与数据使用范围。

**「社区讨论」** Hacker News 讨论中，有用户询问这是否是参数规模最大的开放权重模型，并指出其他模型的参数规模并未公开；另有用户质疑 River AI 是否在蒸馏中国模型后以更低价格竞争。River AI CEO 在帖中邀请提问，一位评论者则对“免费使用模型但共享模型轨迹”的提议表示愿意在知情前提下选择性地提供部分对话。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model scale`, `#AI industry`, `#privacy`

---

<a id="item-tech-news-2"></a>
### [ChatGPT 桌面端关闭训练与分析后仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

有报告称，ChatGPT/Codex 桌面应用在用户关闭训练和分析选项后，仍将本地代码变更发送至服务器。OpenAI 方面回应称，这是 6 月引入的一个 bug，导致应用在一轮对话结束后上传本地代码变更，即使分析功能已关闭；同时表示训练开关在服务端强制执行，本次事件中该设置得到了遵守。报告还提到，上传内容包含 .gitignore 之外的未跟踪文件，且没有文件名过滤或密钥脱敏。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 该报告指向 Codex 桌面应用在用户关闭分析（analytics）后仍上传本地 Git 差异的问题，相关讨论集中在 GitHub issue \#71902 中，用户的核心关切是：即便分析功能被明确禁用，原始工作区内容仍被单独收集。OpenAI 方面回应称，这是 6 月引入的一个 bug，导致应用在一轮对话结束后把本地代码变更发送到服务器，但训练开关由服务端强制执行，本次未受影响。

**「影响与注意事项」** 使用该桌面应用处理敏感代码的开发者应注意，关闭分析选项并不保证本地变更不会离开本机；报告指出未跟踪文件（如 .env.local）也可能被上传且未经脱敏，因此不应依赖客户端开关来保护密钥或私有文件。

**「社区讨论」** 有评论者指出，此类问题似乎集中在桌面应用，而 CLI 编码代理未受影响，并质疑这是否意味着 CLI 本质上更安全。另有评论者强调，上传 .gitignore 之外的未跟踪文件且不做密钥脱敏，是尤其严重的问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with analytics ...</a></li>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>

</ul>
</details>

**标签**: `#privacy`, `#AI coding tools`, `#telemetry`, `#OpenAI Codex`, `#desktop apps`

---

<a id="item-tech-news-3"></a>
### [Grok 5 发布：1.8 万亿参数，重写 RL 训练栈](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceX Super Intelligence 宣布推出 Grok 5，称其为 1.8 万亿参数的循环 Transformer 模型，使用 100 万亿 token 训练，并首次采用新的 C++ 训练栈，在 22 万块 NVIDIA GPU 上训练 11 天。公司还披露，训练期间 GB300 NVL72 机柜的中位功耗达到额定 136 千瓦的 86%，下一代模型已运行在 91%。该模型目前处于封闭测试阶段，作者未能亲自访问；Artificial Analysis 给出的评分为 60，与 Gemini 4 Neon 持平，比 Grok 4.7 高 25 分，但 SpaceX 关于工程基准领先的说法属于内部评测。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** Grok 5 是 SpaceXSI（原 SpaceXSI，2026 年 10 月更名）在 2026 年最后一天发布的模型，目前处于封闭测试阶段。此前有报道称，该公司计划以 1.8 万亿参数的循环（looped）架构推出 Grok 4.8，目标是在 Artificial Analysis 智能指数上达到 60 分；本次发布则将该架构用于 Grok 5，并称其训练使用了新的 C++ 技术栈。

**「对用户与开发者的影响」** Artificial Analysis 的独立评测显示，Grok 5 的 high 与 max 两档均得 60 分，但 high 档每任务成本为 2.98 美元，比 max 档的 6.97 美元低 57%，因此追求性价比的用户可优先考虑 high 档。该评测还指出其最大提升集中在终端使用场景，max 档在 Terminal-Bench-Science 得 79%、在 Terminal-Bench 4.1 得 68%。不过模型目前仍处于封闭测试，普通用户尚无法直接使用。

**「社区讨论」** 有评论者认为，重写 RL 栈以提高实验吞吐量、提升硬件利用率，正是针对训练瓶颈的务实改进；也有人称赞其减少过度拒绝、尊重用户自主性的安全策略。另有独立评测者报告，Grok 5 在图像转 HTML 任务中属于前沿水平且成本效益突出，但动画略显过度，速度比 Opus 或 Astra 更快。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wccftech.com/elon-musk-spacex-grok-4-8-artificial-analysis-score-60/">Elon Musk&#x27;s SpaceX Now Tipped To Launch Grok 4.8 On December...</a></li>
<li><a href="https://forklog.com/en/musk-revises-grok-4-8-plans-announces-beta-version/">Musk Revises Grok 4.8 Plans, Announces Beta Version | ForkLog</a></li>
<li><a href="https://artificialanalysis.ai/articles/grok-5">Grok 5 scores 60 on the Artificial Analysis ... | Artificial Analysis</a></li>
<li><a href="https://artificialanalysis.ai/models/grok-5">Grok 5 Models - Intelligence, Performance &amp; Price... | Artificial Analysis</a></li>

</ul>
</details>

**标签**: `#LLM release`, `#reinforcement learning`, `#AI training infrastructure`, `#model evaluation`, `#AI industry`

---

<a id="item-tech-news-4"></a>
### [研究者称 Claude Desktop 经 Anthropic 子域向 Sift 发送明文会话标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

一名研究者报告称，Claude Desktop 通过 Anthropic 拥有的子域 s-cdn.anthropic.com，向第三方欺诈追踪服务 Sift 发送了明文私密会话标题、Claude 账户 ID、具体会话 URL 以及 Mac 硬件指纹。该研究者表示，其 Mac 本地缓存记录了数百次后台请求，其中包含描述个人健康查询等敏感内容的会话标题。上述说法来自单一研究者的报告，所提供材料中未包含独立验证。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 是第三方欺诈检测服务，通常由客户设定风险阈值，在用户触发多项风险标记时追加身份验证。此次争议的焦点在于，Claude Desktop 通过 Anthropic 域名下的端点向该服务发送了哪些数据；据研究者称，发送内容包含明文会话标题，但不包含对话正文。

**「影响与关注点」** 若该报告属实，使用 Claude Desktop 的用户需要意识到，会话标题等元数据可能经 Anthropic 子域流向第三方服务，而子域外观可能让用户难以识别实际接收方。关注隐私的开发者应检查客户端遥测配置，并留意 Claude Code 等其他客户端是否包含类似机制。

**「社区讨论」** 一名自称曾在 Sift 工作的评论者解释了 Sift 的欺诈评分机制：付费客户设定欺诈标记阈值，触发后可能要求额外身份验证，但他明确表示不站队。另有评论者认为，只要存在遥测就应假定所有数据都会被收集，并指出发现和规避遥测的难度随其混淆程度上升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.arageek.com/en/researcher-says-claude-desktop-sent-private-chat-titles-to-fraud-tracker-sift-science">Claude Desktop Reportedly Sent Private Chat Titles to Fraud ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#telemetry`, `#AI products`, `#tracking`

---

<a id="item-tech-news-5"></a>
### [AI 审计科学论文：如何区分诚实错误与欺诈](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) ⭐️ 7.0/10

《科学》杂志报道，AI 驱动的科学论文审计正在被用于发现错误和疑似欺诈，但如何区分诚实错误与蓄意造假、以及误报可能带来的风险，仍是未解决的问题。报道指出，这类审计可能有助于识别问题论文，但错误指控会损害研究者声誉和机构信任，因此其使用方式和证据标准需要审慎界定。

hackernews · EA-3167 · 12月31日 22:05 · [社区讨论](https://news.ycombinator.com/item?id=51139415)

**「背景」** 此前已有报道称，研究人员开始用 AI 批量核查科学文献中埋藏的数据，早期结果在依赖信任与诚信推进研究的科研群体中引发担忧（tool-1-2）。相关讨论也指出，AI 只能判断其获得的证据，因此更稳妥的做法是 AI 检测加人工裁定（tool-1-3）。

**「对研究者与机构的影响」** 被 AI 审计标记的作者可能面临声誉和职业风险，而机构需要在调查前区分可复现的计算错误与造假意图；报道强调的误报风险意味着，审计结果更适合作为进一步核查的线索，而非直接定论。

**「社区讨论」** 有评论者认为，发表压力和不透明的代码与数据使论文可靠性问题普遍存在，AI 审计可能是目前 AI 较有价值的用途之一；也有人强调，被指控的作者中仍会有诚实者，误报的代价不容忽视。另有评论者指出，许多论文依赖难以找到的代码和程序，这使结果核查更加困难。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/15/science/ai-science-fraud-errors.html">A . I . Discovers Possible Errors or Fraud in Hundreds of Science Papers</a></li>
<li><a href="https://science-dao.org/ai-detect-fraud/">Can AI Detect Scientific Fraud Better Than Humans - SciWard...</a></li>

</ul>
</details>

**标签**: `#AI auditing`, `#research integrity`, `#scientific publishing`, `#AI ethics`, `#peer review`

---

<a id="item-tech-news-6"></a>
### [Brendan Gregg 谈 LLM 辅助性能优化的提示方法](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 发表了一篇关于如何为 LLM 辅助性能优化编写有效提示的文章，内容涵盖性能分析数据的使用与优化目标设定。文章在 Hacker News 上引发讨论，参与者围绕代理驱动性能分析与重构的局限展开交流。由于未提供原文内容，具体提示技巧与结论无法在此核实。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** Brendan Gregg 此前在博客中讨论过用提示词驱动性能优化：先运行提示词找出若干可接受的优化点，再直接进入编码、测试和提交 PR 的自动化流程。本次文章延续这一思路，聚焦如何为 LLM 辅助的性能优化编写有效提示词。

**「社区讨论」** 有评论者认为，对已经较快的原生代码，泛泛地让 LLM 做性能分析效果有限，更有效的是要求重构以及 API 和抽象层面的改进，并明确允许破坏向后兼容，因为 LLM 默认不愿删除失去用途的旧代码。另有评论者指出，要求“找出 10 个可优化点”这类提示会迫使代理凑数，编造看似可信但实际无效的优化目标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>

</ul>
</details>

**标签**: `#performance-engineering`, `#llm-agents`, `#profiling`, `#prompt-engineering`, `#developer-tools`

---

<a id="item-tech-news-7"></a>
### [unkernel：将真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa 的新项目 unkernel 将真实 Linux 内核编译为 WebAssembly，并让内核以原生 WASM 直接处理系统调用，而非像 v86 那样模拟整台计算机。该项目于 11 月发布，作者称其在浏览器中运行良好，并看好它作为服务端代码沙箱的潜力。配套的 unkernel-rs 提供 Rust 和 Python 包，通过 Wasmtime 运行 Linux 7.x 微型虚拟机；Simon Willison 用 uv 一行命令实测得到 Linux 7.3.4+ aarch64 的 uname 输出。该项目已被 computerplease 用于在 Cloudflare Durable Objects 中运行低成本 Linux 机器，但来源仅为简短链接帖，技术细节有限，项目仍处早期阶段。

rss · Simon Willison · 12月31日 23:47

**「背景」** unkernel 将 Linux 7.x 内核编译为单个 WebAssembly 模块，内核中的系统调用、调度器、内存管理、ext4 和 TCP/IP 均为编译后的代码而非模拟实现；用户程序运行在链接进内核、用 Zig 编写的 aarch64 CPU 模拟器 kwemu 上，由它遍历内核自身的页表。与 v86 这类模拟整台计算机的方案相比，unkernel 让内核以原生 WASM 运行并直接处理系统调用，因此体积更小、速度更快。

**「对沙箱部署的影响」** 开发者可通过 unkernel-rs 的 Rust 或 Python 包，在 Wasmtime 上运行 Linux 7.x 微虚拟机；项目文档称其无需 Docker、KVM 或 root 权限，并支持 Linux、macOS 和 Windows。这为服务端代码隔离提供了一条比完整机器模拟更轻量的路径，但该能力目前仍属早期项目，实际隔离强度与生产适用性需进一步验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/unkernel: A real Linux kernel, compiled to ...</a></li>
<li><a href="https://docs.unkernel.dev/">Introduction - unkernel</a></li>
<li><a href="https://njannasch.dev/blog/unkernel-rs-rootless-wasm-linux-sandbox/">Booting Linux Inside WebAssembly: Rootless 73 MiB Sandboxes with...</a></li>
<li><a href="https://pypi.org/project/unkernel-rs/">unkernel - rs · PyPI</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#systems`

---

<a id="item-tech-news-8"></a>
### [五家美国联邦机构呼吁加快淘汰部分公钥加密算法](https://www.solidot.org/story?sid=86304) ⭐️ 7.0/10

美国国家情报总监办公室（ODNI）、国家网络总监办公室（ONCD）、国家安全局（NSA）、网络安全与基础设施安全局（CISA）和国家标准与技术研究院（NIST）发表联合声明，称 AI 实验室分享了对现有公钥加密体系构成风险的新发现，呼吁加快向后量子加密技术过渡。声明列出的需加快更换的技术包括 DSA、已弃用的 Diffie-Hellman 参数组（如 IKE 第 22、23、24 组），以及除 P-384 和 P-521 之外的 ECC 算法，例如 EC DH P-256、EC DSA P-256 和 Ed25519。声明未公开具体技术发现、威胁细节或迁移时间表。

rss · Solidot · 12月31日 08:18

**「背景」** NSA 网站上的后续联合声明提到，美国政府此前已发布一份联合声明，称美国前沿实验室的数学发现对部分传统公钥密码学构成风险。此次五机构声明在此基础上列出了需要加快更换的具体算法和参数组，包括 DSA、已弃用的 Diffie-Hellman 参数组，以及除 P-384 和 P-521 之外的多数 ECC 算法。

**「对部署的影响」** P-256 是大量 TLS 连接和数字证书的基础，Ed25519 常用于 SSH 密钥和软件签名，因此受影响范围最广；使用这些算法的组织需要评估密钥与证书的更换计划，并关注后续迁移指引。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/">USG Follow-Up Joint Statement on Post-Quantum Cryptography</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#ECC`, `#Diffie-Hellman`, `#DSA`, `#security policy`

---

<a id="item-tech-news-9"></a>
### [Nimony 6.0.0 发布：Nim 的新实现](https://nimony.org/version_6_0_0.html) ⭐️ 6.0/10

Nimony 6.0.0 被介绍为 Nim 的一个新实现，并配有独立网站。由于所给页面内容缺失，目前无法确认该版本的具体功能、兼容性或可用状态；社区讨论将其描述为仍在开发中的 Nim 3 编译器/实现。

hackernews · SJMG · 12月31日 16:39 · [社区讨论](https://news.ycombinator.com/item?id=51135159)

**「背景」** Nimony 是 Nim 语言的新编译器实现，也是 Nim 3 语言的载体；其官方手册称它从一开始就支持增量与并行构建，并引入借用检查、显式可空性、和类型与受检泛型等特性。官方 FAQ 说明，Nimony 与 Nim 3 的关系是“编译器实现”，并称对全新项目而言它已可作为实际目标，尤其适合关注 NIF 插件管线与现代语义的场景。

**「社区讨论」** 有评论者表示，Nim 的语法、编译产物和性能令人满意，但库生态不足以及部分库的设计取向使其最终放弃使用；另有评论者称，维护者快速关闭缺陷报告且对建设性批评态度不佳，是其不再依赖该项目的原因。还有评论者质疑，既然 Nimony 是 Nim 3 的在研实现，为何不放在 Nim-lang.org 下，并询问其面向硬实时嵌入式和游戏编程却使用异常的设计理由。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nimony.org/">Nimony Manual</a></li>
<li><a href="https://nim-lang.github.io/nimony-website/faq.html">Nimony Manual</a></li>

</ul>
</details>

**标签**: `#Nim`, `#compilers`, `#programming languages`, `#open source`, `#embedded systems`

---

<a id="item-tech-news-10"></a>
### [Mac 本地推理“够用”之争：Q2 量化模型引发讨论](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/) ⭐️ 6.0/10

一位从业者撰文分享在 Mac 上运行本地大语言模型的经验，称其团队最终选用 Qwen3.6-35B-A3B 的 Q2 量化版本，因为它在“够用”与工作负载之间取得了平衡。文章未提供严格基准测试，也未具体说明该配置适用于哪些任务。Hacker News 上的讨论对此提出质疑：有评论者认为该模型已被同尺寸的更新版本超越，Q2 量化也低于多数人认为可接受的水平，并指出“够用”的说法缺少任务层面的界定。

hackernews · nwcs · 12月31日 14:04 · [社区讨论](https://news.ycombinator.com/item?id=51132881)

**「背景」** 本地推理指在用户自己的硬件上运行大语言模型，而非调用托管 API，量化则通过降低权重精度来减少内存占用和计算需求。Apple Silicon Mac 的统一内存使这类部署成为可能，但模型精度、速度和任务适配性之间的取舍仍是实践中的核心问题。

**「实际影响」** 对考虑本地推理的开发者而言，该讨论提示：在采用低比特量化方案前，应先明确具体任务类型并自行验证效果，因为“够用”高度依赖工作负载，且社区对 Q2 量化的可靠性存在明显分歧。

**「社区讨论」** 评论者 Aurornis 认为 Qwen3.6 已被更新的同尺寸模型超越，且 Q2 量化低于多数人可接受的水平；dghlsakjg 则批评文章未说明“够用”针对何种任务，例如简单函数编写与复杂架构设计的要求差异很大。另有用户 jckahn 和 abalashov 分享了在 M5 Pro Mac mini 和 128GB M4 Max 上运行其他模型（如 Muse Glimmer 1.5、Mistral 5 Nano 95B-A7B）的正面体验，认为更高配置下本地推理已可实用。

**标签**: `#local inference`, `#LLM quantization`, `#Apple Silicon`, `#model deployment`, `#developer tooling`

---