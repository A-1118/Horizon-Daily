---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 20 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [Asahi Linux 7.4 进展报告详述 Apple Silicon 驱动逆向工程](#item-tech-news-1) ⭐️ 8.0/10
2. [SHA-512 缩减轮碰撞攻击推进至 38 步](#item-tech-news-2) ⭐️ 7.0/10
3. [JSON Huang：用前缀和与单子状态机在 GPU 上解析 JSON](#item-tech-news-3) ⭐️ 7.0/10
4. [dav1d 1.6.0 改进线程调度，减少空闲唤醒](#item-tech-news-4) ⭐️ 7.0/10
5. [评论文章：限制前沿 AI 访问或加剧研究能力集中](#item-tech-news-5) ⭐️ 6.0/10
6. [Nvidia AI 芯片占全球 EUV 产能 6–9%](#item-tech-news-6) ⭐️ 6.0/10
7. [用静态站点生成器发布只读 Git 仓库](#item-tech-news-7) ⭐️ 6.0/10
8. [Willison 呼应 Ronacher：开源社区需参与智能体工程讨论](#item-tech-news-8) ⭐️ 6.0/10
9. [EZTV 种子链接遭篡改，电视节目文件被替换为 Windows 恶意程序](#item-tech-news-9) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 进展报告详述 Apple Silicon 驱动逆向工程](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布 7.4 进展报告，记录了针对 Apple Silicon 硬件的持续逆向工程与驱动开发工作。报告详细拆解了 Apple 触控板的工作机制，包括 Taptic Engine 如何通过电磁感应驱动弹簧配重，并利用精确计时的振动使波前在触控板表面特定位置相长干涉。报告还涉及音频采样率处理等硬件细节，但未提供具体版本号、支持设备列表或发布时间表。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是面向 Apple Silicon Mac 的 Linux 移植项目，其进展报告通常记录触控板、音频等硬件驱动的逆向工程与实现细节。本期 7.4 报告延续这一系列，重点介绍触控板 Taptic Engine 与音频采样率处理等工作。

**「社区讨论」** 评论者普遍赞赏报告的技术深度，有人称其对 Apple 触控板的拆解比此前见过的任何资料都更深入，也有人特别提到音频采样率部分所需的逆向工程知识。一位使用 NixOS 的 M1 Pro 用户表示更偏好 Asahi Linux，但另一位用户表示在 Touch ID 获得支持前会暂缓安装。

**标签**: `#Linux`, `#Apple Silicon`, `#reverse engineering`, `#hardware drivers`, `#open source`

---

<a id="item-tech-news-2"></a>
### [SHA-512 缩减轮碰撞攻击推进至 38 步](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

清华大学两位研究人员发表论文，评估了 SHA-512 在减少迭代轮次时的碰撞攻击可行性。SHA-512 标准为 80 轮，此前研究已覆盖 36 轮，新研究考察了 37、38 和 39 轮：37 轮和 38 轮可实现实际碰撞攻击，39 轮仍不可行，但研究降低了其理论攻击复杂度。作者利用消息差分结构、布尔可满足性特征搜索和提前终止筛选等技术降低复杂度，并称方法可适用于 38 至 39 轮的 SHA-256。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 是 NIST SHA-2 哈希家族中的 64 位成员，标准算法执行 80 轮迭代。此前针对 SHA-512 的碰撞攻击研究已达到 36 轮，而清华大学研究人员的新论文将实际可行的碰撞攻击推进到 37 和 38 轮，并评估了 39 轮。

**「实际影响」** 该结果针对的是缩减轮次的 SHA-512，而非完整的 80 轮函数，因此不构成对现行 SHA-512 或 SHA-256 部署的直接威胁；其价值在于推进对 SHA-2 结构安全余量的评估。

**「社区讨论」** 有评论者指出，完整 80 轮 SHA-512 尚未被攻破，但近两年缩减轮次攻击的进展显著，并提到 38 轮碰撞成本已从 2^99 降至 2^53.58；也有人提醒，已有针对 57 轮 SHA-512 的攻击，因此 38 轮结果距离实用仍很远。另有评论者建议在算法选择上倾向更大的密钥和内部状态，并询问论文为何使用“步”而非“轮”的术语。

<details><summary>参考链接</summary>
<ul>
<li>New Collision Attacks on SHA-512</li>
<li>Tsinghua team reports first practical 37- and 38-step SHA-512 collisions | MLQ.ai</li>

</ul>
</details>

**标签**: `#cryptography`, `#hash functions`, `#SHA-512`, `#cryptanalysis`, `#security research`

---

<a id="item-tech-news-3"></a>
### [JSON Huang：用前缀和与单子状态机在 GPU 上解析 JSON](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

这篇技术文章介绍了一种在 GPU 上解析 JSON 的算法，核心是用并行前缀和（parallel prefix sum）配合单子状态机（monadic state machine）完成解析。作者表示，该系列的目的是分享 GPU 解析 JSON 的底层算法，并顺带展示其项目 pleasant；他正在本地优化，目标是让该解析器在原始吞吐量和能效上都超过 simdjson，并用 graph.profile\(\) 观察计算图中各阶段的 GPU 耗时。作者也说明，针对 simdjson 的基准测试尚未完成，因此目前还没有可验证的性能对比结果。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** JSON 解析通常被视为串行、依赖上下文的处理过程，而并行前缀和可以把依赖前序结果的扫描操作改写成可并行执行的步骤，单子状态机则用于在并行扫描中携带解析状态。simdjson 是常见的 CPU 端 SIMD JSON 解析器，也是本文作者设定的对比目标。

**「实际影响」** 对系统工程师而言，这一思路的价值在于把 JSON 解析映射到 GPU 的并行扫描上，但评论指出小文档很可能被数据传输和启动开销抵消收益，真正值得关注的是大文件或批量数据下的性能阈值，尤其是解析结果能留在 GPU 上时。由于作者尚未给出包含数据传输成本的基准数据，目前还不能据此判断它相对 simdjson 的实际优势。

**「社区讨论」** 有评论者提到 StringZilla v6 的候选版本已在主分支提供 NVIDIA、AMD 和 Apple 的 GPU 后端以及 CPU SIMD 后端，并用于其 UStore 数据库引擎中把行式 JSON 文档暂存到 GPU 内存以做分析；另有评论者分享了在 Apple Metal 上用 gpu\_rg 与 ripgrep 对比搜索 256 个请求 ID 的实验，称在选择性负载下快 3.4–3.8 倍。也有读者认为前缀和与单子状态机的结合是很好的并行计算讲解，但强调缺少计入数据传输的测量。

**标签**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#SIMD`, `#systems engineering`

---

<a id="item-tech-news-4"></a>
### [dav1d 1.6.0 改进线程调度，减少空闲唤醒](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

dav1d 1.6.0（代号“Concorde”）发布，重点改进了 AV1 解码器的线程调度：此前线程领取任务后会唤醒另一个线程，后者往往抢锁、检查队列、发现无任务可做再睡回去，造成不必要的唤醒和锁竞争；新版本避免了这类空闲唤醒。dav1d 是 FFmpeg 等软件使用的 AV1 解码器，此次属于增量性能优化，而非新功能或新格式支持。

hackernews · ksec · 12月27日 06:48 · [社区讨论](https://news.ycombinator.com/item?id=51071146)

**「背景」** dav1d 是 VideoLAN 社区开发的 AV1 解码器，以体积小、速度快、可移植且正确性高为特点，FFmpeg 等软件用它解码 AV1。1.6.0 是“Concorde”系列的首个版本，其调度器重写针对的是 1.5.5 中线程取任务时唤醒其他线程、后者常因队列为空而空转的问题。

**「社区讨论」** 有评论者指出，这与 PostgreSQL 19 之前 LISTEN/NOTIFY 中“唤醒其他进程却无事可做”的问题属于同一类模式，说明该优化思路具有普遍性。另有评论者询问是否计划将类似改进扩展到 AV2，并认为 FFmpeg 采用 dav1d 解码 AV1 印证了其工程质量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://jbkempf.com/blog/2026/dav1d-1.6.0/">dav 1 d 1 . 6 . 0 Concorde | Jean-Baptiste Kempf</a></li>
<li><a href="https://news.ycombinator.com/item?id=51071146">Dav 1 d 1 . 6 . 0 Concorde | Hacker News</a></li>

</ul>
</details>

**标签**: `#AV1`, `#video codecs`, `#concurrency`, `#performance optimization`, `#open source`

---

<a id="item-tech-news-5"></a>
### [评论文章：限制前沿 AI 访问或加剧研究能力集中](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 6.0/10

Josh Strange 的评论文章认为，限制对前沿 AI 模型的访问可能把研究能力集中到少数公司手中，并以“抽梯子”比喻这种趋势。文章还讨论了法律与正义的关系，主张社会不应把“没有犯罪”本身当作目标。该文在 Hacker News 上获得 871 分和约 400 条评论，但所提供材料中没有文章正文，因此无法核实其具体论据或所引用的政策细节。

hackernews · joshstrange · 12月27日 15:02 · [社区讨论](https://news.ycombinator.com/item?id=51074546)

**「背景」** 前沿模型通常由少数公司训练并通过 API 或受限许可提供，而开放权重模型允许外部研究者自行下载和运行。围绕开放与受限访问的争论，核心在于谁能够使用这些模型开展研究，以及这种访问条件会如何影响独立研究者的工作。

**「社区讨论」** 有评论者以陶哲轩向开放模型提问数学问题的截图为例，担心未来只有少数美国公司的特定部门才能开展研究；也有人反驳“抽梯子”的类比，指出 OpenAI、Anthropic 等公司并非依靠 LLM 才建立起最初的模型，而是基于公开可得的开源研究和代码。另有评论者认为文章隐含的平等目标不现实，主张把“独立”而非“平等”作为更可行的目标，例如减少对 Google 的依赖比与 Google 竞争更容易。

**标签**: `#AI policy`, `#open access`, `#AI industry`, `#ethics`, `#community discussion`

---

<a id="item-tech-news-6"></a>
### [Nvidia AI 芯片占全球 EUV 产能 6–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 6.0/10

Epoch AI 的数据显示，Nvidia 的 AI 芯片目前消耗全球 EUV 光刻产能的 6–9%，而 2023 年这一比例约为 1%。该数据来自一篇数据洞察文章，并非技术深度分析，因此具体测算口径和误差范围未在现有材料中说明。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** EUV（极紫外光刻）是量产先进制程芯片的关键工艺，其设备产能长期被视为高端芯片制造的稀缺资源。Epoch AI 的估算显示，英伟达 AI 芯片占全球 EUV 产能的比例已从 2023 年的约 1% 升至 2026 年的 6–9%，这一变化使 AI 芯片需求与全球光刻产能分配之间的关系更受关注。

**「供应链影响」** EUV 产能份额上升意味着 Nvidia 的 AI 芯片产出更直接地受制于极紫外光刻设备的可用产能，而该设备由单一供应商 ASML 提供。

**「社区讨论」** 有评论者认为，仅一家荷兰公司掌握 EUV 技术是供应链的脆弱点，理论上可能通过打击单一公司来拖慢 AI 发展；也有人质疑其余 91% 的 EUV 产能被哪些产品占用，并猜测主要是 CPU、GPU 和比特币矿机。

<details><summary>参考链接</summary>
<ul>
<li>Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% in 2023</li>
<li>Epoch AI on X</li>

</ul>
</details>

**标签**: `#AI hardware`, `#semiconductor manufacturing`, `#EUV lithography`, `#supply chain`, `#Nvidia`

---

<a id="item-tech-news-7"></a>
### [用静态站点生成器发布只读 Git 仓库](https://simonwillison.net/2026/Dec/27/git-repos-static/) ⭐️ 6.0/10

Simon Willison 推荐了 Alex Chan 的项目：Alex Chan 将公开项目从 GitHub 迁移到自建静态托管，利用 Git 的“dumb protocol”（哑协议）通过 HTTP 静态文件提供仓库的只读副本。该方式适合以静态站点生成器发布公开 Git 仓库，但源文未给出具体实现细节或性能数据。

rss · Simon Willison · 12月27日 12:25

**「背景」** Git 的哑协议允许客户端直接从普通 HTTP 静态文件读取仓库对象，因此无需运行 Git 服务器进程即可提供只读访问。

**标签**: `#git`, `#static-site-generators`, `#self-hosting`, `#open-source`, `#web-hosting`

---

<a id="item-tech-news-8"></a>
### [Willison 呼应 Ronacher：开源社区需参与智能体工程讨论](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 6.0/10

Simon Willison 在年终博文中推荐了 Armin Ronacher 的年度回顾《Endings and Beginnings》，该文讨论智能体工程（agentic engineering）的现状与下一步方向。Willison 认同 Ronacher 的担忧：选择退出这一新范式的资深开发者，恰恰是开源社区最需要的声音和经验来源。Ronacher 在文中指出，Python、Rust、JavaScript 等社区都将受到冲击，并认为开源与自由软件运动争取自由许可软件的目标虽已实现，但如今环境已变为大语言模型在开放信息上训练、而先行公司却在关闭大门。

rss · Simon Willison · 12月27日 11:54

**「背景」** 智能体工程指借助能自主执行多步任务的 AI 编码代理来开发软件，这一实践正在改变开发者编写和维护代码的方式。Ronacher 的年度回顾将这一变化置于开源社区的历史脉络中：过去社区为自由许可软件而斗争，如今则面临模型训练数据与商业闭源之间的新张力。

**「影响」** 对开源维护者和资深开发者而言，这一讨论指向一个具体风险：如果最有经验的人不参与智能体工程的实践与规范讨论，社区在工具选择、许可和协作方式上可能缺少必要的引导。Willison 的转发意在鼓励这些声音加入对话，而非退出。

**标签**: `#agentic engineering`, `#open source`, `#AI industry commentary`, `#software engineering culture`

---

<a id="item-tech-news-9"></a>
### [EZTV 种子链接遭篡改，电视节目文件被替换为 Windows 恶意程序](https://www.solidot.org/story?sid=86266) ⭐️ 6.0/10

EZTV 被黑客入侵，其托管的种子文件磁力链接被篡改，指向恶意 .zip 文件，基本上所有电视节目文件都受到影响。该 .zip 包含一个 Windows 程序和一个 readme 文件；VirusTotal 的自动化分析显示，其中隐藏的代码会从远程服务器下载并运行第二个文件，但该文件的具体用途尚不清楚。大部分安全软件目前尚未能正确识别该 .zip 为恶意程序。Vimm’s Lair、Ziperto 等下载站近期也遭到类似攻击，攻击者被认为使用了 ARTEX 等自动化工具。

rss · Solidot · 12月27日 09:47

**「背景」** EZTV 是提供电视节目种子和磁力链接的下载站，用户通常通过其页面获取磁力链接，再由 BT 客户端下载文件。此次事件中，被篡改的正是这些磁力链接，使其指向恶意 .zip 文件而非电视节目。

**「影响与应对」** 从 EZTV 下载电视节目种子的 Windows 用户应避免运行压缩包内的程序，并重新检查已下载文件；由于多数安全软件尚未正确识别该恶意 .zip，仅依赖常规杀毒扫描可能无法发现风险。

**标签**: `#security`, `#malware`, `#piracy-sites`, `#supply-chain`, `#incident-report`

---