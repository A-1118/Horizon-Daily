---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 16 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [OpenAI 数学预印本声称证明 abc 猜想，社区讨论 Lean 形式化](#item-tech-news-1) ⭐️ 9.0/10
2. [MediaTek AP 驱动曝 WPA2/WPA3 认证绕过与 SAE 密钥恢复漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [作者用 GPU 图像匹配发现阿尔茨海默病论文重复图片](#item-tech-news-3) ⭐️ 7.0/10
4. [Home Assistant 2026.12.2 发布关键安全更新](#item-tech-news-4) ⭐️ 7.0/10
5. [Ptolemy：面向 Apple Silicon 的 3D 加速 Mac OS 9/X 模拟器](#item-tech-news-5) ⭐️ 7.0/10
6. [德州 429 个拟建数据中心项目中 67%尚无客户](#item-tech-news-6) ⭐️ 7.0/10
7. [科学家揭示灯塔水母返老还童的基因组机制](#item-tech-news-7) ⭐️ 7.0/10
8. [开源投影系统为桌游叠加氛围投影](#item-tech-news-8) ⭐️ 6.0/10
9. [捷克政府因网络攻击关闭公民门户等 IT 系统](#item-tech-news-9) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 数学预印本声称证明 abc 猜想，社区讨论 Lean 形式化](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

OpenAI 在 GitHub 的 math 仓库发布了一份日期标注为 2026 年 12 月 11 日的预印本，声称证明了 abc 猜想。Hacker News 讨论中，有评论者引用该仓库的 Lean 文档和代码，称完整 Lean 证明约 10 万行，其中 abc 部分约 2.7 万行、超越数部分约 7 万行（不含 mathlib），并称 Lean 还证明了经典黎曼猜想及原始 Dirichlet 特征上的广义黎曼猜想。上述形式化规模与相关数论结论均来自社区评论和仓库链接，尚未经独立验证，预印本本身也未在提供的材料中给出可核实的证明细节。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想是数论中长期未解的开放问题，讨论的是互质整数 a+b=c 时，三者的质因数乘积与 c 之间的大小关系。据社区评论，OpenAI 在 GitHub 的 math 仓库集中发布了一批数学预印本，其中包含这篇 abc 猜想论文，并附有 Lean 形式化代码；同一批材料还涉及 Vojta 猜想、Schanuel 猜想和扩展黎曼假设等结果。该仓库说明并非所有论文都附带 Lean 形式化，后续会陆续补充。

**「对验证者的影响」** 若该预印本所述成立，受影响最大的是需要独立核验这一证明的数论研究者和 Lean 形式化社区：社区评论称完整 Lean 证明约 10 万行，其中 abc 部分约 2.7 万行、超越性部分约 7 万行（不含 mathlib），这意味着复核成本相当高。外部资料显示，Levent Alpöge 已于 2026 年 11 月 20 日发布经 Lean 形式化的黎曼猜想证明，因此本次预印本若确含扩展黎曼猜想的独立证明，验证者还需厘清两套证明之间的关系。上述形式化规模与证明内容均来自社区评论或外部报道，尚未经独立确认。

**「社区讨论」** 有评论者认为，张量欧几里得几何在近期多项突破中发挥作用，并把 abc 猜想、Vojta 猜想、Schanuel 猜想与扩展黎曼猜想归入同一批结果。另有评论者指出，若 OpenAI 的扩展黎曼猜想证明与 Levent Alpöge 此前发表的证明相互独立，则三周内会出现两个不同的黎曼猜想证明；也有人质疑 Alpöge 预告解决后迟迟未公布结果的做法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/math">GitHub - openai / math · GitHub</a></li>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://github.com/CocoSgt/riemann-hypothesis-lean">GitHub - CocoSgt/riemann-hypothesis-lean: Mirror of Levent ...</a></li>

</ul>
</details>

**标签**: `#abc conjecture`, `#automated theorem proving`, `#Lean`, `#number theory`, `#OpenAI`

---

<a id="item-tech-news-2"></a>
### [MediaTek AP 驱动曝 WPA2/WPA3 认证绕过与 SAE 密钥恢复漏洞](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

oss-security 邮件列表披露了 MediaTek 接入点（AP）驱动中的多个严重漏洞，包括 WPA2/WPA3 认证绕过、SAE 密钥恢复以及无需认证即可触发的拒绝服务（pre-auth DoS）。这些驱动被广泛用于各类消费级和准专业级路由器，因此受影响硬件范围可能很大。目前披露信息以漏洞标题和社区讨论为主，具体受影响型号、固件版本和修复状态尚未在现有材料中给出。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「背景」** 此次披露针对的是 MediaTek 的闭源接入点驱动 mt\_wifi，而非 Wi-Fi 标准本身。据 oss-security 邮件列表的帖子，攻击者可让不知道网络密码的设备完成 WPA2/WPA3 认证；其中一项预认证拒绝服务漏洞位于 build\_owe\_dh\_ie\(\)，只需发送不含 Diffie-Hellman 元素的关联请求即可触发，且无需启用 OWE。社区评论还提到，历史上曾有 WPS 认证绕过漏洞在 WPS 被“关闭”后仍然生效，说明此类驱动层缺陷未必受配置开关约束。

**「影响与应对」** 据外部报道的固件分析，部分 UniFi 接入点（包括 U6 系列、HD 系列和 U7 LR）运行了受影响的驱动，这意味着漏洞可能波及企业级或准专业级设备，而不只是消费级路由器。使用 MediaTek 方案接入点的管理员应尽快确认所用固件是否包含修复版本，并在厂商补丁发布前评估关闭或隔离相关无线管理接口的风险。

**「社区讨论」** 有评论者指出，这并非首次出现“即使 WPS 已关闭仍可被利用”的 WPS 认证绕过漏洞，并回忆约 15 年前某家用路由器在 WPS 禁用状态下仍受影响、厂商随后通过固件更新修复。另有评论强调 MediaTek 芯片在路由器和 OpenWrt 设备中极为普遍，并询问该问题是否波及 UniFi、TP-Link Omada、Firewalla、MikroTik 等准专业产品线；这些均属社区观点与疑问，尚非已确认事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt_wifi AP driver: WPA2/WPA3 ...</a></li>
<li><a href="https://freenode.net/article/mediatek-s-closed-wi-fi-driver-can-skip-wpa2-and-wpa3-checks">MediaTek&#x27;s closed Wi-Fi driver can skip WPA2 and WPA3 checks</a></li>
<li>MediaTek access point driver flaws allow WPA2/WPA3 authentication bypass | Global Eye 24</li>

</ul>
</details>

**标签**: `#security`, `#wireless-networking`, `#mediatek`, `#vulnerability-disclosure`, `#wpa3`

---

<a id="item-tech-news-3"></a>
### [作者用 GPU 图像匹配发现阿尔茨海默病论文重复图片](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

Casey Handmer 撰文称，他使用 GPU 对同一研究者的论文图片区域进行两两比对，以寻找不同论文中相同的像素，并允许裁剪、缩放、旋转、镜像、重新着色和对比度反转等变换。该调查针对阿尔茨海默病研究论文中的图片复用问题，属于作者自述的排查结果，而非期刊或机构发布的正式调查结论。文中还提到，被撤稿的论文会丢失图片文件，许多 NIH 作者手稿也从未包含图片，这限制了可核查的范围。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「背景」** 该调查针对阿尔茨海默病研究论文中的图像重复使用问题，采用基于 GPU 的图像匹配方法，在同一研究者的不同论文之间比对图像区域，并允许裁剪、缩放、旋转、镜像、重新着色和对比度反转等变换。作者在文中说明，这一筛查依赖来自另一领域的实测比例以及对带图论文数量的假设，因此其估算并非对全部论文的穷尽核查。

**「对研究者的影响」** 作者指出，被撤稿的论文会丢失图片文件，许多 NIH 作者手稿也从未附带图片，因此这类基于已发表图片的筛查无法覆盖全部文献，检测结果只能作为线索而非定论。对研究者和期刊而言，这意味着图像复用筛查需要与原始数据留存、撤稿记录管理配合使用，单靠 GPU 比对不足以完成系统性的诚信审查。

**「社区讨论」** 一位自称 h-index 为 35 的阿尔茨海默病研究者（nswizzle31）反驳了“少数造假论文把领域带偏到淀粉样蛋白方向”的常见说法，称淀粉样蛋白作为驱动因素和病因的证据是医学中重复性最高的发现之一。另有评论者（zmmmmm）预计，AI 筛查终将系统性地审查已发表论文，并可能让部分研究者付出代价；fc417fc802 则提出，是否可以不按作者过滤，而是对所有图片做全量比对。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re-used images in Alzheimer&#x27;s papers</a></li>
<li><a href="https://daily.dev/posts/i-found-re-used-images-in-alzheimer-s-papers-famqpxdaf">I found re-used images in Alzheimer&#x27;s papers - daily.dev</a></li>

</ul>
</details>

**标签**: `#research-integrity`, `#image-matching`, `#gpu-computing`, `#scientific-publishing`, `#ai-for-science`

---

<a id="item-tech-news-4"></a>
### [Home Assistant 2026.12.2 发布关键安全更新](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant 发布了 2026.12.2 版本，用于修复一个关键安全漏洞。该更新公告发布于 12 月 11 日，社区讨论将其与底层 orjson 库的缺陷以及 Trail of Bits 的相关分析联系起来。目前来源仅确认了版本号和“关键安全更新”的定性，未披露漏洞细节、受影响版本范围或利用条件。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**「背景」** 此次更新与 Trail of Bits 和 OpenAI 研究人员于 2026 年 12 月 10 日披露的 orjson 漏洞直接相关。该 Python JSON 库存在未修补的严重缺陷，可导致代码执行和 JSON 缓存投毒；两家团队分别独立演示了代码执行。Home Assistant 2026.12.2 正是在这一披露之后发布的修复版本。

**「对用户的影响」** Nabu Casa 已作为预防措施，对 Home Assistant 2026.12.1 及更早版本禁用了通过 Home Assistant Link（原 Home Assistant Cloud）的远程访问；用户需升级到 2026.12.2 或更新版本才能恢复该远程访问功能。仅通过本地网络或 WireGuard 等自建通道访问实例的用户，受此远程访问中断的影响较小。

**「社区讨论」** 有评论者称 Home Assistant 的升级流程非常简单：在设置中点击按钮即可自动备份并升级，且更新页面会链接到说明变更的发布公告。另一位用户表示自己仅通过 WireGuard 访问，因此认为基本不受影响；也有人提出，随着 AI 工具发展，自行拼装各模块可能比依赖这个“什么都做”的平台更简单。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of ...</a></li>
<li><a href="https://cybersecuritynews.com/python-json-library-orjson-flaws/">Critical Python JSON Library orjson Flaws Let Hackers Execute ...</a></li>
<li><a href="https://blog.trailofbits.com/2026/">2026 - The Trail of Bits Blog</a></li>
<li>Update Home Assistant to keep remote access | Nabu Casa</li>
<li>Critical security update in Home Assistant 2026.12.2 - Home Assistant</li>
<li>Critical security update in Home Assistant 2026.12.2 - Blogs - Home Assistant Community</li>

</ul>
</details>

**标签**: `#security`, `#open-source`, `#home-automation`, `#orjson`, `#vulnerability`

---

<a id="item-tech-news-5"></a>
### [Ptolemy：面向 Apple Silicon 的 3D 加速 Mac OS 9/X 模拟器](https://github.com/dadanobel/ptolemy) ⭐️ 7.0/10

Ptolemy 是一个面向 Apple Silicon 的开源模拟器项目，目标是在现代 Mac 上运行 Mac OS 9 和 Mac OS X，并提供 3D 加速支持。该项目在 Hacker News 上获得 92 分和 28 条评论，讨论集中在复古计算的实际用途上。现有信息未说明具体版本号、系统兼容范围或 3D 加速的实现方式与实测性能，因此这些能力目前只能视为项目目标，而非已验证的结果。

hackernews · ranger\_danger · 12月12日 14:46 · [社区讨论](https://news.ycombinator.com/item?id=50866006)

**「背景」** Ptolemy 是一个面向 Apple Silicon 的 PowerPC Mac 模拟器，可运行未经修改的 Mac OS 9.2.2 以及 Mac OS X 10.0 至 Leopard 10.5，使用各系统自带的驱动、Finder 和应用程序。其发布说明显示，Tiger 10.4.11 版本通过 Metal 调用 Mac 的 GPU，由 Tiger 自带的 ATI 驱动加速 Quartz Extreme 和 OpenGL。

**「影响」** 对需要在 Apple Silicon 上运行旧版 Mac 系统的用户而言，该项目提供了一个新的开源选择；有评论者提到正尝试在 Mac 上安装 Leopard，并认为该项目有帮助。不过，由于缺少兼容性清单和性能数据，实际可用性仍需自行验证。

**「社区讨论」** 有评论者为开发者因使用 AI 而道歉感到惋惜，认为这是不会盈利的兴趣项目，借助 AI 探索无可厚非。另有评论者分享了自己为 Mac OS 9 G4 项目寻找模拟器的经历，并指出部分工具宣称的“现代化”在迁移到实体设备后并不成立；还有人提到 Mac OS 9 不支持 G5，这解释了项目为何从 G4 起步。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/dadanobel/ptolemy">GitHub - dadanobel/ptolemy: A PowerPC-based Mac emulator for ...</a></li>
<li><a href="https://github.com/dadanobel/ptolemy/releases">Releases · dadanobel/ptolemy · GitHub</a></li>

</ul>
</details>

**标签**: `#emulation`, `#Apple Silicon`, `#retro-computing`, `#Mac OS 9`, `#open source`

---

<a id="item-tech-news-6"></a>
### [德州 429 个拟建数据中心项目中 67%尚无客户](https://www.solidot.org/story?sid=86153) ⭐️ 7.0/10

德州电网运营商 ERCOT 表示，在申请电力供应的 429 个拟建数据中心项目中，67% 尚未找到客户。传统数据中心运营商通常先落实客户再提交接入申请，而当前大量资本涌入 AI 领域，投机者试图将土地与电力资源打包成项目再向科技公司兜售。消息公布前，数据中心运营商 Nscale 因筹资困难暂停了一处为 Anthropic 提供算力的数据中心项目。

rss · Solidot · 12月12日 16:55

**「背景」** ERCOT 此次统计源于德州州长 Greg Abbott 要求对申请接入电网、用电负荷较大的拟建数据中心项目进行审计。ERCOT 在报告中还指出，大负荷设施已确定客户的可能性约为中等负荷设施的三倍。

**「对开发者和算力采购方的影响」** 对依赖第三方算力租赁的 AI 开发者和企业而言，Nscale 暂停西弗吉尼亚州为 Anthropic 提供算力的数据中心项目，说明已签约的算力供给也可能因融资问题延迟交付。ERCOT 的数据则提示，接入申请数量并不等于实际可建成的容量，采购方在评估未来算力供给时应区分已落实客户的项目与投机性申请。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.businessinsider.com/texas-ai-data-centers-ercot-audit-ownership-customers-2026-12">Two-Thirds of Proposed Texas Data Centers Have No Customers ...</a></li>
<li><a href="https://www.tipranks.com/news/nscale-pauses-anthropic-data-center-buildout-amid-funding-squeeze">Nscale Pauses Anthropic Data Center Buildout amid Funding ...</a></li>
<li><a href="https://247wallst.com/investing/2026/12/10/nebius-drops-7-and-is-down-34-in-a-month-as-nscales-paused-west-virginia-data-center-puts-ai-cloud-funding-in-focus/">Nebius Drops 7% and Is Down 34% in a Month as Nscale &#x27;s Paused ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/nscale-anthropic-data-center-hold-145802163.html">Nscale ’s Anthropic data center on hold as Nvidia’s austerity bites</a></li>

</ul>
</details>

**标签**: `#data centers`, `#AI infrastructure`, `#energy`, `#tech industry`, `#financial viability`

---

<a id="item-tech-news-7"></a>
### [科学家揭示灯塔水母返老还童的基因组机制](https://www.solidot.org/story?sid=86149) ⭐️ 7.0/10

研究团队从意大利海域采集灯塔水母（Turritopsis dohrnii）群体，在实验室连续培育 8 年，并用多组学测序与显微成像追踪其逆向发育的每个阶段。成年水母体在环境压力或衰老时依次经历“四叶期”“气泡期”，缩成包囊并分泌几丁质外壳，附着后长出匍匐茎和新的幼年水螅体，全程通常约一周。微观上细胞总数骤减约 8 倍，特化的肌肉、神经和黏液细胞经凋亡与自噬被大量清除，细胞增殖一度暂停，到包囊后期才恢复。逆向发育后的新生水螅体未积累新基因突变，端粒也未缩短，研究者据此认为该能力来自精准重启基因组中已有的程序，而非变异，理论上可无限重复。

rss · Solidot · 12月12日 15:29

**「背景」** 灯塔水母因能在成年水母体与幼年水螅体之间逆向发育，长期被视为“理论上不老不死”的生物。此前对其逆转过程多停留在现象观察，缺乏对细胞与基因组层面连续、完整的追踪；此次 8 年连续培养使研究者得以覆盖逆转的各个阶段。

**「影响」** 该结果把灯塔水母的“返老还童”与基因突变或端粒维持机制区分开，指向一种可被重启的既有发育程序，为研究细胞重编程与衰老相关机制提供了具体的对照案例。不过这是单一实验室培养体系的观察，相关机制能否推广到其他物种尚无证据。

**标签**: `#biology`, `#research`, `#multi-omics`, `#regeneration`, `#longevity`

---

<a id="item-tech-news-8"></a>
### [开源投影系统为桌游叠加氛围投影](https://github.com/McFredward/TableTop-Beamer) ⭐️ 6.0/10

GitHub 项目 TableTop-Beamer 是一个开源投影仪加摄像头的系统，可在实体桌游桌面上叠加氛围投影映射。该项目在 Hacker News 上被讨论，评论者将其与 DynamicLand/Realtalk 的投影加摄像头方案以及 Tilt Five 的 AR 眼镜方案相比较。目前公开信息仅有仓库链接，没有提供具体版本、硬件规格或实测效果，因此其实际可用性尚不明确。

hackernews · coconutrandom · 12月12日 17:02 · [社区讨论](https://news.ycombinator.com/item?id=50867196)

**「背景」** 这类“投影仪加摄像头俯拍桌面”的方案并非首次出现：Dynamicland 的 Realtalk 系统同样用顶置摄像头读取桌面上的纸张和实物，并把桌面本身当作计算与交互界面，只是它面向空间编程而非游戏。Tilt Five 则走 AR 眼镜路线，试图把全息影像叠加到实体桌游上。TableTop-Beamer 与它们思路相近，但采用开源硬件与投影映射，直接为实体桌游叠加氛围效果。

**「影响」** 对桌游玩家和开发者而言，这类方案的价值在于用投影辅助新手理解规则和潜在走法，有评论者明确表示希望借此加快第一局的学习。但评论也指出，制作场景和特效会增加主持人的准备负担，且项目尚未公布硬件兼容性或性能数据，实际部署前需自行验证。

**「社区讨论」** 有评论者认为这类投影会削弱“脑内剧场”的体验，并把购买素材、设计场景的负担压在游戏主持人身上；也有人反驳说，如果规则学习门槛阻碍了玩家，就应接受这类辅助工具。另有评论将其与 DynamicLand/Realtalk 和 Tilt Five 类比，认为作为编程环境用处有限，但作为游戏环境有潜力，且如今硬件更便宜、投影更亮。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dynamicland.org/2024/FAQ/">Dynamicland FAQ</a></li>
<li><a href="https://hackaday.com/2021/09/18/dynamicland-makes-the-whole-building-the-computer/">Dynamicland Makes The Whole Building The Computer | Hackaday</a></li>
<li><a href="https://newatlas.com/games/tilt-five-augmented-reality-tabletop-gaming-system/">AR system brings holographic board games to the table</a></li>

</ul>
</details>

**标签**: `#projection-mapping`, `#board-games`, `#open-source-hardware`, `#computer-vision`, `#interactive-displays`

---

<a id="item-tech-news-9"></a>
### [捷克政府因网络攻击关闭公民门户等 IT 系统](https://www.solidot.org/story?sid=86151) ⭐️ 6.0/10

捷克政府因网络攻击关闭了包括 Citizen Portal、PVS 和 eDoklady 在内的 IT 系统，并暂停了人口登记、身份证件、旅行文件及驾照相关的办理流程。政府表示正在努力恢复服务，但未确认攻击类型或攻击者身份。官方仅称出现了异常高的操作流量，入侵尝试的模式类似于 AI 工具的活动，这一说法尚未得到独立证实。

rss · Solidot · 12月12日 16:07

**「背景」** 捷克此次中断的 Citizen Portal、PVS 和 eDoklady 属于同一套底层服务：据外部报道，数字与信息局（DIA）在周六检测到针对公民门户的攻击尝试，随后断开相关系统，导致公民门户、公共行政门户和 eDoklady 数字身份证一并不可用。也就是说，人口登记、身份证件等线下办理暂停，是上游系统被隔离后的连带结果，而非各业务系统分别遭到入侵。

**「实际影响」** 在服务恢复前，需要办理人口登记、身份证件、旅行文件或驾照的捷克居民将无法通过上述系统完成相关手续，只能等待官方恢复通知。

<details><summary>参考链接</summary>
<ul>
<li>Czech government shuts down IT systems to contain cyberattack</li>
<li>Cyberattack disrupts Czech government websites and eDoklady digital IDs - Prague, Czech Republic</li>
<li>Czechia suspends government portals, digital ID service after cyberattack | The Record from Recorded Future News</li>

</ul>
</details>

**标签**: `#cybersecurity`, `#government IT`, `#incident response`, `#AI-assisted attacks`

---