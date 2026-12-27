# AI 智慧圆桌｜AI Brainstorming & Decision Support

Seat a panel tailored to your decision — the people who bear the consequences, an insider, an outside view, a pre-mortem, a rival plan — let each analyze independently in parallel, then see where they disagree, what only one of them noticed, and what the whole table missed.

重大决策只听一个 AI 容易偏，日常想点子也容易卡在同一个思路里。这个 skill 按你的问题现排一桌：会为这个决定买单的人、这一行的内行、只看同类先例的旁观者、假设事情已经失败往回倒推的人、拿出另一套方案跟你唱对台戏的人……每一席各自独立分析，再把分歧、只有一席看到的点和整桌都漏掉的地方摆到一起，最后收成一个你能动手的建议。选方向、做产品、打磨选题，都可以拉一桌看看。

## 什么事可以拉个圆桌

- **大事拿不定主意**：换工作、做自己的产品、调整业务方向，让不同视角把各自看重的东西讲清楚。“我该不该辞职做自己的 AI 产品？圆桌看看。”
- **产品想法还差一口气**：有人看用户，有人看工程，有人看增长，看看同一个想法在他们眼里分别卡在哪里。“这个工具做出来了，为什么大家只试一次就走？圆桌看看。”
- **选题和表达找不到突破口**：从观众、外行、同行等角度各出一版思路。“这个短视频选题怎么讲，观众才愿意听下去？用圆桌分析一下。”
- **想法太顺，反而不踏实**：选几个会提出不同问题的视角，看看你默认成立的前提。“这个方案我越想越对，圆桌找几个会不同意的视角来看看。”

## 它怎么工作

1. **框问题**：把你要决定什么、有哪些选项、你的处境和约束整理成一份简报；缺关键信息时一次问全。
2. **排座**：按问题现排 3–5 席。每一席写清楚站在谁的立场、看重什么、去查什么、容易漏什么。至少一席是承担后果的人，至少一席用决策研究里的方法（外部视角、前事后检验、替代方案）。
3. **独立分析**：每一席一个子代理，并行，互相看不到。各自交回判断、理由、只有自己看得到的东西，以及什么证据会让它改主意。
4. **汇总**：先把每一席独有的观点列出来，再合并，免得少数意见被多数淹掉。分歧分成三类：事实之争去查，预测之争看同类先例的基率，价值取舍交给你来定。
5. **收尾**：给出怎么做、什么情况下改主意、几天内就能做的最便宜的检验、第一步。

高风险决策可以加一道**漏网检查**（一个没参与的评审专门找被忽略的少数意见），查不清的分歧可以让对立两席**对质**一轮。

你也可以点名：“用芒格的角度看看”。这一席会当场从此人公开的决策和著作里查证后再分析。

## v2 改了什么

v1 从 11 位预制的名人人设里挑 2–4 位。后来对照发现，只有名字和标签的人设，和不带人设的模型给出的建议差不多。同一个模型换几个名人口吻，说的还是那几条理由。人选和素材也和女娲重合太多。v2 换成按问题排座，靠立场、信息和方法拉开差异；汇总改成先保少数意见、按分歧类型分别处理。设计依据和参考作品见下方致谢。

## 安装

Claude Code：

```bash
git clone https://github.com/ruodou233/wisdom-roundtable.git ~/.claude/skills/wisdom-roundtable
```

Codex：

```bash
git clone https://github.com/ruodou233/wisdom-roundtable.git ~/.agents/skills/wisdom-roundtable
```

其他支持 SKILL.md 的平台：放入其 skills 目录即可。没有并行子代理的平台会逐席分开写，独立性弱一些。

## 致谢

这一版参考了下面这些作品和研究。只借了思路的作品，文字都是重新写的；女娲的版权声明见 [LICENSE](LICENSE)。

**Skill 和工具**

