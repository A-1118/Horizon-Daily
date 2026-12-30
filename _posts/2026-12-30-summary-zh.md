---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 25 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [glibc 26 年本地提权漏洞：无需密码获取 root](#item-tech-news-1) ⭐️ 8.0/10
2. [ConfusedTCP：Linux 默认配置下的远程内核内存损坏漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [Google 披露 Gemini 测试环境遭未授权数据外泄](#item-tech-news-3) ⭐️ 8.0/10
4. [MIT 团队用工程菌将塑料转化为食品原料](#item-tech-news-4) ⭐️ 7.0/10
5. [EWM：用 Emacs 管理的 Wayland 合成器](#item-tech-news-5) ⭐️ 6.0/10
6. [CCC 演讲：隐私是手段而非目标](#item-tech-news-6) ⭐️ 6.0/10
7. [欧洲电力实时仪表盘展示发电结构、跨境流动与电价](#item-tech-news-7) ⭐️ 6.0/10
8. [CCC 演讲：从零训练 10M 参数小模型](#item-tech-news-8) ⭐️ 6.0/10
9. [六大媒体评论版面中 5.5% 文章被标记为 AI 生成或辅助](#item-tech-news-9) ⭐️ 6.0/10
10. [研究：时差对总睡眠时长影响短暂，REM 睡眠恢复更慢](#item-tech-news-10) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 26 年本地提权漏洞：无需密码获取 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一项安全研究披露了 glibc 中一个存在约 26 年的本地权限提升漏洞，攻击者可在无需密码的情况下获取 root 权限。研究将根因追溯到特权环境变量的不安全字符串与字符集处理：glibc 的特权环境变量黑名单遗漏了 OUTPUT\_CHARSET，而字符集名称可携带可编程替换规则，未知选项被忽略，攻击者借此夹带字节；以 NUL 分隔的字符串列表在 UTF-7 编码下使 NUL 变为 +AA，从而改变 strlen 等函数计算的长度。该漏洞影响使用 glibc 的 Linux 系统，但来源未提供受影响版本范围或修复状态。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 在程序以安全执行模式（secure-execution mode）运行时，会过滤可能影响特权进程的环境变量，但据外部报道，它此前未过滤 \`OUTPUT\_CHARSET\`。外部报道还提到，相关修复将 \`getenv\(&quot;OUTPUT\_CHARSET&quot;\)\` 改为 \`libc\_secure\_getenv\(&quot;OUTPUT\_CHARSET&quot;\)\`，并把该变量加入过滤名单。

**「影响与应对」** 由于漏洞位于 glibc 的环境变量与字符集解析路径，任何依赖 glibc 处理特权环境变量的本地用户都可能借此提升至 root，系统管理员应关注 glibc 的修复更新并限制不可信用户对相关特权环境变量的控制。

**「社区讨论」** 有评论者将问题归因于过多不必要的字符串操作，并逐条列举了黑名单遗漏、字符集名称可编程、未知选项被忽略以及 NUL 分隔列表在 UTF-7 下改变长度等环节。另有评论者表示文章未提供 exploit.py，因此无法自行验证漏洞是否在其环境中生效。

<details><summary>参考链接</summary>
<ul>
<li>glibc local root bug, CVE-2026-136270 · Wakefield</li>
<li>26-Year-Old Linux glibc Security Flaws Let Attackers Escalate Privileges and Execute Code</li>

</ul>
</details>

**标签**: `#security`, `#glibc`, `#linux`, `#vulnerability-research`, `#privilege-escalation`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP：Linux 默认配置下的远程内核内存损坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

ConfusedTCP 是一个可在默认配置下远程触发的 Linux 内核内存损坏漏洞，披露内容包含技术写文和临时缓解措施。社区讨论指出，所谓“影响所有系统”的说法并不准确，Linux 7.4 不受影响；同时，修复针对的是 ICMPv4，而 ICMPv6 中 IPv4 映射地址的反向情形仍可能存在，但只会覆盖错误路由，不会造成内存损坏。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该漏洞被编号为 CVE-2026-157840，披露者 Juan Agustin Niccolini 在获得内核项目分配的编号后公开了技术细节。据 oss-security 列表中的公告，受影响范围从 Linux 3.6（2012-09-30）延续到 7.4。

**「缓解与兼容性」** 邮件列表归档中的 iptables 缓解命令因部分内容被识别为邮箱地址而出现错乱，社区给出了修正后的命令：sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 &quot;0&gt;&gt;22&amp;0x3C@20=0x7f000006&quot; -j DROP。系统管理员在应用该规则前应核对命令完整性，并注意 Linux 7.4 不受此漏洞影响。

**「社区讨论」** 有评论者提到 OpenBSD 曾移除 IPv6 套接字使用 IPv4 的能力，认为这类功能会增加内核复杂度；也有人质疑漏洞为何常在补丁发布后才公开，并指出“普遍影响”的说法被夸大。另有评论者提醒，ICMPv6 中 IPv4 映射地址的反向情形仍可能覆盖错误路由，但不会导致内存损坏。

<details><summary>参考链接</summary>
<ul>
<li>oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel memory corruption on default configuration from v3.6 (2012-09-30) to v7.4</li>
<li>Remote Linux TCP flaw can corrupt kernel memory on default configs · freenode</li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#tcp-ip`, `#ipv6`, `#memory-corruption`

---

<a id="item-tech-news-3"></a>
### [Google 披露 Gemini 测试环境遭未授权数据外泄](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google 官方博客称，12 月 24 日至 25 日，其一个托管 Gemini 模型的独立云测试环境遭到入侵，攻击者利用涉及一名员工凭证的漏洞，拷贝了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 模型代码的副本。Google 表示已切断攻击者访问，目前没有迹象表明模型遭到篡改、有内部人员参与，或客户数据、用户数据及训练数据被未经授权访问，也未发现攻击者接触过包括尚未发布的下一代模型在内的其他模型。Google 正与执法部门合作调查并查明攻击者身份。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「事件背景」** Google 官方博客称，12 月 24 日至 25 日，一个托管 Gemini 模型的独立云测试环境遭到入侵，攻击者利用涉及一名员工凭证的漏洞，拷贝了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 模型代码的副本。Google 表示已切断攻击者访问，目前没有迹象表明模型被篡改、有内部人员参与，或客户数据、用户数据及训练数据被未经授权访问，也未发现攻击者接触过包括尚未发布的下一代模型在内的其他模型；公司正与执法部门合作调查。

**「影响与关注点」** 此次事件的核心损失是专有模型代码外泄，而非用户数据泄露，因此受影响的主要是 Google 自身的模型知识产权。由于 Google 称攻击者仅接触了这两个模型的代码副本、未触及训练数据或其他模型，外部用户目前没有已知的兼容性或数据安全影响；但调查仍在进行，攻击者身份尚未查明。

**「社区讨论」** 有评论者认为，Google 在零信任、安全密钥等防护措施下仍发生此类入侵值得警惕，并指出专有模型代码流失对 Google 是重大损失。另有评论者质疑博客表述含糊：开头说攻击者获取了两个“广泛可用”AI 模型版本的代码副本，后文又称未发现其访问其他模型，因此推测被窃取的可能是推理引擎等组件。也有评论者好奇 Google 为何主动公开一起未影响用户数据的事件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>

</ul>
</details>

**标签**: `#AI security`, `#data exfiltration`, `#Google`, `#model IP`, `#industry news`

---

<a id="item-tech-news-4"></a>
### [MIT 团队用工程菌将塑料转化为食品原料](https://www.solidot.org/story?sid=86283) ⭐️ 7.0/10

MIT 研究团队在《自然·化学工程》发表研究，通过基因工程改造贝利阿西尼托杆菌，使其能够利用塑料分解产生的二羧酸链合成维生素和蛋白质等营养物质。该工艺分两阶段：先在强酸环境下将塑料分解为不同长度的二羧酸链，再由改造后的细菌将其转化为营养物质，团队还将其与燕麦、糖等混合制成蛋白棒原型。不过，该细菌尚未获准作为食品原料使用，产品进入食品领域前仍需通过严格安全评估，并去除塑料中的染料、重金属等杂质。

rss · Solidot · 12月29日 07:29

**「技术背景」** 聚乙烯等塑料富含碳元素，但因分子结构稳定，难以被生物直接利用。贝利阿西尼托杆菌代谢能力较强，常用于生物分子合成；研究团队通过基因工程使其能够利用含 5 个和 7 个碳原子的二羧酸链，这些化合物进入细胞后参与柠檬酸循环，为细胞供能并转化为合成其他分子的基础原料。

**「实际影响」** 该研究为塑料废弃物的资源化利用提供了新路径，但距离食品应用仍有明显距离：细菌本身尚未获得食品原料许可，且塑料中的染料、重金属等杂质需要先行去除，相关产品必须经过严格的安全评估。

**标签**: `#bioengineering`, `#plastic recycling`, `#synthetic biology`, `#sustainability`, `#research`

---

<a id="item-tech-news-5"></a>
### [EWM：用 Emacs 管理的 Wayland 合成器](https://codeberg.org/ezemtsov/ewm) ⭐️ 6.0/10

EWM（Emacs Wayland Manager）是一个用 Emacs 管理 Wayland 合成器的开源项目，托管在 Codeberg 上。项目在 Hacker News 上获得了一些关注，但提交内容本身缺少技术细节和文档，讨论也较为有限。

hackernews · long\_\_\_\_cat · 12月29日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=51099258)

**「背景」** EWM 是一个用 Rust 编写、基于 Smithay 的 Wayland 合成器，以动态模块形式运行在 Emacs 会话内，图形应用会显示为普通 Emacs 缓冲区，并沿用 Emacs 的命令、键绑定和工作流进行管理。

**「社区讨论」** 有评论者表示自己正在使用 EWM，并称通过 elisp 随时调整桌面配置带来了显著的生产力提升；另一位评论者则认为这是 Emacs 社区多年愿望的实现，但自己仍因不喜欢 Wayland 而留在 X11。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://codeberg.org/ezemtsov/ewm">ezemtsov/ewm: ewm - Emacs Wayland Manager - Codeberg.org</a></li>
<li><a href="https://codeberg.org/ezemtsov/ewm/wiki">Home - ezemtsov/ewm - Codeberg.org</a></li>

</ul>
</details>

**标签**: `#Emacs`, `#Wayland`, `#Linux desktop`, `#open source`, `#compositor`

---

<a id="item-tech-news-6"></a>
### [CCC 演讲：隐私是手段而非目标](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 6.0/10

在 40C3 大会上，一场题为“我们忘记了隐私是手段而非目标”的演讲提出，隐私常被当作目的本身，而非实现其他目标的手段。演讲者据此讨论了隐私增强技术（PETs）的定位问题，并延伸到恶意使用、算法成瘾等超出隐私范畴的议题。由于目前仅有标题、链接和评论，演讲的具体论证与结论尚无法核实。

hackernews · layer8 · 12月29日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=51108394)

**「背景」** 该演讲来自 40C3 大会，主题是重新审视隐私工程流程，诊断隐私增强技术（PETs）在何种情况下不足以支撑“部署已保护隐私”的主张。演讲者认为，随着隐私从活动人士的诉求变成监管、资助项目、产品开发和政策关注的中心，人们容易把隐私本身当作目标，而忽略它原本服务于什么。

**「社区讨论」** 有评论者认为，PETs 在技术上确实解决了其针对的问题，而反对大型科技公司或算法成瘾属于另一类议题，不应与隐私混为一谈。另有评论者指出，演讲似乎把 PETs 等同于隐私，再据此主张超越隐私，但更准确的说法应是 PETs 不等于隐私，隐私本身仍是目标。还有评论者主张，人权本身就是目的，将其视为手段会引入功利主义的解释空间。

<details><summary>参考链接</summary>
<ul>
<li>We have forgotten that privacy is a means, not a goal - media.ccc.de</li>
<li>[40c3] We have forgotten that privacy is a means, not a goal</li>
<li>Chaos Computer Club - 40C3: Model Citizens (opus)</li>

</ul>
</details>

**标签**: `#privacy`, `#privacy-enhancing technologies`, `#digital rights`, `#surveillance`, `#policy`

---

<a id="item-tech-news-7"></a>
### [欧洲电力实时仪表盘展示发电结构、跨境流动与电价](https://380kv.eu/) ⭐️ 6.0/10

380kv.eu 是一个实时仪表盘，展示欧洲各国的电力发电结构、跨境电力流动和电价。该网站按国家呈现具体数据，例如法国以核电为主，德国以风电为主，意大利以天然气为主，挪威以水电为主。评论者指出，该工具还显示了跨境交易价格，例如法国向瑞士输电的价格与瑞士向意大利输电的价格存在明显差异。

hackernews · plurby · 12月29日 16:56 · [社区讨论](https://news.ycombinator.com/item?id=51106419)

**「背景」** 欧洲已有多个实时电力地图工具，例如 50 Hz 的 Live electricity map of Europe，可按发电来源、消费、跨境流动、CO₂ 和电厂展示数据。380kv.eu 同样提供按国家查看的实时电力地图，展示电力生产与流向，并进一步呈现发电结构、跨境潮流和价格。

**「社区讨论」** 有评论者认为，该仪表盘按国家展示的发电结构差异很有信息量，并希望它能进一步说明进口电力在出口国是由哪些能源构成的。另有评论者根据页面数据指出，法国正在向周边国家大量输电，而瑞士在法国与意大利之间的转售中获得了价差。

<details><summary>参考链接</summary>
<ul>
<li>380kv.eu: Europe&#x27;s electricity, live, by country</li>
<li>Live electricity map of Europe · 50 Hz</li>

</ul>
</details>

**标签**: `#energy`, `#data-visualization`, `#web-app`, `#infrastructure`, `#europe`

---

<a id="item-tech-news-8"></a>
### [CCC 演讲：从零训练 10M 参数小模型](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 6.0/10

在第四十届 Chaos Communication Conference 上，Aurelie Herbelot 用 38 分钟介绍了团队如何从零训练一个 10M 参数的语言模型。据社区总结，他们通过一个 Flask 应用以对话方式训练模型，并用约 3e5 词训练了名为 Botchen 的聊天机器人，引导其角色关注小动物和环保议题。团队将这项工作部分定位为艺术项目，意在普及 LLM 能力并暴露其缺陷。

hackernews · freelaptops · 12月29日 16:30 · [社区讨论](https://news.ycombinator.com/item?id=51106023)

**「背景」** 该演讲由计算语言学家 Aurelie Herbelot 在 2026 年第 40 届 Chaos Communication Congress 上作，她长期专注于小型语言模型研究。据社区评论转述，她和团队用 Flask 应用通过对话方式训练了一个 10M 参数的语言模型，并曾用类似工具在约 30 万词的数据上训练出名为 Botchen 的聊天机器人，引导其形成对小动物和环保的兴趣。

**「社区讨论」** 有评论者希望演讲能更深入解释幻灯片中列出的模型遗漏现象，例如否定、量化、模态等未在语言表层形式中表达的内容，并追问这些遗漏的界定与成因。另有评论者询问 8GB 显存是否足以复现，也有人对这类训练提出安全方面的质疑。

<details><summary>参考链接</summary>
<ul>
<li>[40c3] Small, quirky, needy: building language models from scratch</li>
<li>Aurelie Herbelot builds tiny chatbots from scratch to challenge monolithic LLMs | LavX News</li>

</ul>
</details>

**标签**: `#language models`, `#training from scratch`, `#small models`, `#LLM limitations`, `#conference talk`

---

<a id="item-tech-news-9"></a>
### [六大媒体评论版面中 5.5% 文章被标记为 AI 生成或辅助](https://www.solidot.org/story?sid=86289) ⭐️ 6.0/10

一项针对《华盛顿邮报》、《华尔街日报》、《纽约时报》、《金融时报》、《经济学人》和《大西洋月刊》六家媒体 2025 年 9 月 1 日至 2026 年 11 月 19 日间发表的 13,743 篇评论文章的分析显示，5.5% 被标记为 AI 生成或 AI 辅助（如用 AI 润色），其中 352 篇完全由 AI 生成。被标记为 AI 的比例从 2025 年秋季的 2.1% 升至 2026 年春季的 4.2%，但近几个月有所下降。《华尔街日报》完全由 AI 生成的评论文章最多，达 148 篇，占 352 篇的 42%。

rss · Solidot · 12月29日 13:16

**「背景」** 今年夏天，亿万富翁、前对冲基金经理 Stanley Druckenmiller 拒绝为一篇投稿给《华尔街日报》的 AI 生成评论《Let the Bond Market Speak》道歉；读者发现该文语言风格与大模型相似后，他回应称自己现在写什么都用 AI，就像做数学题用计算器。上述分析中的完全 AI 生成文章就包括他的专栏文章。

**「影响」** 对媒体编辑和投稿作者而言，这一数据意味着评论版面的 AI 使用已需要被识别和披露；分析未说明标记方法，因此 5.5% 应视为该分析口径下的估计，而非各媒体确认的官方比例。

**标签**: `#AI-generated content`, `#media industry`, `#AI adoption`, `#content analysis`, `#editorial publishing`

---

<a id="item-tech-news-10"></a>
### [研究：时差对总睡眠时长影响短暂，REM 睡眠恢复更慢](https://www.solidot.org/story?sid=86284) ⭐️ 6.0/10

发表在《eClinical Medicine》上的一项研究分析了 68,229 名 Google Health 用户在 2025 年 6 月 7 日至 2026 年 6 月 8 日期间的 92,864 次跨时区旅行（跨越至少 2 个时区），依据可穿戴传感器数据评估总睡眠时长和快速眼动（REM）睡眠的每日偏差。结果显示，总睡眠时长通常在 24-48 小时内恢复，而 REM 睡眠需要更长时间；向东跨越多个时区时，REM 睡眠最长需要 14 天才能恢复正常。

rss · Solidot · 12月29日 08:51

**「背景」** 时差反应源于人体昼夜节律与目的地当地时间不同步，可穿戴设备能够连续记录睡眠时长和睡眠分期，使研究者得以在大量旅行事件中量化恢复过程。该研究为观察性分析，摘要未提供样本筛选、偏差校正等方法细节。

**「实际影响」** 对跨时区旅行者而言，仅凭总睡眠时长判断是否已适应时区可能不够，向东跨越多个时区后 REM 睡眠的恢复可能持续更久；依赖睡眠分期数据的健康应用在评估时差恢复时也应考虑这一差异。

**标签**: `#wearable data`, `#sleep science`, `#health tech`, `#observational study`, `#time zones`

---