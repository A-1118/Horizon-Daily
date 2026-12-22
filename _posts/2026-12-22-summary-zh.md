---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 29 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6](#item-tech-news-1) ⭐️ 8.0/10
2. [JFrog 报告：skills.sh 上约 4,000 个恶意技能投放 Windows 窃密程序](#item-tech-news-2) ⭐️ 8.0/10
3. [假面试代码致 1Password Linux 设备遭入侵，公司将移除内部 Linux 设备](#item-tech-news-3) ⭐️ 8.0/10
4. [Linux 7.4 发布：io\_uring 零拷贝与 sched-ext 新特性](#item-tech-news-4) ⭐️ 8.0/10
5. [OpenAI 发布 Voyager，社区聚焦受限访问与 EDA 保密性](#item-tech-news-5) ⭐️ 7.0/10
6. [剑桥研究：大脑几乎瞬间适应机械“第三拇指”](#item-tech-news-6) ⭐️ 7.0/10
7. [Git 2.98 发布，版本号预示 Git 3.0 临近](#item-tech-news-7) ⭐️ 7.0/10
8. [MIT 用卫星数据估算 AI 数据中心氮氧化物排放](#item-tech-news-8) ⭐️ 7.0/10
9. [Pi Roam：面向多用户与智能体的分布式应用框架](#item-tech-news-9) ⭐️ 6.0/10
10. [葡萄牙最大银行遭网络攻击，网站与应用下线](#item-tech-news-10) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 8.0/10

Anthropic 发布了 Claude Opus 5.6 和 Claude Sonnet 5.6，定价与前代相同，并附带系统卡；订阅用户在假期期间可获得 2 倍用量上限和一次免费重置。据 Artificial Analysis 的评测，Opus 5.6（max）在 Intelligence Index 上得 65 分，比此前最高分的 Fable 5.2 高 3 分、比 Opus 5.5 高 10 分，且每任务成本不到 Fable 5.2 的一半；Opus 5.6（low）的 59 分也高于 Opus 5.5（max）的 55 分。这些是第三方评测与厂商自报数据，实际使用体验仍需独立验证。

hackernews · \_hmj · 12月21日 19:36 · [社区讨论](https://news.ycombinator.com/item?id=50995718)

**「背景」** Anthropic 在发布前宣布，从下一代 Opus 模型起将阻止 Claude 协助 LLM 预训练研究，理由是模型越来越擅长发现“算力倍增器”算法，可能加速强大 AI 的扩散。此次 Opus 5.6 与 Sonnet 5.6 的发布正处在这一政策生效的节点上，社区讨论也集中在其对数学和机器学习研究的误拦。

**「对研究与开发者的影响」** Anthropic 的新限制可能直接影响使用 Claude 进行 LLM 预训练研究、数学或 ML 研究的开发者：社区报告称 Opus 5.6 会以 \`\[cryptanalysis\]\` 为由拒绝部分数学问题，且 Sonnet 5.6 也受到此前仅影响 Opus 5.5 的生物学相关限制覆盖。部分开发者已转向替代方案，例如 The Shop 发布的 MITNC-1.0 许可证以 MIT 条款向除 Anthropic 外的所有人授权代码。

**「社区讨论」** 评论者报告了明显的护栏误报：有人称 Opus 5.6 立即以 \`\[cryptanalysis\]\` 拒绝了两个数学问题，包括一个已被 Busy Beaver 项目解决的停机问题，并认为该模型对数学研究基本无用；另一人表示近几周生物学相关护栏触发变多，连此前 Opus 5.5 会回答的问题现在 Sonnet 也会拒绝。也有评论者为 Anthropic 辩护，指出公司明确表示宁可先从严、再逐步减少误报，而非承担模型被滥用的风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/news/safeguards">Safeguards \ Anthropic</a></li>
<li><a href="https://github.com/the-shop/mitnc">GitHub - the-shop/ mitnc : MIT + NO CLAUDE License ...</a></li>
<li><a href="https://www.zerohedge.com/ai/terrible-misanthropic-backlash-erupts-next-claude-will-refuse-help-anyone-pretrain-llms-except">Claude Backlash Explodes: #DeClaude Goes Viral As... | ZeroHedge</a></li>

</ul>
</details>

**标签**: `#LLM release`, `#AI safety`, `#guardrails`, `#Anthropic`, `#model evaluation`

---

<a id="item-tech-news-2"></a>
### [JFrog 报告：skills.sh 上约 4,000 个恶意技能投放 Windows 窃密程序](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 研究团队报告称，skills.sh 上约 4,000 个恶意 agent 技能被用于向 Windows 用户投放信息窃取程序（infostealer）。平台随后移除了相关来源，并调整了扫描与展示方式。该报告描述的是单一攻击活动，而非对整个生态的全面评估。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**「背景」** skills.sh 是 Vercel 运营的 AI 编程代理技能目录，用户可从中安装第三方技能，而技能包可包含代理会执行的脚本。JFrog 的这项研究针对的是该目录的“Hot”排行榜：攻击者通过虚增安装量把恶意技能推上榜单，再诱导代理运行投放 Windows 信息窃取程序的脚本。

**「影响与应对」** skills.sh 维护者表示，surge.sh 来源已从排行榜和搜索中移除并被阻止重新索引，GitHub 也开始下架相关恶意仓库；尚未扫描的技能页面现在会明确标注，但通过扫描并不构成安全保证。曾从 surge.sh 安装过技能的用户应检查其环境。

**「社区讨论」** 有评论者认为风险不止于用户误装：AI agent 在模糊指令下可能自行安装技能，因此“不要安装随机内容”的建议并不足够。skills.sh 维护者确认了移除与扫描改进措施，另有评论者建议在 agent 平台中为安装第三方技能或运行技能内脚本设置“先询问”规则。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills.sh campaign uses 8,000+ “top ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#supply chain security`, `#malware`, `#agent skills`, `#open source security`

---

<a id="item-tech-news-3"></a>
### [假面试代码致 1Password Linux 设备遭入侵，公司将移除内部 Linux 设备](https://www.solidot.org/story?sid=86221) ⭐️ 8.0/10

1Password 披露，一名开发者于 11 月 14 日在个人 PC 上运行了假求职面试中的恶意编程测试，攻击者随后通过 SSH 从其个人 PC 渗透到缺乏安全防护工具的办公 Linux 机器，窃取 GitHub 身份令牌，并于 11 月 17 日下载私有库代码。两天后攻击者将恶意代码部署到生产环境，运行 24 分钟后被回滚；期间窃取了客户姓名、电子邮件地址、账户元数据，以及部分用于账户恢复和邀请邮件的令牌。1Password 表示未发现密码库被访问或下载的证据，被窃数据无法单独用于访问客户账户，并宣布将移除公司内部使用的所有 Linux 设备。

rss · Solidot · 12月21日 12:40

**「背景」** 1Password 在官方事件报告中称，此次入侵始于针对其一名开发者的虚假求职面试，攻击者借窃取的 GitHub 令牌下载了公司私有代码库，随后恶意代码于 11 月 19 日进入生产环境。该报告将根因指向开发者个人 PC 上运行的恶意编程测试，以及攻击者由此经 SSH 横向移动到缺乏安全防护的内部 Linux 机器。

**「影响与应对」** 此次事件暴露了个人设备与办公 Linux 机器之间的 SSH 信任链风险，以及缺少安全防护工具的 Linux 终端在横向移动中的薄弱环节。1Password 选择移除全部内部 Linux 设备，这一政策变化会影响依赖 Linux 办公环境的内部开发者；同时，账户恢复和邀请邮件令牌的泄露意味着相关客户可能需要关注账户恢复流程的安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://1password.com/blog/security-incident-root-cause-remediation-nov-2026">November 2026 Security Incident : Root Cause | 1 Password</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain-attack`, `#linux`, `#incident-response`, `#github`

---

<a id="item-tech-news-4"></a>
### [Linux 7.4 发布：io\_uring 零拷贝与 sched-ext 新特性](https://www.solidot.org/story?sid=86217) ⭐️ 8.0/10

Linus Torvalds 在内核邮件列表上宣布发布 Linux 7.4。该版本包含来自近 3,500 名贡献者的近 24,000 个非合并变更集，其中逾千名开发者是首次贡献。主要新特性包括：io\_uring 支持通过 DMA-BUF 接口与块设备交换数据，可将数据直接从 GPU 发送到块设备而无需复制到主内存；AMD GPU 默认启用 HDMI 2.1；close\_range\(\) 新增选项；sched-ext 调度器支持惰性抢占和代理执行，虚拟机调度支持偷时（steal-time）机制；改进 BPF 程序的循环验证；以及新的 TCP ROCCET 拥塞控制算法。

rss · Solidot · 12月21日 08:03

**「背景」** io\_uring 是 Linux 的异步 I/O 接口，此前主要面向文件与网络 I/O；DMA-BUF 则是内核中用于在设备间共享缓冲区的框架。sched-ext 允许通过 BPF 程序实现可插拔调度器，惰性抢占与代理执行是扩展其调度策略的新能力。

**「影响」** 对使用 GPU 与存储设备直连数据路径的开发者而言，io\_uring 的 DMA-BUF 与块设备零拷贝支持可减少数据经过主内存的复制；依赖 sched-ext 自定义调度器的用户则需要关注惰性抢占和代理执行带来的行为变化。

**标签**: `#Linux kernel`, `#io\_uring`, `#sched-ext`, `#BPF`, `#GPU/storage I/O`

---

<a id="item-tech-news-5"></a>
### [OpenAI 发布 Voyager，社区聚焦受限访问与 EDA 保密性](https://openai.com/index/voyager/) ⭐️ 7.0/10

OpenAI 宣布推出名为 Voyager 的前沿模型，但现有材料未提供版本号、技术规格、定价或正式可用时间等细节。Hacker News 上的讨论主要围绕受限访问展开：有评论者认为这正在形成面向消费者的“两层体系”，并类比此前 Mythos 的推出方式；另有评论者指出，前沿技术历来只向能证明需求并承担费用的机构开放。讨论还提到该模型似乎具备较强的 EDA（电子设计自动化）能力，而 EDA 工具本身长期处于高度保密状态。

hackernews · thm · 12月21日 13:58 · [社区讨论](https://news.ycombinator.com/item?id=50990681)

**「背景」** OpenAI 将 Voyager 定位为面向特定企业与研究者的项目，提供尚未广泛开放的高级 AI 能力；CNBC 与 Bloomberg 的报道也将其描述为向获批机构开放未发布模型的计划。社区讨论中，有评论者将这种受限访问与 EDA 工具长期以来的保密和准入惯例相类比，但所给材料未提供 Voyager 在电子设计自动化方面的具体技术细节。

**「对用户与开发者的影响」** Voyager 是面向少数企业及研究伙伴的受限项目，公众和 ChatGPT 订阅用户无法使用其中的 GPT-Ada 及仍在内部部署的早期模型。因此，依赖公开订阅获取前沿能力的个人开发者和普通用户，需要为这类能力转向合作申请或企业渠道。

**「社区讨论」** 有评论者担忧，随着模型能力提升，面向普通用户的访问限制可能持续更久、更严格，形成类似 Mythos 的两层体系；也有人反驳称，前沿技术（如大型强子对撞机、ASML 光刻机）本就只对能证明需求并付费的机构开放，补贴订阅让公众产生了不切实际的预期。另有评论者结合自身 VLSI 课程经历指出，EDA 工具历来保密严格，因此该模型不公开访问并不意外；还有人猜测 OpenAI 可能通过 Voyager 申请筛选项目，甚至考虑以股权方式参与。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager</a></li>
<li><a href="https://www.cnbc.com/2026/12/21/openai-launches-voyager-program-select-companies-researchers.html">OpenAI launches Voyager, bringing advanced models and ... - CNBC</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-21/openai-to-offer-select-customers-access-to-powerful-unreleased-ai-models">OpenAI to Offer Select Customers Access to Powerful ...</a></li>
<li><a href="https://thenextweb.com/news/openai-voyager-gpt-ada-unreleased-model-partners-axios">OpenAI opens its unreleased GPT-Ada model to select partners via...</a></li>
<li><a href="https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models">SCOOP: OpenAI , Anthropic float multi-million dollar deals for...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#frontier models`, `#AI access policy`, `#EDA`, `#open source`

---

<a id="item-tech-news-6"></a>
### [剑桥研究：大脑几乎瞬间适应机械“第三拇指”](https://www.cam.ac.uk/research/news/brain-adapts-to-robotic-third-thumb-almost-instantly-study-finds) ⭐️ 7.0/10

剑桥大学牵头的一项研究称，参与者在控制机械“第三拇指”时，大脑几乎立即完成适应。该研究属于该团队此前“第三拇指”工作的延伸，而非全新方向。由于未提供原始论文内容，具体实验设计、样本量和测量指标尚无法核实。

hackernews · frostbyte7 · 12月21日 12:54 · [社区讨论](https://news.ycombinator.com/item?id=50989948)

**「研究背景」** 剑桥大学团队此前已展示过可穿戴的机械“第三拇指”，并发现公众能较快学会用它抓取和操作物体。此次报道的研究进一步关注参与者大脑对这一额外手指的适应过程。

**「社区讨论」** 有评论者指出，同一团队约三年前就曾因“第三拇指”项目出现在 Hacker News 上，并附上了相关讨论链接。另有评论者认为，这并不特别，因为大脑本就具备操作其所处身体的能力，工具使用（如铅笔、画笔或驾驶汽车）也体现了类似的延伸适应。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cam.ac.uk/stories/third-thumb">Getting to grips with an extra thumb - University of Cambridge</a></li>
<li><a href="https://scitechdaily.com/cambridge-scientists-develop-third-thumb-that-could-redefine-human-capability/">Cambridge Scientists Develop “Third Thumb” That Could ...</a></li>

</ul>
</details>

**标签**: `#neurotechnology`, `#human-computer interaction`, `#robotics`, `#brain plasticity`, `#research`

---

<a id="item-tech-news-7"></a>
### [Git 2.98 发布，版本号预示 Git 3.0 临近](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 已发布。社区评论指出，版本号从 2.56.1 直接跳到 2.98.0，是为了提示 Git 3.0 即将到来；3.0 将包含多项可能需要用户采取行动或加以注意的重大变更。评论还提到，Git 的默认对象格式目前仍是 SHA-1，而 2.98.0 已支持通过 \`git init --object-format=sha256\` 创建 SHA-256 仓库，并用 \`git ls-remote --show-object-format\` 查看对象格式。

hackernews · ndr · 12月21日 18:24 · [社区讨论](https://news.ycombinator.com/item?id=50994523)

**「版本号背景」** Git 2.98 的版本号从 2.56.1 直接跳到 2.98.0，GitHub 博客称这是为了提示 Git 3.0 即将到来。Git 3.0 将包含一些可能需要用户采取行动或了解的重大变更，至少包括将新仓库的对象 ID 默认格式改为 SHA-256，以及将 reftable 设为默认。

**「社区讨论」** 有评论者认为新 Git 教程质量很好，也有人建议把链接换成更易读的 GitHub 版本亮点文章或官方发布公告与发行说明。另有评论者表示，自己当天还在疑惑 Git 默认对象格式为何仍是 SHA-1，并对 2.98.0 的到来表示欢迎。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.github.com/open-source/git/highlights-from-git-2-98/">Highlights from Git 2.98 - The GitHub Blog</a></li>

</ul>
</details>

**标签**: `#Git`, `#version control`, `#open source`, `#software releases`, `#SHA-256`

---

<a id="item-tech-news-8"></a>
### [MIT 用卫星数据估算 AI 数据中心氮氧化物排放](https://www.solidot.org/story?sid=86218) ⭐️ 7.0/10

MIT 研究人员利用 NASA TEMPO 卫星数据，估算了田纳西州孟菲斯附近 SpaceX Colossus 2 数据中心的氮氧化物排放，称这是首次用卫星观测量化 AI 数据中心的排放。该设施于 2026 年 1 月投入运营，主要依靠拖车上的临时天然气轮机供电；研究对比了启用前后的卫星观测，并用现有发电厂的测量数据校准估算。结果显示排放持续上升，平均约每小时 870 公斤，8 月估算峰值约每小时 1250 公斤。

rss · Solidot · 12月21日 08:30

**「背景」** 氮氧化物（NOx）是化石燃料燃烧的副产物，会促成雾霾和近地面臭氧，并加剧酸雨。NASA 的 TEMPO 卫星从地球同步轨道持续观测北美上空的二氧化氮，使研究人员能够对比设施启用前后的排放变化。

**「影响」** 氮氧化物会促成雾霾和近地面臭氧、加剧酸雨，并可能加重呼吸系统和心血管疾病，因此这类卫星估算为监管机构和周边社区提供了独立核查数据中心排放的途径。不过报道未说明估算误差范围，也未提供独立验证。

**标签**: `#AI infrastructure`, `#data centers`, `#satellite remote sensing`, `#emissions monitoring`, `#environmental impact`

---

<a id="item-tech-news-9"></a>
### [Pi Roam：面向多用户与智能体的分布式应用框架](https://pi.dev/roam) ⭐️ 6.0/10

Pi 团队（Earendil）推出 Pi Roam，将其定位为运行和访问分布式、持久化、多用户应用的框架，让智能体与用户在同一应用中协作。默认应用是常见的聊天加代码界面，但据社区描述，其可塑性足以改造成其他类型的应用。目前公开材料缺少具体技术细节，且 Pi Roam 以 Mac 应用形式提供，而非 Pi 中的一组 API 和接口。

hackernews · warthog · 12月21日 17:05 · [社区讨论](https://news.ycombinator.com/item?id=50993391)

**「背景」** Pi Roam 由 Pi 背后的公司 Earendil 推出，定位为开源的多用户智能体工作空间，让多个用户共同构建、共享和运行 AI 智能体。其文档将 Pi、places、things、roles、sessions 及其智能体、apps 和 plugins 组织为一套体系，而社区讨论指出默认应用是聊天加代码界面，但框架本身可被改造成其他类型的应用。

**「对开发者的影响」** 已有开发者自行实现了远程连接、持久化和认证层，并希望这些能力以 API 形式进入 Pi，而不是绑定在独立的 Mac 应用中；Pi Roam 当前与特定实现绑定的方式，可能限制这类用户直接复用现有基础设施。

**「社区讨论」** 有评论者认为 Pi Roam 不只是 Pi 的桌面客户端，而是为分布式、持久化、多用户应用提供的一组基础能力，默认聊天加代码界面只是起点。也有评论者质疑它更像一个功能而非独立产品，认为 Anthropic 或 OpenAI 可以较快加入邀请同事协作同一线程或产物的能力；另有小团队开发者担心 AI 工作流变化过快，给 DevOps 带来持续的管理负担。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.earendil.com/pi/latest/roam">Pi Roam · Pi · Earendil Docs</a></li>
<li><a href="https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/">Earendil releases Pi Roam, an open source agentic operating ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#distributed systems`, `#developer tools`, `#collaboration`, `#framework`

---

<a id="item-tech-news-10"></a>
### [葡萄牙最大银行遭网络攻击，网站与应用下线](https://www.cgd.pt/) ⭐️ 6.0/10

葡萄牙最大的银行 Caixa Geral de Depósitos（CGD）在遭遇网络攻击后，将其网站和移动应用下线。提交内容仅为指向该银行网站的链接，未提供攻击的技术细节、攻击者身份或恢复时间表。

hackernews · pranshuchittora · 12月21日 20:57 · [社区讨论](https://news.ycombinator.com/item?id=50997270)

**「背景」** Caixa Geral de Depósitos 是葡萄牙国有银行，也是该国资产规模最大的银行。据外部报道，该行在 2026 年 12 月 20 日遭到网络攻击后暂停了网站和手机应用的访问，并表示未发现客户账户或数据被入侵的证据，借记卡和信用卡仍可正常使用。

**「社区讨论」** 有评论者指出，葡萄牙大部分 ATM 和支付终端由另一家公司 SIBS 管理，其服务未受影响，但一家资产负债表规模达 1000 亿欧元的银行在预计长达四天的停机中无法维持网站和应用在线，仍令人担忧。另有评论者援引欧洲央行监事会成员 Anneli Tuominen 的建议，称民众应在家中保留少量现金以备支付中断，并提及欧盟关于让家庭做好 72 小时无援助准备的呼吁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ransomnews.com/caixa-geral-depositos-cyberattack-2026/">Caixa Geral de Depósitos takes app offline after cyberattack</a></li>
<li><a href="https://thepaypers.com/fraud-and-fincrime/news/caixa-geral-de-depositos-suspends-app-after-cyberattack">Caixa Geral de Depósitos suspends app after cyberattack</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#banking`, `#incident-response`, `#infrastructure-resilience`

---