- [女娲 nuwa-skill](https://github.com/alchaincyf/nuwa-skill)（花叔，MIT）：v1 的人物结构和部分内容改编自它。v2 不再内置人物，想要更深的单人视角时推荐配合女娲使用。
- [karpathy/llm-council](https://github.com/karpathy/llm-council)：先各自作答、再汇总的议会原型。
- [aiwithremy/claude-skills-llm-council](https://github.com/aiwithremy/claude-skills-llm-council)：用思维风格代替名人、刻意设计张力，以及「大家都漏了什么」「先做的一件事」。
- [harshilmathur/autodecision](https://github.com/harshilmathur/autodecision)（MIT）：每个视角写明优化目标和已知盲区；敏感性分析找「假设变到多少结论就翻转」；单个评审代理代替多个互评。
- [ktfright/dynamic-board-skill](https://github.com/ktfright/dynamic-board-skill)（MIT）：按问题排座、第一人称的受众席、「最便宜的 48 小时检验」、记录谁改了立场。
- [MADEVAL/Pre-Mortem-Skill](https://github.com/MADEVAL/Pre-Mortem-Skill)：前事后检验的落地写法，包括平凡死法、外因内因都要有、缺口自查。
- [lijigang/ljg-skill-roundtable](https://github.com/lijigang/ljg-skill-roundtable)（MIT）：「张力网络」和领域外的「意外视角」，主持人只追最深的一条裂缝。
- [jiangjiax/counsel 参谋](https://github.com/jiangjiax/counsel)：私董会流程，先补关键事实、再独立发言，按冲突维度展开。

**研究**

- Rohit Krishnan, [LLM councils show groupthink](https://www.strangeloopcanon.com/p/llm-councils-show-groupthink)（2026）：议会汇总会丢掉大部分只有一家提出的好点子。
- Stasser & Titus (1985)：群体讨论偏向大家都知道的信息，只有一人掌握的信息容易丢。
- Gary Klein, [Performing a Project Premortem](https://hbr.org/2007/09/performing-a-project-premortem)（HBR 2007）；Mitchell, Russo & Pennington (1989)：前事后检验。
- Kahneman & Lovallo (1993)、Flyvbjerg：外部视角与参考类预测。Kahneman, Sibony & Sunstein《Noise》(2021)：先独立判断再讨论。
- Schweiger, Sandberg & Ragan (1986)；Nemeth 等 (2001)：辩证质询、指派的唱反调和真实异见的对比。
- 多智能体辩论与人设研究：Du 等 (2023)、Liang 等 (2023)、Wang 等 (2024)、[Stop Overvaluing Multi-Agent Debate](https://arxiv.org/abs/2502.08788) (2025)、[Debate or Vote](https://arxiv.org/abs/2508.17536) (2025)、[Talk Isn't Always Cheap](https://arxiv.org/abs/2509.05396) (2025)、SPP (Wang 等 2023)、[Personas in System Prompts](https://arxiv.org/abs/2311.10054) (Zheng 等 2023)、ChatEval (Chan 等 2023)、Wenger & Kenett (2025)。
- CFAR 的 Double Crux：找出会让双方改主意的那个点。

<!-- skill-support -->
<a id="skill-help"></a>

## 联系与反馈

> 我在用[错误乱码](https://github.com/ruodou233#找到我)免费分享的「[智慧圆桌](https://github.com/ruodou233/wisdom-roundtable)」。有建议、需要帮助，或者想定制新功能，都可以让 AI 帮你[反馈](https://github.com/ruodou233/wisdom-roundtable/issues/new)或提交 PR。

<details>
<summary>联系方式和更新设置</summary>

小红书「错误乱码」 · 微信公众号「能工智人错误乱码」 · B 站「若逗道人」

[版本](https://github.com/ruodou233/wisdom-roundtable/tags) · [更新说明](https://github.com/ruodou233/wisdom-roundtable/releases)　发现新版时，助手会简述变化，问你要不要更新。平时不额外提示版本。想自动检查，可以告诉助手“以后用时帮我查新版”。说“不再提示和检查”即可关闭。支持 Python 3.9+ 的助手可在技能目录运行 `python3 -I scripts/skill_update.py --online`，读取 GitHub 公开版本清单，缓存 24 小时。GitHub 能看到请求来源。脚本不上传对话或本地文件，也不自动安装。

</details>
<!-- /skill-support -->

## 相关 Skill 推荐

- [domain-explorer](https://github.com/ruodou233/domain-explorer)：速通新领域：入门、转行、选课题，先把来龙去脉和各路说法弄明白<br>Get up to speed on a new topic through its history, competing approaches, expert debates, and practical experience.
- [improve-product-plan](https://github.com/ruodou233/improve-product-plan)：想做成一个作品？把应用、工具、自动化和游戏想法打磨成能开工的方案<br>Plan product requirements and MVP scope, then produce a development spec with milestones and acceptance criteria.
- [de-ai-taste](https://github.com/ruodou233/de-ai-taste)：AI 写的中文一眼就能看出来？逐条找出 AI 味、给出具体修改建议，让文章、讲稿和文案读起来像你写的。<br>Review AI-written Chinese and suggest edits to remove formulaic phrasing while preserving the author's voice.

完整目录见 [GitHub 主页](https://github.com/ruodou233)。

## License

MIT。第三方版权声明见 [LICENSE](LICENSE)。
