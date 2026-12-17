---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 18 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [iOS 相机权限绕过：点“不允许”后应用仍可访问相机](#item-tech-news-1) ⭐️ 8.0/10
2. [Google 发布网络安全导向的 Gemini Titanium 模型](#item-tech-news-2) ⭐️ 7.0/10
3. [Google 发布 Gemini Live 1 与 Gemini Live Duplex 1 语音代理模型](#item-tech-news-3) ⭐️ 7.0/10
4. [Redis 确认安全事件：26 个客户数据库的 8.4 MB 备份被窃取](#item-tech-news-4) ⭐️ 7.0/10
5. [Xorg-Server 26.1.0 发布，旧版 NVIDIA 驱动兼容性受关注](#item-tech-news-5) ⭐️ 7.0/10
6. [AI 辅助是否削弱了数十年问题解决研究](#item-tech-news-6) ⭐️ 7.0/10
7. [Anna&\#x27;s Archive 关停引发讨论：资源价值与种子保存](#item-tech-news-7) ⭐️ 6.0/10
8. [Meta 发布低参数模型 Muse Ember 1.1](#item-tech-news-8) ⭐️ 6.0/10
9. [Opensky：OpenAI Skydive 的开源替代项目](#item-tech-news-9) ⭐️ 6.0/10
10. [Own Your Phone Initiative 呼吁加强手机用户控制权](#item-tech-news-10) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [iOS 相机权限绕过：点“不允许”后应用仍可访问相机](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

一名安全研究员记录了 iOS 上的相机权限绕过问题：用户点击“不允许”后，应用仍能访问相机。该问题编号为 CVE-2026-86990，苹果已在 2026 年 10 月 26 日发布的 iOS 与 iPadOS 27.2、26.7.2、18.7.11，macOS 27.2、26.7.2，以及 visionOS 27.2 中修复。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「背景」** 苹果将 CVE-2026-86990 描述为一项访问问题，恶意应用可能绕过用户授权访问摄像头；相关修复已随 iOS 27.2、26.7.2 和 18.7.11 等系统版本发布。苹果的 Secure Exclaves 文档则说明，iPhone 18 Pro、iPhone 18 Pro Max 和 iPhone Duo 使用硬件保护屏幕上的摄像头与麦克风指示器，这为讨论指示器是否由硬件强制提供了背景。

**「影响与应对」** 运行受影响版本的用户应升级到上述修复版本；由于该问题涉及相机权限提示被绕过，未升级设备上的应用可能在用户拒绝授权后仍访问相机。

**「社区讨论」** 有评论者称，在 iOS 上给相机应用设置使用时限后，绿色指示点仍会出现，并回忆其在苹果 FaceTime 团队工作时，显示绿色指示点的权限由使用相机的应用自身控制。另有评论者指出，相机指示点并非硬件驱动，并称只有 iPhone 18 和 Duo 通过 Secure Exclaves 强制实现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://valtersit.com/cve/CVE-2026-86990">CVE - 2026 - 86990 | Apple | Valters IT Hub</a></li>
<li><a href="https://sqmagazine.co.uk/apple-coregraphics-zero-day-old-iphones-ios/">Apple Fixes Camera Access Flaw With iOS 18.7.11 Update</a></li>
<li>Secure Exclaves and Ambient Sensing - Apple Security Research</li>

</ul>
</details>

**标签**: `#iOS security`, `#privacy`, `#vulnerability disclosure`, `#Apple`, `#permissions`

---

<a id="item-tech-news-2"></a>
### [Google 发布网络安全导向的 Gemini Titanium 模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

Google 宣布推出面向网络安全场景的 Gemini 模型 Gemini Titanium。现有材料主要来自官方公告的表述和社区讨论，未提供具体技术细节、基准测试结果或明确的可用性条件。

hackernews · acossta · 12月16日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50921547)

**「背景」** Google 将 Gemini Titanium 定位为面向漏洞发现、修补和红队测试的前沿网络安全模型，并称其通过 Google Cloud 上的 Fairwind Beacon 提供，采用严格受限的访问方式。此前，Google 已推出面向安全场景的 Gemini 模型，但此次发布把重点放在更专门的网络安全能力上。

**「社区讨论」** 有评论者质疑将逆向工程列为比渗透测试更危险的做法，认为快速分析恶意脚本和可执行文件对防御方很重要，并希望公告只是措辞问题。另有评论者担心这类模型通过申请和审查限制访问，主要面向大型成熟组织，小型团队难以判断是否值得跟进；也有人对模型命名方式提出批评。

<details><summary>参考链接</summary>
<ul>
<li>Advancing frontier cyber defense with Gemini Titanium - Google Blog</li>
<li>Gemini Titanium cybersecurity model on google cloud - Facebook</li>

</ul>
</details>

**标签**: `#AI security`, `#Gemini`, `#cybersecurity`, `#model access`, `#dual-use risk`

---

<a id="item-tech-news-3"></a>
### [Google 发布 Gemini Live 1 与 Gemini Live Duplex 1 语音代理模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google 宣布推出 Gemini Live 1 和 Gemini Live Duplex 1，为语音代理 API 增加实时双工音视频交互、异步工具调用和 Google Search grounding。Gemini Live Duplex 1（gemini-live-duplex-1）可在 Google AI Studio 中试用，也可通过 WebRTC 和 WebSocket 的 Live Interactions API 构建；Gemini Live 1（gemini-live-1）面向生产环境语音代理，可在 Google AI Studio 和 Gemini API 中升级使用。Google 同时提供了开发者文档、模型对比指南和定价信息。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「背景」** Google 此次同时推出两款实时语音模型：Gemini Live Duplex 1 被描述为首个全双工模型，可同时看、听、说；Gemini Live 1 则是面向生产环境的升级版实时语音模型，覆盖 70 多种语言。两者建立在同一套低延迟音视频对话基础之上，分别面向 AI Studio 中的试用与 WebRTC/WebSocket 的 Live Interactions API 开发，以及现有语音代理的升级。

**「社区反馈」** 有用户报告在 AI Studio 中试用 Gemini Live Duplex 1 几分钟后音频开始滞后，屏幕文字转录始终最新，导致阅读内容领先于听到的内容，并希望这是 AI Studio 的界面问题而非模型本身的问题。另有用户试用 Gemini Live 1 后表示体验良好，也有人讨论 Google 与 OpenAI 在同时处理音频、文本和视频方面的进展。

<details><summary>参考链接</summary>
<ul>
<li>Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1</li>
<li>Google Launches Gemini Live Duplex 1, First Full-Duplex Model | AI Weekly</li>
<li>Google on X: &quot;Meet Gemini Live Duplex 1, our first full-duplex model that can see, listen, and talk at the same time. It launches alongside Gemini Live 1, our upgraded real-time voice model across 70+ languages, taking #1 and #3 on @ArtificialAnlys&#x27;s Speech-to-Speech Index 🧵&quot; / X</li>

</ul>
</details>

**标签**: `#Gemini`, `#multimodal AI`, `#voice agents`, `#realtime APIs`, `#Google`

---

<a id="item-tech-news-4"></a>
### [Redis 确认安全事件：26 个客户数据库的 8.4 MB 备份被窃取](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis 确认发生安全事件，26 个客户数据库的备份被窃取，外泄数据量为 8.4 MB。Redis 在官方博客中披露了此次事件，但现有材料未说明入侵的根本原因、受影响客户范围或补救措施。

hackernews · wondersky · 12月16日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**「事件背景」** Redis 已确认此次入侵涉及 26 个客户数据库的 8.4 MB 备份数据被窃取。此前有报道称，攻击者利用被窃取的访问密钥获取了这些数据，并注入了恶意 GitHub 工作流；Redis 的官方披露则确认了数据外泄的规模与受影响数据库数量。

**「影响与关注点」** 使用 Redis 托管服务的客户应关注官方后续通报，以确认自身数据库是否在受影响之列；在根因和修复细节公布前，仅凭当前披露无法判断是否需要轮换凭据或采取其他补救措施。

**「社区讨论」** 有评论者认为，8.4 MB 的外泄规模提示访问令牌可能需要按数据量进一步限制权限，例如让临时令牌只能读取预期的小范围数据，而不是下载全部历史数据，但也承认实现起来更复杂。另有评论者称赞 Redis 披露事件的清晰度与透明度，并有人质疑为何不自行托管 Redis。

<details><summary>参考链接</summary>
<ul>
<li>Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting Linux Package-Signing Key</li>
<li>Redis confirms GitHub token breach: 8.4 MB taken from 26 ...</li>
<li>Redis confirms attacker stole 8.4 MB from 26 databases, injected malicious GitHub workflows — The Factum</li>

</ul>
</details>

**标签**: `#security`, `#redis`, `#databases`, `#access-control`, `#incident-response`

---

<a id="item-tech-news-5"></a>
### [Xorg-Server 26.1.0 发布，旧版 NVIDIA 驱动兼容性受关注](https://lists.x.org/archives/xorg-announce/2026-December/003775.html) ⭐️ 7.0/10

Xorg-Server 26.1.0 已发布。社区讨论指出，该版本似乎破坏了与旧版专有 NVIDIA 驱动（如 470xx、390xx 系列）的二进制兼容性，因此依赖这些驱动的硬件用户可能需要考虑 XLibre 分支。另有评论提到，XQuartz 2.8.7 及 2.9.0 beta1 似乎基于 xorg-server 26.1 分支。

hackernews · marmight · 12月16日 19:55 · [社区讨论](https://news.ycombinator.com/item?id=50925118)

**「背景」** Xorg-Server 是 Linux 等系统上传统的 X11 显示服务器，许多桌面环境和图形应用仍依赖它。社区评论指出，26.1.0 似乎破坏了与 470xx、390xx 等旧版 NVIDIA 专有驱动的二进制兼容性，因此需要这些驱动的 Kepler 及更早硬件用户可能要考虑 XLibre 分支。

**「兼容性影响」** 社区评论指出，Xorg-Server 26.1.0 可能破坏与旧版专有 NVIDIA 驱动（如 470xx、390xx 系列）的二进制兼容性；依赖这些驱动的 Kepler 及更早硬件用户可考虑 XLibre 分支。XLibre 是 X.Org Server 的配置兼容替代分支，但该建议来自社区讨论，并非官方兼容性声明。

**「社区讨论」** 有评论者认为，需要旧版 NVIDIA 驱动的 Kepler 及更早硬件用户可考虑 XLibre 分支；也有人认为 XLibre 长期可能取代 Xorg，但目前 xorg-server 对许多人仍可用。另有评论者希望 X 服务器增加透明度和调试友好性，因为 startx 失败时排查 xorg 日志较为繁琐。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wiki.archlinux.org/title/Xlibre">XLibre - ArchWiki</a></li>

</ul>
</details>

**标签**: `#xorg`, `#linux`, `#graphics`, `#nvidia-drivers`, `#open-source`

---

<a id="item-tech-news-6"></a>
### [AI 辅助是否削弱了数十年问题解决研究](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

fast.ai 的一篇评论文章认为，AI 辅助可能削弱数十年来关于有效问题解决的研究成果，并引发社区对 AI 应自动化还是协作完成“识别正确问题”的争论。文章讨论的是研究与实践方法，而非已发布的技术能力或实测结果；所给材料未包含正文，具体论证细节无法核实。

hackernews · eigenBasis · 12月16日 16:23 · [社区讨论](https://news.ycombinator.com/item?id=50921804)

**「背景」** fast.ai 的这篇文章是两篇系列文章的第一部分，作者 Rachel Thomas 认为当前 AI 的训练与使用方式与数十年来关于有效问题解决的研究相矛盾，并计划在第二部分讨论人类幸福感。文章援引艺术、工业设计和分子生物学等领域的研究，指出难点在于“发现问题”，即问题空间与解决方案空间共同演化，而当前模型主要被训练来求解定义明确的问题。

**「社区讨论」** 有评论者认为，若要求 AI 完全独立识别正确问题，目前效果不佳，但在人类主导问题定义并投入精力时，前沿模型可凭借背景知识帮助检验假设和验证概念。另有评论者指出，文章标题与正文论点相反：正文实际是在说这些研究实践暴露了当前 AI 构建与使用方式的缺陷，而非 AI 推翻了这些研究。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fast.ai/posts/2026-12-09-problem-finding/">AI Undermines Decades of Research on Effective Problem Solving</a></li>
<li><a href="https://www.fast.ai/">fast.ai—Making neural nets uncool again</a></li>
<li><a href="https://www.youtube.com/watch?v=DFNPTiokRj4">AI undermines decades of research on effective problem solving AI Undermines Decades of Research on Effective Problem ... AI undermines decades of research on effective problem solving AI undermines decades of research on effective problem ... AI Undermines Decades of Research on Effective Problem Solving</a></li>

</ul>
</details>

**标签**: `#AI`, `#problem-solving`, `#human-AI collaboration`, `#software engineering`, `#research methodology`

---

<a id="item-tech-news-7"></a>
### [Anna&\#x27;s Archive 关停引发讨论：资源价值与种子保存](https://annas-archive.gl/) ⭐️ 6.0/10

Hacker News 上一条题为“The end of Anna&\#x27;s Archive”的链接帖引发大量讨论，内容围绕该影子图书馆的关停、它对研究人员和公众的价值，以及保存其馆藏种子的实际困难。由于原帖没有提供正文，关停的具体原因、时间和官方声明均未在材料中说明。

hackernews · jarboot · 12月16日 18:58 · [社区讨论](https://news.ycombinator.com/item?id=50924202)

**「背景」** Anna&\#x27;s Archive 是 2022 年由化名 Anna 的运营者推出的影子图书馆搜索引擎，索引 Z-Library、Sci-Hub 和 Library Genesis 的记录，并引导用户前往第三方来源获取文件。其数据集以开放形式提供，可通过 torrent 批量镜像，站点也长期呼吁用户做种。

**「社区讨论」** 多位评论者认为该站对研究者和普通公众很有价值，但对其馆藏的持续保存表示担忧：有人指出种子分类不足，导致自己不愿托管旧色情杂志和漫画类材料；也有人称已投入约 1.1 万欧元购置二手服务器和 18 块 22TB 硬盘来下载并做种，每月电费约 100 欧元。另有评论者推荐 open-slum.org、Z-Library 和 Libgen 作为替代，并提到 WeLib 镜像了大部分馆藏并使用其代码库的分支。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>
<li><a href="https://annas-archive.gd/">Anna ’ s Archive : LibGen (Library Genesis), Sci-Hub, Z - Library in one...</a></li>

</ul>
</details>

**标签**: `#digital preservation`, `#shadow libraries`, `#torrents`, `#open access`, `#community discussion`

---

<a id="item-tech-news-8"></a>
### [Meta 发布低参数模型 Muse Ember 1.1](https://dev.meta.ai/models/muse-ember) ⭐️ 6.0/10

Meta 推出低参数模型 Muse Ember 1.1，社区讨论集中在成本效率、编码与安全任务表现。评论者称其编码表现与 DeepSeek Flash 大致相当，并提到发布后一周内曾提供不限量免费 token 使用。多位测试者认为 1.1 的成本约为 1.0 的一半，但并未明显更聪明，且提高推理投入有时会让小模型的输出变差。

hackernews · nthypes · 12月16日 20:31 · [社区讨论](https://news.ycombinator.com/item?id=50925648)

**「背景」** Muse Ember 1.1 是 Meta 轻量级 Muse Ember 系列的后续版本。外部报道显示，该模型于 12 月 8 日发布，并曾在 12 月 8 日至 15 日提供 0 美元入门定价；社区评论也提到这一周的免费使用期，以及 1.1 相比 1.0 成本约减半但能力提升有限。

**「对使用者的影响」** 对成本敏感的编码和安全测试场景，评论者报告 1.1 在相近能力下价格更低，适合作为高性价比选项；但若任务需要更强推理，测试者指出它仍不及 Haiku 的高投入模式或 DeepSeek Flash 1214，且增加 effort 可能降低输出质量，选型时需按任务验证。

**「社区讨论」** 有评论者认为 1.1 在低参数下能力突出，并引用此前对 1.0 的防御性与攻击性安全测试作为佐证；另一名测试者则给出横向对比，称其严格优于 Luna、与 Haiku/high 大致相当且便宜约 30 倍，但明显弱于 Haiku/xhigh 或 /max。也有评论质疑为何大型企业会采用这类小模型，并询问 Meta 如何获得 Box 等公司的背书。

<details><summary>参考链接</summary>
<ul>
<li>Meta launches updated small proprietary model Muse Ember 1.1, cutting per-task costs in half | VentureBeat</li>
<li>Meet Muse Ember 1.1, our new lightweight model for everyday coding and agent work. It ... - Facebook</li>
<li>Muse Ember 1.1 - API Pricing &amp; Providers - OpenRouter</li>

</ul>
</details>

**标签**: `#AI models`, `#model benchmarking`, `#cost efficiency`, `#coding assistants`, `#security`

---

<a id="item-tech-news-9"></a>
### [Opensky：OpenAI Skydive 的开源替代项目](https://github.com/saadkamal/opensky) ⭐️ 6.0/10

Opensky 是一个开源项目，定位为 OpenAI Skydive 的替代方案，并支持使用本地模型。社区讨论指出，其演示视频经过加速处理：文档称耗时 73 秒，而视频为 33 秒，且 AI 配音是后期加入的。评论还指出，项目宣称的毫秒级“延迟”仅指转录环节，整个流程仍是顺序执行的。项目在约两天内积累了 356 次提交，但代码质量尚未得到验证。

hackernews · alfanick · 12月16日 15:19 · [社区讨论](https://news.ycombinator.com/item?id=50920909)

**「背景」** OpenAI 的 Skydive 让 ChatGPT 实时查看并操作 Mac，用户可通过文字或语音指令引导其工作。Opensky 则定位为面向 macOS、Windows 和 Linux 的开源替代方案，支持通过 ChatGPT 或 Gemini Live 控制桌面，也可使用 Ollama 和 Whisper 离线运行。

**「对用户的影响」** 对关注数据隐私的用户而言，该项目提供了使用本地模型、避免将设备数据交给大型 AI 服务商的选项。但评估其性能时需注意，演示经过加速，且延迟数据不覆盖完整流水线。

**「社区讨论」** 有评论者认为，两天内出现 356 次非琐碎提交、且来自多名贡献者，说明开源社区推进速度很快，但代码质量仍待检验。另有从事无障碍与语音识别工作的用户表示，本地推理是采用此类工具的关键前提。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive - OpenAI</a></li>
<li>GitHub - saadkamal/opensky: The best open-source alternative to OpenAI Skydive for macOS, Windows and Linux. Control your desktop by voice or text with ChatGPT or Gemini Live, or run offline with Ollama and Whisper. · GitHub</li>

</ul>
</details>

**标签**: `#open-source`, `#speech-recognition`, `#AI`, `#local-inference`, `#OpenAI`

---

<a id="item-tech-news-10"></a>
### [Own Your Phone Initiative 呼吁加强手机用户控制权](https://www.ownyourphone.org/) ⭐️ 6.0/10

Own Your Phone Initiative 主张用户应在购机后对手机硬件和软件拥有更强的控制权，并呼吁保护用户行使这些控制权时不受应用和服务的歧视。该倡议目前是政策与倡导性声明，所提供材料未包含具体实施细节或已交付的技术能力。

hackernews · todsacerdoti · 12月16日 19:58 · [社区讨论](https://news.ycombinator.com/item?id=50925154)

**「背景」** 该倡议主张用户购买手机后应对设备上的代码执行拥有不低于厂商的控制权，并反对银行、公共服务和身份验证类应用排斥非出厂系统。相关讨论还提到，许多手机通过运营商分期融资，用户尚未付清全款，且部分日常必需应用缺乏适配第三方 Android 或 Linux 系统的动力。

**「社区讨论」** 评论者普遍支持该倡议，认为核心是“权力对称”（用户对售后代码执行的控制不应少于厂商）和“非歧视”（用户行使控制权时不应被应用和服务排斥）。也有人指出现实障碍：许多手机通过运营商分期付款，用户尚未完全拥有硬件；而车钥匙、网约车、停车等生活必需应用缺乏适配第三方 Android 或 Linux 系统的动力。

<details><summary>参考链接</summary>
<ul>
<li>They take your phone. We fight back. | Own Your Phone</li>
<li>Own Your Phone initiative · ZeroHour</li>
<li>&#x27;Own Your Phone&#x27;: An upcoming European Citizens Initiative demands a binding EU legislation guaranteeing bootloader unlocking and software freedom on all consumer devices - Divisions by zero</li>

</ul>
</details>

**标签**: `#device ownership`, `#open source`, `#digital rights`, `#mobile platforms`, `#policy`

---