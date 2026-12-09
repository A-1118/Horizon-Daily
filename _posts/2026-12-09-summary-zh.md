---
layout: default
title: "Horizon Summary: 2026-12-09 (ZH)"
date: 2026-12-09
lang: zh
---

> 从 30 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [Google 发布 Nano Banana 3 图像生成模型](#item-tech-news-1) ⭐️ 8.0/10
2. [HashiCorp 发布 CI 系统安全更新，社区报告相关入侵](#item-tech-news-2) ⭐️ 8.0/10
3. [Roman 太空望远镜发布首批七张图像](#item-tech-news-3) ⭐️ 8.0/10
4. [Niantic 展示旧金山城市级 3D 重建演示 Vega](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenRouter 发布《2026 年 AI 现状》报告](#item-tech-news-5) ⭐️ 7.0/10
6. [Knuth 讲座引发 AI 编程与形式化之争](#item-tech-news-6) ⭐️ 7.0/10
7. [加密研究限制 LLM 使用：一篇反对意见文章](#item-tech-news-7) ⭐️ 7.0/10
8. [欧盟被指以程序手段推进聊天监控](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic 更新使用政策，限制 Claude 用于密码分析](#item-tech-news-9) ⭐️ 7.0/10
10. [Earshot：把语音转文字模型压缩到浏览器本地运行](#item-tech-news-10) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Google 发布 Nano Banana 3 图像生成模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) ⭐️ 8.0/10

Google 在 Gemini 模型体系下发布了新的图像生成模型 Nano Banana 3。该消息在 Hacker News 上引发大量讨论，评论者分享了实际使用对比：有人称新模型能正确画出车辆拉链式合流示意图，而此前模型常画出车辆相撞的混乱场景；也有人搭建了与 2.1 版本逐项对比的投票应用，并指出新模型仍保留上一代的一些怪癖。一位 Google 员工展示了将透明图像生成与网页视差滚动结合的演示，但评论者认为除分层拆分外，部分更新更偏向工具或界面层面而非模型本身。

hackernews · ollin · 12月8日 17:03 · [社区讨论](https://news.ycombinator.com/item?id=50810966)

**「背景」** Nano Banana 是 Google 在 Gemini 体系下推出的图像生成与编辑模型系列，此前已有 Nano Banana 2.x 版本被用户用于日常生成任务。据社区评论，有用户曾用 Hydrogen 搭配 Nano Banana 2.x 生成示意图，结果并不理想，因此本次发布被拿来与上一代直接对比。Google 官方博客称 Nano Banana 3 是“迄今最强、最精确的图像模型”，支持编辑图像的局部区域以及将画面拆分为多个图层。

**「实际影响」** 对开发者而言，透明图像生成与视差滚动的组合演示表明该模型可被用于构建分层网页素材，但评论者指出这类分层能力与 ComfyUI 等开源工具早已具备的局部重绘功能存在重叠，实际增益仍需自行验证。

**「社区讨论」** 有评论者认为新模型在示意图等结构化场景上明显优于前代，但也有人通过并排对比应用指出其仍延续旧版怪癖，并质疑部分改进来自界面或工具层而非模型能力。另有开发者表示仍偏好用 AI 生成 Python、SVG 或 JS 代码以获得可复现的素材。

<details><summary>参考链接</summary>
<ul>
<li>Nano Banana 3 brings precise creative control to your images</li>
<li>Introducing Nano Banana 3 and a fresh new image experience in Gemini</li>
<li>Announcing Nano Banana 3 | Google Cloud Blog</li>

</ul>
</details>

**标签**: `#generative-ai`, `#image-generation`, `#google-gemini`, `#model-release`, `#ai-tools`

---

<a id="item-tech-news-2"></a>
### [HashiCorp 发布 CI 系统安全更新，社区报告相关入侵](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) ⭐️ 8.0/10

HashiCorp 在其社区论坛发布了一份关于公司 CI 系统的安全更新（编号 HCSEC-2026-64），但公开条目未提供正文细节，因此受影响范围、入侵时间线和已确认的技术根因均不明确。评论者称这是同一攻击者所为，并提到此前有报道称 HashiCorp 发布密钥被盗。一名评论者表示其公司 Gigasheet 在感恩节期间遭遇同一攻击者，并列出与 HashiCorp 事件重合的三个 IOC：域名 euploading\[.\]com 以及 IP 147\[.\]161\[.\]246\[.\]254 和 103\[.\]237\[.\]102\[.\]191。上述入侵细节均来自社区陈述，尚未得到 HashiCorp 公告的独立确认。

hackernews · Arqu · 12月8日 12:57 · [社区讨论](https://news.ycombinator.com/item?id=50807594)

**「事件背景」** HashiCorp 于 2026 年 12 月 7 日发布 HCSEC-2026-64 安全公告，并在 12 月 8 日更新，说明其在 12 月 5 日发现 CI 系统遭到未授权活动并展开调查。据外部报道，攻击者通过机器人账号向 12 个仓库推送窃取密钥的工作流，导致用于签署 Vault 和 Terraform 等发布版本的签名密钥暴露，HashiCorp 随后限制了发布。

**「对用户与下游的影响」** 据 BleepingComputer 报道，攻击者利用两个 HashiCorp 机器人账号在 12 个仓库（包括 Vault 和主要 Terraform provider）中运行窃取凭据的工作流，可能已获取发布签名凭据；The Stack 援引供应链安全公司称，泄露材料涉及 HashiCorp 的发布密钥、签名服务 Signore 的凭据、Artifactory 令牌和 Terraform Registry 同步令牌。Aikido 的记录显示凭据被盗，但未发现攻击者利用这些材料发布恶意更新的证据，因此下游用户目前面对的是“签名密钥可能外泄”的风险，而非已确认的恶意版本。依赖 HashiCorp 发布产物的用户应关注官方后续的密钥轮换与校验信息，并在验证发布签名时保持警惕。

**「社区讨论」** 有评论者认为此类大规模入侵正变得高频，并询问安全专家这是否会成为长期常态。Gigasheet 方面称遭遇同一攻击者，除共享上述 IOC 外，还建议排查 northwind-traders\[.\]io、example\[.\]com、i10320-lab\[.\]com 和 acme-logistics\[.\]net 等域名上创建的账号，并表示可提供事件响应中观察到的其他 IP。另有评论者询问小型团队运行标准 Web 应用时可参考的审计与加固手册或工具，还有人质疑 Cloudflare 为何未就此类攻击的识别与 WAF 缓解发布更多信息。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://phoenix.security/hashicorp-ci-breach-hcsec-2026-64-release-signing-keys-stolen/">HashiCorp CI/CD Breach (No CVE, HCSEC-2026-64): Hijacked Bots ...</a></li>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-8-2026/78844">HCSEC-2026-64 - Security Update Regarding HashiCorp CI ...</a></li>
<li><a href="https://blog.ostorlab.co/hashicorp-ci-breach-signing-keys-hcsec-2026-64.html">HashiCorp CI Breach Exposes Release Signing Keys (HCSEC-2026-64)</a></li>
<li><a href="https://www.thestack.technology/hashicorp-signing-keys-stolen-repos-tampered-with/">HashiCorp signing keys stolen, repos tampered with</a></li>
<li><a href="https://cybersecuritynews.com/steal-hashicorp-release-keys/">Hackers Steal HashiCorp Release Keys That Could Turn Trusted ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/hashicorp-github-breach-exposes-keys-used-to-publish-software/">HashiCorp GitHub breach exposes keys used to publish software</a></li>

</ul>
</details>

**标签**: `#security`, `#CI/CD`, `#supply-chain`, `#HashiCorp`, `#incident-response`

---

<a id="item-tech-news-3"></a>
### [Roman 太空望远镜发布首批七张图像](https://www.solidot.org/story?sid=86113) ⭐️ 8.0/10

NASA 公布了 Nancy Grace Roman 太空望远镜发回的首批七张图像。该望远镜耗资 43 亿美元，于 8 月 30 日由 SpaceX 的 Falcon Heavy 火箭发射，经过约三个月飞行抵达日地 L2 拉格朗日点，并预计在 1 月初正式开始科学观测。Roman 使用美国国家侦察局（NRO）捐赠的 2.4 米口径主镜，搭载两台科学仪器：3 亿像素的多波段红外大视场仪表（WFI）和可直接观测邻近恒星周围类木行星的日冕仪（CGI）。其核心任务包括探测暗能量、发现系外行星以及验证广义相对论所描述的时空曲率。

rss · Solidot · 12月8日 10:03

**「背景」** Roman 望远镜的主镜来自美国国家侦察局（NRO）捐赠的 2.4 米口径镜坯，当年 NRO 共捐赠了两台此类主镜。该望远镜配备两台科学仪器：3 亿像素的多波段红外相机大视场仪表（WFI），以及可直接观测邻近恒星周围类木行星的日冕仪（CGI）。

**「影响」** 对天文学界而言，首批图像表明望远镜已具备在轨成像能力，但正式科学观测要等到 1 月初才开始，因此这些图像尚不构成科学成果。WFI 的大视场与 CGI 的直接成像能力将分别服务于暗能量巡天和系外行星观测，相关研究团队需按既定时间表等待正式观测数据。

**标签**: `#space-telescope`, `#astronomy`, `#NASA`, `#science-instruments`, `#exoplanets`

---

<a id="item-tech-news-4"></a>
### [Niantic 展示旧金山城市级 3D 重建演示 Vega](https://www.nianticspatial.com/blog/vega) ⭐️ 7.0/10

Niantic 在其博客上展示了名为 Vega 的演示，将旧金山整座城市重建为一个无缝的 3D 模型。目前公开的信息仅为演示本身，来源未提供重建方法、精度基准、数据来源或对外可用性等细节，因此尚不能确认它是否已作为产品或服务提供。

hackernews · lnivlac · 12月8日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50813095)

**「背景」** Niantic Spatial 将 Vega 定位为把三维重建从单个场地扩展到整座城市：其博客称重建一座街道级细节的城市比以往快 500 倍以上，旧金山一个 150 亿高斯泼溅（Gaussian splat）模型在一个周末内完成，并可在数秒内构建视觉定位地图。这些数字来自厂商自述，尚缺独立验证。

**「社区讨论」** 有评论者认为整座城市的无缝重建是亮点，但指出要实用还需整合街景与俯视影像、实现实时流式传输和细节层次（LoD）渲染，才能让客户端真正加载。另有评论者关注室内与机器人场景，提出空间随时间变化时重新建图的耗时、机器人能否自行建图并更新共享仓库等具体问题；也有人对游戏玩家数据被用于相关模型表示担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nianticspatial.com/blog/vega">Introducing Vega | Niantic Spatial, Inc.</a></li>

</ul>
</details>

**标签**: `#3D reconstruction`, `#spatial computing`, `#robotics`, `#mapping`, `#Niantic`

---

<a id="item-tech-news-5"></a>
### [OpenRouter 发布《2026 年 AI 现状》报告](https://openrouter.ai/state-of-ai/2026) ⭐️ 7.0/10

OpenRouter 发布了《State of AI, 2026》报告，基于其平台数据分析了 token 使用量、模型切换行为和企业在 AI 上的支出趋势。报告称，57% 的企业在 11 月使用的 token 多于 6 月，但近三分之一的企业支出反而下降；报告还指出用户切换模型的频率正在加快。需要说明的是，这是 OpenRouter 基于自身平台数据发布的厂商报告，并非独立测量结果，其结论只覆盖通过该平台路由的流量。

hackernews · vinhnx · 12月8日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=50810899)

**「背景」** OpenRouter 通过单一 API 聚合数十家实验室的模型，并让多个供应商竞争服务同一模型，因此其数据覆盖跨模型的广泛使用情况，但并不代表整个 AI 市场。据其报告页面，这份《State of AI 2026》统计了 2025 年 12 月至 2026 年 11 月的 3.13 千万亿 token 和 2090 亿次请求。

**「对使用者的影响」** 评论者指出，OpenRouter 只是整体 AI 市场的一个小窗口：据其引用的数据，OpenRouter 峰值约为每周 250 万亿 token，而全球总量约为每天 490 万亿 token，且大部分流量仍经由 Anthropic 和 OpenAI。因此，报告中的支出与切换趋势不宜直接外推到整个市场；有评论者称，在 Ramp AI 指数等其他追踪闭源模型的来源中，也出现了 token 量上升而支出持平或略降的现象。

**「社区讨论」** 有评论者提醒，OpenRouter 的数据量级远小于全球总量，解读结论时需谨慎。另有用户从自身使用经验出发，认为 OpenRouter 默认模式成本偏高，除充值费和 token 佣金外，主要开销来自在供应商之间切换导致的缓存失效，并建议明确指定供应商并关闭 fallback。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/state-of-ai/2026">State of AI 2026 | OpenRouter</a></li>

</ul>
</details>

**标签**: `#ai-industry`, `#llm-usage`, `#token-economics`, `#market-analysis`, `#openrouter`

---

<a id="item-tech-news-6"></a>
### [Knuth 讲座引发 AI 编程与形式化之争](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end) ⭐️ 7.0/10

LessWrong 上的一篇文章回顾了 Donald Knuth 一场题为“Claude and The Art of Computer Programming”的讲座，并在 Hacker News 上引发 602 分、454 条评论的讨论。文章属于对讲座的评论与反思，而非技术发布或研究结果；现有材料未提供讲座的具体内容、时间或 Knuth 本人的原话。讨论集中在 AI 对编程实践、形式化规格与人类编码角色的影响。

hackernews · encyclopedism · 12月8日 14:48 · [社区讨论](https://news.ycombinator.com/item?id=50809071)

**「背景」** Knuth 的这场演讲是他第 30 届年度圣诞讲座，于 2026 年 12 月 3 日在斯坦福大学黄仁勋工程中心的 NVIDIA 礼堂举行，主题定为“Claude and The Art of Computer Programming”，讲座视频随后发布在 YouTube 上。该讲座以他多卷本著作《计算机程序设计艺术》命名，此次将 Anthropic 的 Claude 置于同一标题之下。

**「对开发者的影响」** 评论中提出的一个具体思路是：把业务规则写成 Lean 规格，再由模型生成代码并给出满足规格的证明，从而减少对 AI 输出的盲目信任；其难点在于确认业务逻辑的形式化本身正确，以及处理数据、服务器、网络等与真实世界的边界。这一思路目前只是讨论中的主张，尚无证据表明已被采用或验证。

**「社区讨论」** 有评论者将当前时刻类比为 C 编译器取代汇编、高级语言取代 C++ 等历史转折，并希望人类编程能超越 CRUD 回归更有创造性的形态。另有评论认为“编程的终结”或许成立，但“规格的终结”不成立，下一步是形式化；也有人指出，即便 AI 承担更多执行工作，个人能否以诚信继续主导项目仍是关键。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www-cs-faculty.stanford.edu/~knuth/musings.html">Don Knuth: Computer Musings</a></li>
<li><a href="https://emergent.sh/news/knuth-s-stanford-lecture-claude-computer">Knuth&#x27;s Stanford Lecture on Claude and Computer Programming</a></li>
<li><a href="https://mlq.ai/news/donald-knuth-devotes-his-annual-christmas-lecture-to-anthropics-claude/">Donald Knuth devotes his annual Christmas Lecture to ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#programming`, `#Donald Knuth`, `#formal-verification`, `#software-engineering`

---

<a id="item-tech-news-7"></a>
### [加密研究限制 LLM 使用：一篇反对意见文章](https://web.eecs.umich.edu/~paulgrub/essay.html) ⭐️ 7.0/10

密歇根大学 Paul Grubbs 的这篇文章主张，限制密码学研究使用大语言模型是有害的。文章认为这类限制在政策上不合理，但并未提供具体的技术测量或已实施的限制细节。Hacker News 讨论中，drnick1 指出限制在实践上不可行，因为任何人都能租用或购买 GPU 运行“abliterated”模型做密码研究，开源模型仅落后最好的商业模型数月；karlgkk 则主张至少暂时限制，只向认证研究者和可信组织开放，并认为限制应是自愿的。

hackernews · tptacek · 12月8日 19:57 · [社区讨论](https://news.ycombinator.com/item?id=50813672)

**「背景」** 该文章讨论的是对大型语言模型用于密码学研究施加限制的问题。评论中提到的相关讨论指向 OpenAI 于 2026 年 11 月 20 日生效的 Usage Policies 更新，其中包含针对密码分析（cryptanalysis）的网络防护条款。

**「影响」** 对密码学与安全研究者而言，争论的焦点是：若限制落地，研究能力可能取决于是否获得认证或可信组织身份，而非技术条件；反对者则认为开源模型和可租用算力使限制难以执行。讨论中提到的“自 6 月起已有相关限制”未在源材料中得到独立确认。

**「社区讨论」** 评论者分歧明显：drnick1 和 malwrar 认为限制研究既脆弱又不可行，主张加速安全研究以先发现并修补漏洞；karlgkk 则支持暂时、自愿的限制，仅向认证研究者开放，认为开源模型具备该能力前大部分低垂果实已被摘取。cgio 表示更倾向于直接限制而非暗中破坏，并认为竞争应转向在家用规模上获得先进模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/12092907-november-2026-usage-policies-update">November 2026 Usage Policies update - OpenAI Help Center</a></li>
<li><a href="https://openai.com/en-GB/policies/usage-policies/">Usage policies - OpenAI</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#LLM policy`, `#AI safety`, `#security research`, `#open models`

---

<a id="item-tech-news-8"></a>
### [欧盟被指以程序手段推进聊天监控](https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance) ⭐️ 7.0/10

一篇倡导性分析文章称，欧盟正在通过程序性手段推进“聊天监控”（Chat Control）大规模监控措施，而非通过公开的立法表决。文章引用了欧盟理事会法律服务的分析、欧洲议会的红线以及三方会谈（trilogue）的进展作为依据。该文属于评论而非一手报道，相关立法结果仍未确定。

hackernews · iamnothere · 12月8日 16:59 · [社区讨论](https://news.ycombinator.com/item?id=50810882)

**「背景」** Chat Control 指欧盟旨在预防和打击线上儿童性虐待的法规提案，其核心争议在于是否要求服务商对通信内容进行扫描。据 EFF 2025 年 12 月的分析，强制性的检测令已被排除，但理事会转而推动“风险缓解”机制，要求服务商采取“一切合理的缓解措施”来降低其服务上的风险。该提案在理事会内部历经多年僵局后，于 2025 年 11 月下旬达成政治协议，随后进入与欧洲议会的三方会谈阶段。

**「社区讨论」** 有评论者引用社交平台消息称，第 7 次关于“聊天监控 2.0”的三方会谈刚刚结束但未达成协议，欧洲议会各党团均守住了红线，并呼吁继续施压。另有评论者质疑这场博弈究竟哪一方占上风，也有人认为这类监控措施像棘轮一样只会单向推进。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.namex.it/the-chat-control-proposal-status-of-the-legislative-process-and-next-steps/">The CHAT CONTROL proposal: status of the legislative process ...</a></li>
<li><a href="https://www.eff.org/deeplinks/2025/12/after-years-controversy-eus-chat-control-nears-its-final-hurdle-what-know">After Years of Controversy, the EU’s Chat Control Nears Its ...</a></li>

</ul>
</details>

**标签**: `#EU policy`, `#surveillance`, `#privacy`, `#encryption`, `#digital rights`

---

<a id="item-tech-news-9"></a>
### [Anthropic 更新使用政策，限制 Claude 用于密码分析](https://claude.com/changelog/cyber-safeguards-cryptanalysis) ⭐️ 7.0/10

Anthropic 在更新日志中宣布，即日起其使用政策禁止用户利用 Claude 开发破解广泛使用密码学的新方法或改进方法，也禁止用它求解这些密码学安全所依赖的数学问题。该限制针对的是密码分析类用途，而非一般数学或安全研究。目前公开的信息仅为政策声明，尚未披露具体的执行机制或检测方式。

hackernews · meetpateltech · 12月8日 17:19 · [社区讨论](https://news.ycombinator.com/item?id=50811208)

**「背景」** Anthropic 此次修改的是其《使用政策》（Usage Policy），该政策此前已作为 Claude 的通用可接受使用条款存在，此次新增条款专门针对密码分析用途。据 Computerworld 报道，Anthropic 于同日更新了可接受使用政策，禁止使用 Claude“开发新的或改进的破解广泛使用加密的方法”。

**「对研究者的影响」** 从事密码学与安全研究的用户需要重新评估在 Claude 上进行相关工作的合规性，尤其是涉及攻击现有加密方案或求解其底层数学难题的任务。有评论者称自己测试了椭圆曲线秩、类群、同源图、费马数、单向函数等数论与复杂度话题，均未被 Opus 5.5 拦截，但这只是个人测试，不能说明政策边界或实际拦截范围。

**「社区讨论」** 有评论者认为，连开放的中文模型也在削弱这类研究能力，并称部分 AI 能力正因竞争性安全原因而近乎被国家化；另一人则预测，凡是 AI 真正足以改变工作方式的技术领域，都会因“过于强大”而被限制访问。也有评论者质疑这类限制对密码学研究本身是否合理，并链接了相关讨论帖。

<details><summary>参考链接</summary>
<ul>
<li>Anthropic updates usage policy to ban breaking of cryptography – Computerworld</li>
<li>Anthropic is barring Claude from new encryption-breaking methods</li>

</ul>
</details>

**标签**: `#AI policy`, `#cryptography`, `#AI safety`, `#security research`, `#LLM access restrictions`

---

<a id="item-tech-news-10"></a>
### [Earshot：把语音转文字模型压缩到浏览器本地运行](https://simonwillison.net/2026/Dec/8/earshot/) ⭐️ 7.0/10

开发者 Robert Wittams 借助 Opus 5.5 将 Cohere Transcript 2 Nano 移植到 ONNX 并做 4 位量化，模型体积从 933MB 降至约 290MB，从而能在浏览器中通过 WebAssembly 运行实时语音转文字。Simon Willison 称，他在 iPhone 的 Mobile Safari 上打开 Hugging Face Spaces 上的 Earshot 演示后，模型成功加载并完成了实时转写。该结果来自一篇简短博客和一次实际试用，并非独立基准测试；目前公开的是演示页面和量化模型，而非通用产品。

rss · Simon Willison · 12月8日 22:38

**「背景」** Cohere 近期发布了开放权重的语音识别模型 Transcribe 2 与 Transcribe 2 Nano，支持词级时间戳和自动语言检测；其中 Nano 是体积更小、速度更快的版本，但在混合语言语音上的错误率明显高于 2B 版本（SwitchLingua 上词错误率 14.91% 对 7.05%）。据 Simon Willison 前一日（12 月 7 日）的报道，他已在 Mac 上让该模型实现实时转写，但原始模型体积达 933MB，难以在浏览器 WebAssembly 环境中舒适运行。Earshot 正是在这一限制下，通过 ONNX 移植与 4 比特量化把模型压缩到约 290MB。

**「影响」** 对希望在浏览器端做本地语音转写的开发者而言，约 290MB 的 4 位量化模型让移动端 Safari 也能加载并实时推理，无需把音频上传到服务器。不过该方案针对单一模型，实际延迟、准确率和不同设备上的内存占用仍需自行验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano">CohereLabs/cohere-transcribe-2.0-nano · Hugging Face</a></li>
<li><a href="https://docs.cohere.com/changelog/transcribe-2">Announcing Cohere Transcribe 2 and Transcribe 2 Nano | Cohere</a></li>

</ul>
</details>

**标签**: `#speech-to-text`, `#on-device-ml`, `#model-quantization`, `#onnx`, `#webassembly`

---