<p>
  <a href="https://www.aihero.dev/s/skills-newsletter">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skills-repo-dark_2x.png">
      <source media="(prefers-color-scheme: light)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png">
      <img alt="Skills" src="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png" width="369">
    </picture>
  </a>
</p>

# 给真正做工程的人用的 Skills

[English](README.md) | **简体中文**

[![skills.sh](https://skills.sh/b/mattpocock/skills)](https://skills.sh/mattpocock/skills)

这是我每天都在用的 agent skills，用来做真正的工程，而不是凭感觉写代码（vibe coding）。

开发真实的应用很难。GSD、BMAD、Spec-Kit 这类方法试图通过接管整个流程来帮忙。但在这个过程中，它们也夺走了你的控制权，让流程中的 bug 难以定位和解决。

这些 skills 的设计目标是小巧、易于改造、可以自由组合。它们适用于任何模型，背后是几十年的工程经验。尽管拿去折腾，把它们改成你自己的样子。祝你用得开心。

如果你想跟进这些 skills 的变化，以及我之后新建的 skills，可以和大约 60,000 名开发者一起订阅我的 newsletter：

[订阅 Newsletter](https://www.aihero.dev/s/skills-newsletter)

## 安装（30 秒完成设置）

插件会自动更新。[skills.sh](https://skills.sh/mattpocock/skills) 会把可编辑的文件复制到你的项目里，之后由你手动更新。每个 agent 只选一种安装方式，因为两种都装会让每个 skill 出现两次。

### 1. 获取 skills

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

默认自动更新。

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

启动时自动更新。

</details>

<details>
<summary><strong>GitHub Copilot</strong>（CLI 和 VS Code）</summary>

```bash
copilot plugin marketplace add mattpocock/skills
copilot plugin install mattpocock-skills@mattpocock
```

然后，一次性地把下面内容加入 `~/.copilot/settings.json`：

```json
{
  "extraKnownMarketplaces": {
    "mattpocock": { "source": { "source": "github", "repo": "mattpocock/skills" }, "autoUpdate": true }
  }
}
```

在 VS Code 中运行 **Chat: Install Plugin From Source**，并输入 `https://github.com/mattpocock/skills`。它会每天更新。

</details>

<details>
<summary><strong>Gemini CLI</strong>（手动更新）</summary>

```bash
gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering
gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity
```

重新运行这两条命令即可更新。

</details>

<details>
<summary><strong>其他 agent，或可编辑文件</strong>（手动更新）</summary>

```bash
npx skills@latest add mattpocock/skills -a <agent>  # cursor、opencode、devin、windsurf、amp、pi；省略 -a 可自行选择
```

当安装程序询问要取哪些 skills 时，请包含 `setup-matt-pocock-skills`。更新时运行 `npx skills@latest update`；想获取新增的 skills，重新运行 `add`。

如果想严格按照某个 commit 时的样子安装单个 skill，请固定安装程序版本，并使用完整的 SHA：

```bash
npx skills@1.10.1 add https://github.com/mattpocock/skills/tree/<full-sha>/skills/engineering/domain-modeling --copy
```

`skills-lock.json` 会记录它来自哪个 commit。

</details>

### 2. 运行 `/setup-matt-pocock-skills`

在你的 agent 中，每个仓库运行一次。它会：

- 问你想用哪个 issue tracker（GitHub、GitLab、本地文件，或你描述的任何其他方式）
- 问你给 ticket 做 triage 时使用哪些 labels（`/triage` 会用到这些 labels）
- 问你想把我们创建的文档保存在哪里

### 3. 搞定，你已经准备好了。

## 这些 Skills 为什么存在

我做这些 skills，是为了修复我在使用 Claude Code、Codex 和其他 coding agents 时看到的常见失败模式。

### #1：Agent 没有做我想要的事

> “没有人确切知道自己想要什么”
>
> David Thomas 和 Andrew Hunt，[The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题**。软件开发中最常见的失败模式是错位。你以为开发者知道你想要什么。等你看到他们做出来的东西，才意识到他们根本没有理解你。

在 AI 时代也是一样。你和 agent 之间存在沟通鸿沟。解决办法是来一次 **grilling session**（追问式讨论）：让 agent 就你正在构建的东西向你提出详细的问题。

**解决办法**是使用：

- [`/grill-me`](./skills/productivity/grill-me/SKILL.md)：用于非代码场景
- [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md)：和 [`/grill-me`](./skills/productivity/grill-me/SKILL.md) 相同，但多了一些好东西（见下文）

这是我最受欢迎的 skills。它们能帮助你在开始之前先和 agent 对齐，并深入思考你正在做的改变。每次你想做改动时，都应该使用它们。

### #2：Agent 太啰嗦了

> 有了通用语言（ubiquitous language），开发者之间的对话以及代码的表达，都源自同一个领域模型。
>
> Eric Evans，[Domain-Driven-Design](https://www.amazon.co.uk/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215)

**问题**：在项目开始时，开发者和他们所服务的人（领域专家）通常说着不同的语言。

我和我的 agents 之间也有同样的张力。Agents 通常被丢进一个项目里，被要求自己搞清楚行话。于是他们用 20 个词去表达本可以用 1 个词说清的事情。

**解决办法**是建立一种共享语言。它是一份文档，帮助 agents 解读项目中使用的行话。

<details>
<summary>
示例
</summary>

这是我 `course-video-manager` 仓库中的一个[术语表](https://github.com/mattpocock/course-video-manager/blob/076a5a7a182db0fe1e62971dd7a68bcadf010f1c/CONTEXT.md)示例（在那个固定的 commit 中它仍叫 `CONTEXT.md`，那是在这些 skills 更改命名约定之前）。哪一个更容易读？

- **之前**：“当课程中某个章节里的一节课变成‘真实的’（即在文件系统中占有一个位置）时，会出现问题”
- **之后**：“materialization cascade（物化级联）有问题”

这种简洁性会在一次又一次的会话中持续带来回报。

</details>

这已经内置在 [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) 中。它是一次追问式讨论，但它帮助你与 AI 建立共享语言，并把难以解释的决策记录在 ADR 中。

很难说清它到底有多强大。它可能是这个仓库里最酷的技巧。试一试，你就知道了。

> [!TIP]
> 共享语言还有许多其他好处，不只是减少啰嗦：
>
> - **变量、函数和文件的命名保持一致**，都使用共享语言
> - 因此，**agent 更容易在代码库中导航**
> - agent **花在思考上的 tokens 也更少**，因为它可以使用更简洁的语言

### #3：代码跑不通

> “始终迈出小而审慎的步伐。反馈的速度就是你的速度上限。永远不要接手一项太大的任务。”
>
> David Thomas 和 Andrew Hunt，[The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题**：假设你和 agent 已经对齐了要构建什么。当 agent 还是产出一堆垃圾时，会发生什么？

这时你需要检查你的反馈回路。如果没有关于代码实际运行情况的反馈，agent 就只能盲飞。

**解决办法**：你需要通常那一套反馈回路：静态类型、浏览器访问和自动化测试。

对于自动化测试，red-green-refactor（红、绿、重构）循环至关重要。它会让 agent 先写一个失败的测试，然后修复这个测试。这样就能给 agent 提供一致的反馈，让它产出好得多的代码。

我做了一个 **[`/tdd`](./skills/engineering/tdd/SKILL.md) skill**，你可以把它插入任何项目。它鼓励 red-green-refactor，并给 agent 提供大量关于如何写好测试的指导。

为了调试，我还做了一个 **[`/diagnosing-bugs`](./skills/engineering/diagnosing-bugs/SKILL.md)** skill，它把调试的最佳实践包装成一个有纪律的循环，按阶段逐层把关。

### #4：我们造出了一团烂泥

> “每天都投资于系统的设计。”
>
> Kent Beck，[Extreme Programming Explained](https://www.amazon.co.uk/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)

> “最好的模块是深的。它们通过一个简单的接口提供大量功能。”
>
> John Ousterhout，[A Philosophy Of Software Design](https://www.amazon.co.uk/Philosophy-Software-Design-2nd/dp/173210221X)

**问题**：大多数用 agents 构建的应用都很复杂，而且难以修改。因为 agents 可以极大地加速编码，它们也加速了软件熵的增长。代码库以前所未有的速度变得越来越复杂。

**解决办法**是采取一种全新的方式来应对 AI 驱动的开发：关心代码的设计。

这已经内置在这些 skills 的每一层中：

- [`/to-spec`](./skills/engineering/to-spec/SKILL.md) 会就你正在接触的模块向你提问，然后创建一份 spec

而至关重要的是，[`/improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md) 会扫描代码库，寻找可以深化的机会，并把候选方案呈现给你。我建议每隔几天在你的代码库上运行一次。它是一次勘察，而不是一次救援：对于真正老旧的代码库，它会找到真正的候选方案，但不会替你把烂摊子整理干净。

### 总结

软件工程的基本功比以往任何时候都更重要。这些 skills 是我把这些基本功浓缩成可重复实践的一次最佳尝试，目的是帮助你交付职业生涯中最好的应用。祝你用得开心。

## 参考

这些 skills 按一条轴线划分：谁可以调用它们。**用户调用（User-invoked）**的 skills 只有在你输入它们时才能触达（例如 `/grill-me`）；它们的工作是编排。**模型调用（Model-invoked）**的 skills 可以由你调用，也可以由 agent 在任务合适时自动触达；它们承载着可复用的纪律。用户调用的 skill 可以调用模型调用的 skills，但永远不能调用另一个用户调用的 skill。

### Engineering（工程）

我每天用于代码工作的 skills。

**用户调用**

- **[ask-matt](./skills/engineering/ask-matt/SKILL.md)**：询问哪个 skill 或流程适合你的情况。它是这个仓库中用户调用 skills 的路由器。
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)**：追问式讨论，同时构建你项目的领域模型，磨锐术语，并同步更新 `GLOSSARY.md` 和 ADR。
- **[triage](./skills/engineering/triage/SKILL.md)**：让 issues 通过一个由 triage 角色组成的状态机流转。
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)**：扫描代码库，寻找可以深化的机会，把它们呈现为一份可视化的 HTML 报告，然后就你选中的那个展开追问式讨论。
- **[setup-matt-pocock-skills](./skills/engineering/setup-matt-pocock-skills/SKILL.md)**：为工程类 skills 配置这个仓库（issue tracker、triage labels、领域文档布局）。在使用其他工程类 skills 之前，每个仓库运行一次。
- **[to-spec](./skills/engineering/to-spec/SKILL.md)**：把当前对话变成一份 spec，并发布到 issue tracker。无需访谈，只综合你们已经讨论过的内容。
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)**：把任何计划、spec 或对话拆成一组 tracer-bullet tickets（曳光弹式工单），每个 ticket 都声明其阻塞边，并以文本形式写在本地文件中，或者在真实的 tracker 上建立原生的阻塞链接。
- **[implement](./skills/engineering/implement/SKILL.md)**：构建 spec 或一组 tickets 所描述的工作，在预先约定的接缝处驱动 `/tdd`，并在提交前以 `/code-review` 收尾。
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)**：在一个集成分支上实现一整份 spec。把 tickets 当作任务图来处理，运行 implementer subagents 推进就绪前沿，以获得最大并行度，然后以 `/code-review` 收尾。
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)**：把一大块工作规划为一张由决策 tickets 组成的共享地图，放在 issue tracker 上，并逐个解决它们，直到通往目标的道路变得清晰。
- **[retro](./skills/engineering/retro/SKILL.md)**：在一次会话之后，提出改进 agent 环境的建议（导航、自动化检查、编码标准、steering files、工具链），按严重程度从高到低排列。

**模型调用**

- **[prototype](./skills/engineering/prototype/SKILL.md)**：构建一个一次性的原型来回答一个设计问题，可以是单个可分享的 HTML 文件（用于状态或逻辑问题），也可以是几个截然不同的 UI 变体（可从一个路由切换）。
- **[diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md)**：针对疑难 bug 和性能回归的有纪律诊断循环：构建一个反馈回路，让它在 bug 上变红，然后依次进行最小化、提出假设、加装观测、修复、回归测试。
- **[research](./skills/engineering/research/SKILL.md)**：对照高可信度的一手来源调查一个问题，并把发现记录为仓库中一份带引用的 Markdown 文件，以后台 agent 的方式运行。
- **[tdd](./skills/engineering/tdd/SKILL.md)**：测试驱动开发，采用 red-green-refactor 循环。一次构建一个纵向切片的功能，或修复一个 bug。
- **[domain-modeling](./skills/engineering/domain-modeling/SKILL.md)**：主动构建并磨锐一个项目的领域模型：对照术语表质疑术语，压力测试边界情况，并同步更新 `GLOSSARY.md` 和 ADR。
- **[codebase-design](./skills/engineering/codebase-design/SKILL.md)**：设计深模块的共享纪律和词汇：把大量行为藏在一个小接口后面，放在一个干净的接缝处，可以通过该接口进行测试。
- **[code-review](./skills/engineering/code-review/SKILL.md)**：从一个固定点出发，对 diff 进行双轴审查：**Standards（标准）**（它是否遵循仓库的编码标准，以及 Fowler 的坏味道基线？）和 **Spec（规格）**（它是否忠实地实现了最初的 issue 或 spec？），以并行的 sub-agents 方式运行，让两者互不污染。
- **[pr](./skills/engineering/pr/SKILL.md)**：pull request 正文应有的形态：一份摘要（作为让改动变得清晰的最小视觉呈现）、改动前后的证据（证明它能工作），以及一次合并危险评估（单向门还是双向门，加上影响半径）。
- **[wizard](./skills/engineering/wizard/SKILL.md)**：生成一个交互式的 bash 向导，引导一个人完成只有他们才能执行的步骤：开通基础设施、设置凭据或 CI secrets、走完一个不熟悉的第三方仪表盘，或者运行一次一次性的迁移或切换。

### Productivity（效率）

通用的工作流工具，不限于代码。

**用户调用**

- **[grill-me](./skills/productivity/grill-me/SKILL.md)**：就一个计划或设计接受无情的访谈，直到设计树的每个分支都得到解决。
- **[handoff](./skills/productivity/handoff/SKILL.md)**：把当前对话压缩成一份交接文档，让另一个 agent 可以继续这项工作。
- **[teach](./skills/productivity/teach/SKILL.md)**：在多次会话中教你一项新技能或新概念，并使用当前目录作为有状态的教学工作区。
- **[to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md)**：把一个你无法独自回答的决策，变成一份 Markdown 问卷，供唯一能回答的人填写，可以异步完成，也可以一起在会议上完成。它会就这次发送向你追问（它面向谁、你需要什么回来），而不是就主题本身追问。
- **[wait-what](./skills/productivity/wait-what/SKILL.md)**：在一条消息没有传达到位的那一刻立刻使用它。Agent 会用你缺少的背景、通俗的语言，以及你 `GLOSSARY.md` 中的词汇，重新向你阐述。

**模型调用**

- **[grilling](./skills/productivity/grilling/SKILL.md)**：就一个计划、决策或想法无情地访谈用户，直到设计树的每个分支都得到解决。它是 `grill-me`、`grill-with-docs`、`triage`、`wayfinder` 和 `improve-codebase-architecture` 背后可复用的访谈原语。
- **[writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md)**：为 agents 写文档：skills、AGENTS.md/CLAUDE.md，以及 agent 通过指针触达的任何文档。
