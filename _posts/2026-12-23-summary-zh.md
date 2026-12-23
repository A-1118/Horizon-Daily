---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 22 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [SpaceX 星舰第 16 次试飞据报实现轨道发射器完整回收](#item-tech-news-1) ⭐️ 8.0/10
2. [圣克鲁兹团队开发神经形态大模型，Loihi 2 上 2.5 瓦生成 100 token/秒](#item-tech-news-2) ⭐️ 8.0/10
3. [Aurora Silicon 发布 Linux 支持 Apple Silicon M1-M6 的测试版](#item-tech-news-3) ⭐️ 7.0/10
4. [Mistral 推出 Discovery 科学 AI 计划](#item-tech-news-4) ⭐️ 7.0/10
5. [Anthropic 发布密码学可验证下界研究笔记仓库](#item-tech-news-5) ⭐️ 7.0/10
6. [日本团队实现室温无催化剂将空气二氧化碳制成可回收塑料](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenRouter 推出“Verified ZDR”零数据保留认证](#item-tech-news-7) ⭐️ 6.0/10
8. [研究称 AI 或使 2040 年累计碳排放最高增 11%](#item-tech-news-8) ⭐️ 6.0/10
9. [Blood 语言：函数显式声明所用服务](#item-tech-news-9) ⭐️ 6.0/10
10. [Meta 被控通过 BitTorrent 上传 82 TiB 盗版电子书](#item-tech-news-10) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SpaceX 星舰第 16 次试飞据报实现轨道发射器完整回收](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) ⭐️ 8.0/10

据 Space.com 直播报道，SpaceX 星舰第 16 次试飞（Flight 16）据报实现了轨道发射器的完整回收，即助推器与星舰飞船均被成功回收。该报道发布于 2026 年 12 月 22 日，但所提供的内容以直播链接为主，缺少关于回收方式、飞行剖面和后续复用计划的细节。

hackernews · iamronaldo · 12月22日 19:46 · [社区讨论](https://news.ycombinator.com/item?id=51012156)

**「背景」** Starship 是 SpaceX 正在测试的完全可重复使用超重型运载系统，此前多次试飞主要验证发射、入轨与助推器回收，而 Flight 16 的目标是同时回收 Super Heavy 助推器和 Ship 上面级。据外部报道，Flight 16 于 2026 年 12 月 21 日从得克萨斯州 Starbase 的 Orbital Launch Pad 2 发射，计划执行约 22.5 小时的轨道飞行并部署 24 颗 Starlink 卫星；截至 2026 年 11 月 14 日，Starship 已发射 15 次，其中 10 次成功、5 次失败。

**「潜在影响」** 若完整回收得到确认，星舰的复用范围将从助推器扩展到整枚轨道发射器，这是降低单次发射成本的关键前提；但实际成本下降幅度仍取决于回收后的检修、翻新和复用频率，目前尚无公开数据支持具体价格结论。

**「社区讨论」** Hacker News 讨论中，有评论者将此次回收与莱特兄弟首飞相提并论，认为发射成本若降至接近燃料费用将改变航天经济；另一名评论者估算，一次完整发射的甲烷与液氧燃料成本约 100 万美元，按约 6 万公斤入轨载荷计算，仅燃料一项约为每公斤 17 美元，并指出其余发射成本能否压缩才是关键。还有评论者回顾星舰项目约九年的发展，提到 33 台发动机的助推器设计曾因苏联 N1 火箭的历史而受到质疑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/List_of_Starship_launches">List of Starship launches - Wikipedia</a></li>
<li><a href="https://www.jpost.com/international/article-918956">SpaceX &#x27;s Starship launches from Texas for attempt of full rocket...</a></li>
<li><a href="https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-21-2026-starship-launch-double-landing-attempt">SpaceX Starship Flight 16 live updates: Starship Flight 16 ... | Space</a></li>

</ul>
</details>

**标签**: `#spaceflight`, `#rocket-reusability`, `#hardware-engineering`, `#space-economics`, `#industry-news`

---

<a id="item-tech-news-2"></a>
### [圣克鲁兹团队开发神经形态大模型，Loihi 2 上 2.5 瓦生成 100 token/秒](https://www.solidot.org/story?sid=86233) ⭐️ 8.0/10

加州大学圣克鲁兹分校的研究人员报告了一种运行在英特尔 Loihi 2 神经形态芯片上的大语言模型，以 2.5 瓦功耗每秒生成 100 个 token。该模型用神经形态机器学习取代传统语言模型中的矩阵乘法，并称同时降低了内存开销，可将信息压缩到紧凑空间内。模型提供 3.7 亿、13 亿和 27 亿参数三种规模；研究团队称其能效比人脑高约 8 倍、比 ChatGPT 类模型高 2000 多倍。上述能效对比为研究方说法，来源未提供方法细节或独立验证。

rss · Solidot · 12月22日 16:26

**「背景」** Loihi 2 是英特尔的神经形态研究芯片，采用脉冲神经网络，并支持可编程的神经元动态与模块化连接，面向规模、速度和能效进行优化。此次研究将大模型运行在这一类神经形态硬件上，并以神经形态机器学习替代传统大模型依赖的矩阵乘法。

**「影响与限制」** 若该结果可复现，它表明在专用神经形态硬件上避开矩阵乘法，有可能在极低功耗下维持可用的 token 生成速度，这对功耗受限的边缘部署具有参考价值。但该模型依赖 Loihi 2 芯片，与主流 GPU 上的 Transformer 模型不直接兼容，且来源未说明其生成质量与通用任务表现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://open-neuromorphic.org/neuromorphic-computing/hardware/loihi-2-intel/">A Look at Loihi 2 - Intel - Neuromorphic Chip - Open Neuromorphic</a></li>
<li><a href="https://arxiv.org/abs/2111.03746">[2111.03746] Efficient Neuromorphic Signal Processing with Loihi 2</a></li>

</ul>
</details>

**标签**: `#neuromorphic computing`, `#large language models`, `#energy efficiency`, `#AI hardware`, `#Intel Loihi 2`

---

<a id="item-tech-news-3"></a>
### [Aurora Silicon 发布 Linux 支持 Apple Silicon M1-M6 的测试版](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon 发布了测试版，为 Apple Silicon M1 至 M6 的 Mac 提供 Linux 支持。该项目基于 Omarchy 构建，目前仍处于 beta 阶段，官方博客将其定位为测试版公告而非正式稳定版。社区用户报告称，在 M1 Air、M4 Air、M5 Max MacBook Pro 和 M6 Mac Mini 上已可日常使用，深度睡眠和电池表现良好，但 M3 机型的游戏性能仍有待优化，M6 上的体验也并非完全无痛。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「背景」** Aurora Silicon 是一个为 Apple Silicon Mac 提供 Linux 支持的项目，通过构建多个 Linux 发行版的安装器并适配内核与驱动，使 Mac 的显示屏、扬声器和 Wi-Fi 可用。此次公开测试版覆盖 M1 至 M6 芯片，而社区讨论中提到的 Omarchy 是其采用的 Linux 发行版基础。

**「对用户的影响」** 对于希望在不放弃 Apple 硬件的前提下运行 Linux 的用户，这一测试版提供了 M1-M6 机型的可选路径，但社区反馈显示不同芯片代际的成熟度并不一致：M3 机型的游戏性能仍不理想，M6 用户也遇到过需要绕过显示和 GPU 问题的情况。由于项目以 Omarchy 为基础，部分用户明确表示会等待其他分支或替代方案，而不是直接采用。

**「社区讨论」** 有用户报告在 M1 Air、M4 Air、M5 Max MacBook Pro 上运行数月后认为已可日常使用，另一位 M6 Mac Mini 用户则表示初期并不顺利，但修复速度很快、社区支持友好。争议集中在 Omarchy 基础上：有评论者表示不会使用任何以 Omarchy 为底层的项目，也有人认为 Omarchy 提高了硬件支持标准，并批评 Asahi Linux 对 LLM 代码的限制可能使其落后。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://appleinsider.com/articles/26/12/22/aurora-silicon-beta-brings-linux-to-every-apple-silicon-generation">Aurora Silicon beta brings Linux to all Apple Silicon variants</a></li>
<li><a href="https://omarchy.org/">Omarchy - Beautiful, fun &amp; agentic Linux by DHH</a></li>

</ul>
</details>

**标签**: `#linux`, `#apple-silicon`, `#arm`, `#open-source`, `#hardware-support`

---

<a id="item-tech-news-4"></a>
### [Mistral 推出 Discovery 科学 AI 计划](https://mistral.ai/news/mistral-discovery/) ⭐️ 7.0/10

Mistral 宣布推出名为 Discovery 的前沿 AI 科学计划，与 CNRS、INRIA、多所大学、CERN、ASML 和 Samsung 等学术及产业伙伴合作，目标是开发面向科学与工业的研究工具，并让这些领域最难的问题反哺其模型研究。所给材料主要是公告框架，未提供模型规格、基准测试或独立评估，因此该计划的实际技术能力尚无法核实。

hackernews · notfried · 12月22日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=51008586)

**「背景」** Mistral 此次推出的是名为 Discovery 的研究团队，定位为通过开放、主权和前沿 AI 模型推进科学发现，并与 CNRS、INRIA、高校、CERN、ASML 和三星等机构合作。社区评论将其与 OpenAI 的 Voyager 合作计划相比较，认为两者都面向科研与产业伙伴，但 Mistral 强调开放权重和欧洲主权定位。

**「对科研用户的影响」** Mistral 表示 Discovery 将产出与物理、化学和数学领域科学家共同构建的开放模型、数据集和工具，因此相关领域的研究者可能获得可复用的开放资源，而不只是商业 API 访问。不过，公告未给出模型规格、基准或发布时间，目前无法据此判断这些资源何时可用或是否适合具体研究任务。

**「社区讨论」** 有评论者表示正在测试 Mistral 的新 nano 版本，并将其视为 Qwen 3.8 Flash Next 的替代选择，认为 Mistral 的价值在于提供美中两大阵营之外的开放权重选项。另有评论者认为 Discovery 与 OpenAI 的 Voyager 计划相似，区别可能主要在公众信任度，实际效果仍有待观察。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery : Open Science Research Team | Mistral</a></li>
<li><a href="https://news.ycombinator.com/item?id=51008586">Mistral Discovery : Frontier AI in the hands of scientists | Hacker News</a></li>
<li><a href="https://bige.si/en/news/openai-voyager/">OpenAI launches Voyager , giving select enterprises and researchers ...</a></li>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery : Open Science Research Team | Mistral</a></li>

</ul>
</details>

**标签**: `#Mistral`, `#AI for science`, `#frontier models`, `#open weights`, `#research partnerships`

---

<a id="item-tech-news-5"></a>
### [Anthropic 发布密码学可验证下界研究笔记仓库](https://github.com/anthropics/crypto-notes) ⭐️ 7.0/10

Anthropic 在 GitHub 上发布了 crypto-notes 仓库，收录关于密码函数可验证下界的研究笔记，其中包括无状态哈希签名验证工作量的渐近下界证明，以及对 SPHINCS+ 风格签名设备向主机发送字节数的界。仓库中的示例被描述为对实际密码学而言过弱，且索引文件较为简陋，因此目前更适合作为研究参考而非可直接使用的密码学成果。

hackernews · madars · 12月22日 19:56 · [社区讨论](https://news.ycombinator.com/item?id=51012335)

**「背景」** 该仓库收录的是与密码学研究相关的粗略笔记和工作思路，而非经过同行评审的论文或可直接部署的密码方案。评论者指出，其中一则笔记证明了无状态哈希签名验证工作量的渐近下界，并针对查询由输入固定的验证者给出了签名长度的下界，同时以字节为单位约束了 SPHINCS+ 风格签名设备需发送给主机的数据量。

**「社区讨论」** 有评论者指出，笔记中的示例在加密与破解所需门数之间仅相差 log\(n\)^c 因子，因此对实际密码学而言过弱；另有评论者提到仓库自带的索引过于简陋，并自行用 Gemini 生成了可全文搜索的索引。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/anthropics/crypto-notes">GitHub - anthropics/ crypto - notes · GitHub</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#AI for math`, `#formal verification`, `#research`, `#open source`

---

<a id="item-tech-news-6"></a>
### [日本团队实现室温无催化剂将空气二氧化碳制成可回收塑料](https://www.solidot.org/story?sid=86234) ⭐️ 7.0/10

日本化学家 Takuzo Aida 领导的团队在《科学》发表研究，报告了一种无需催化剂、加热或加压的室温反应，可在几秒钟内直接利用空气中的二氧化碳合成塑料。该材料由胺和胍两类含氮分子通过盐桥静电相互作用结合而成；废弃后经简单浸泡处理，其中固定的二氧化碳可转化为石灰石。研究同时指出，这种塑料强度较低、容易断裂，目前还无法取代现有塑料。

rss · Solidot · 12月22日 16:47

**「背景」** 胺类化合物与二氧化碳反应的能力早已被用于从工业废气中捕集二氧化碳，而将二氧化碳作为塑料原料的思路可追溯到 1972 年 Shohei Inoue 合成聚碳酸酯的工作。半个多世纪后，二氧化碳在塑料生产中的应用仍然有限，这项研究尝试用胺与胍两种含氮分子在室温下直接利用空气中的二氧化碳。

**「应用限制」** 该路线把碳捕集与塑料合成合并为一步，并提供了将材料中碳回收为石灰石的处置路径；但受限于低强度和脆性，现阶段更适合作为材料研究方向的验证，而非现有塑料的直接替代品。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arstechnica.com/science/2026/12/chemists-turn-carbon-dioxide-from-the-air-into-recyclable-plastic/">Chemists turn carbon dioxide from the air into recyclable plastic</a></li>

</ul>
</details>

**标签**: `#materials science`, `#carbon capture`, `#plastics recycling`, `#chemistry research`, `#sustainability`

---

<a id="item-tech-news-7"></a>
### [OpenRouter 推出“Verified ZDR”零数据保留认证](https://openrouter.ai/blog/announcements/verified-zdr/) ⭐️ 6.0/10

OpenRouter 宣布推出“Verified ZDR”标识，用于标记承诺零数据保留（ZDR）的模型提供商，帮助用户在多提供商路由 LLM 请求时识别可信对象。该公告未提供独立验证结果，社区讨论则质疑自动 CSAM 筛查和请求路由的地理位置不透明可能削弱这一保证。

hackernews · Seattle3503 · 12月22日 20:33 · [社区讨论](https://news.ycombinator.com/item?id=51012951)

**「背景」** OpenRouter 此前已提供零数据保留（ZDR）路由设置，允许用户全局、按模型组、按护栏或按单次请求限制流量只发往声明采用 ZDR 的端点；其文档同时说明，OpenRouter 会记录并依据该标记路由，但不会独立核实上游供应商的合同履约情况，且 CSAM 筛查属于例外。此次“Verified ZDR”是在这一既有机制上增加验证标识，而社区讨论的焦点正是自动 CSAM 筛查和路由透明度是否仍与严格零保留相容。

**「对用户的影响」** 依赖 ZDR 路由的用户需要留意，OpenRouter 的 ZDR 文档说明，在 ZDR 生效时输出会以内联方式返回，图像为 b64\_json、语音为原始音频流，因此客户端不能假定仍会拿到可下载的存储链接。社区评论还指出，自动 CSAM 筛查可能使严格零留存难以成立，且请求的地理路由不透明，用户在选择供应商前应核实这些条件。

**「社区讨论」** 有评论者指出，自动 CSAM 检测器容易误报，因此严格意义上并非 ZDR；也有人认为该标识解决了自己此前手动维护可信 ZDR 提供商名单的问题。另有评论提到 OpenRouter 未明确说明请求被路由到哪个地理区域，并建议改用基于可信执行环境（TEE）的提供商。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/docs/guides/features/zdr">Zero Data Retention - How OpenRouter gives you control over your...</a></li>
<li><a href="https://openrouter.ai/docs/guides/features/zdr">Zero Data Retention - How OpenRouter gives you control over your...</a></li>
<li><a href="https://openrouter.ai/docs/guides/features/zdr">Zero Data Retention - How OpenRouter gives you control over your...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51012951">OpenRouter Introduces &quot; Verified ZDR &quot; | Hacker News</a></li>

</ul>
</details>

**标签**: `#LLM infrastructure`, `#privacy`, `#data retention`, `#API routing`, `#open source`

---

<a id="item-tech-news-8"></a>
### [研究称 AI 或使 2040 年累计碳排放最高增 11%](https://skepticalscience.com/ai-worse-for-climate.html) ⭐️ 6.0/10

Skeptical Science 的一篇文章及 Hacker News 讨论聚焦于《Nature Climate Change》的一项建模研究：该研究估计，到 2040 年，AI 可能使全球累计二氧化碳排放相对无 AI 影响的基线高出最多 11%，也可能低 1.4%，具体取决于 AI 的增长速度和政策干预。评论者指出，文章标题“AI 对气候的影响比此前所知更糟”夸大了这一条件性区间，因为论文本身给出的范围同时包含排放下降的情形。另有评论认为，该研究还纳入了间接效应，例如 AI 工具被用于提高油气开采效率，而不只是数据中心自身的用电。

hackernews · lurtbancaster · 12月22日 21:02 · [社区讨论](https://news.ycombinator.com/item?id=51013474)

**「研究背景」** 该研究采用情景建模，将 AI 对能源消耗、经济增长及化石燃料行业效率等直接和间接影响纳入测算，并与无 AI 影响的基线比较。结果显示，到 2040 年累计全球二氧化碳排放可能比基线高 11%，也可能低 1.4%，具体取决于 AI 增长速度和气候政策干预力度。

**「社区讨论」** 多位评论者认为标题具有误导性，并引用论文原文强调结果取决于 AI 增长与政策干预；也有人指出，标题容易让人以为讨论仅涉及数据中心用电，而研究实际包含油气行业效率提升等二阶效应。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://phys.org/news/2026-12-ai-global-emissions.html">AI could increase global emissions by 11 % by 2040 , study finds</a></li>

</ul>
</details>

**标签**: `#AI energy use`, `#climate impact`, `#data centers`, `#science communication`, `#policy`

---

<a id="item-tech-news-9"></a>
### [Blood 语言：函数显式声明所用服务](https://github.com/anomalyco/blood) ⭐️ 6.0/10

Blood 是一个新的编程语言项目，其函数需要显式列出所使用的服务，例如文件系统或时钟。项目目前处于早期阶段，尚无来源内容可核实其具体版本、实现状态或采用情况。

hackernews · closetheloopdev · 12月22日 20:37 · [社区讨论](https://news.ycombinator.com/item?id=51013015)

**「背景」** Blood 是一个安全系统编程语言项目，其仓库将其描述为具备零 unsafe、类型化效应、所有权与值语义以及自举编译器。当前讨论中的“函数声明所用服务”正是这一类型化效应设计的具体体现。

**「社区讨论」** 有评论者认为该设计类似“染色函数”问题：声明使用文件系统的函数只能调用使用服务子集的函数，而用户提供的回调、钩子或接口实现可能绕过这一限制。也有评论者表示，尽管对“vibecoded”语言感到疲劳，Blood 仍包含其认为新语言必备的若干特性，并愿意尝试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/anomalyco/blood">GitHub - anomalyco / blood : A safe systems programming language ...</a></li>

</ul>
</details>

**标签**: `#programming languages`, `#effect systems`, `#capability security`, `#open source`, `#compilers`

---

<a id="item-tech-news-10"></a>
### [Meta 被控通过 BitTorrent 上传 82 TiB 盗版电子书](https://www.solidot.org/story?sid=86230) ⭐️ 6.0/10

图书作者和出版商在最新法庭文件中指控，Meta 通过 BitTorrent 从影子图书馆安娜的档案（Anna&\#x27;s Archive）下载了 333 TiB 盗版电子书，并在 2022 年 10 月至 2024 年 6 月的 21 个月间做种上传了 82 TiB 数据。原告称这是美国历史上已知规模最大的未经授权受版权保护作品文件共享行为，并称 Meta 一度动用逾 2000 台 AWS 服务器从事 torrenting。原告认为 Meta 除直接侵权外还通过做种协助侵权，应承担相应法律责任；Meta 需在 1 月 12 日前作出回应。上述均为原告在法庭动议中的指控，尚未经法院认定。

rss · Solidot · 12月22日 07:47

**「背景」** 安娜的档案（Anna&\#x27;s Archive）是 2022 年上线的影子图书馆搜索引擎，索引 Z-Library、Sci-Hub 和 Library Genesis 的记录，并引导用户前往第三方来源获取文件。原告在动议中称，Meta 在 2022 年 10 月至 2024 年 6 月间通过 BitTorrent 下载了 333 TiB 盗版电子书并做种上传 82 TiB，一度动用逾 2000 台 AWS 服务器；Meta 需在 1 月 12 日前回应。

**「法律影响」** 若指控成立，Meta 将面临直接侵权与协助侵权的双重责任主张，而做种上传这一行为正是原告主张协助侵权的关键。Meta 须在 1 月 12 日前回应，其答辩将决定这些指控能否进入实质审理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>

</ul>
</details>

**标签**: `#copyright`, `#AI training data`, `#Meta`, `#piracy`, `#legal`

---