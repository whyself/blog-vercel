---
title: "Amadeus: My Personal Agent"
excerpt: "记录 Windows 原生单会话个人助手 Amadeus 的设计取舍、Vibe Coding 工程规范、微内核与 SessionHost 架构及插件体系。"
publishDate: 2026-11-30
listDate: "Nov 30, 2026"
wordCount: "3,116 Words"
tags:
  - Agent
  - Amadeus
  - 记忆系统
  - Vibe Coding
majorCategory: Articles
thumbnail: "/images/posts/amadeus-personal-agent/amadeus-icon-192.png"
draft: false
---

# 背景

我的 personal agent，项目的起源是因为 jyy 的 [生成式软件工程 Lab 1](https://jyywiki.cn/GSE/2026/lab1.md)，老实说我在 jyy 老师布置这个 lab 的时候就开始尝试 vibe 了，可是到如今学期快结束才算是有了一个满意的版本

原因是什么呢？开发周期长？并非，我的最终版本的内核包括 tui 仅开发了五天（甚至由于临近期末事情一下子多起来导致略显仓促）但是我在这个 final version 之前，做了一个半的尝试，并全部推翻，而这次五天的从零到一极限 vibe 产品包含了我大二上到现在为止的所有知识、经验的集大成者，包括：

- 从 deepseek-harness 仓库学到的 vibe 工程规范
- 从土豆姐、magpie 维护者等学到的 vibe 开发经验
- deepseek Super agent idea——重新分配人类注意力
- 体验了 Alma、ds bot、T3-code、herdr 等一系列 bot 产品与 Agent 产品
- 以及前两次失败的开发尝试

……

那么就让我娓娓道来 my idea~

# 是什么

> Amadeus 是集长期记忆、连接器（MCP / 浏览器外设等）与外部 harness 共生的插件化的单 session Windows 原生 Personal Agent，使用 TypeScript + Bun 编写。

这是我最终写在 AGENTS.md 开头的产品定位

事实上我们用更哲学的话来说，Amadeus 是一个与用户交流为主目的，维护与用户的记忆向着"更懂你"进发的 agent

于是我们做了以下取舍（相较于一般 agent）：

- 单 session（无 session）理念上是最大化利用用户注意力，所以在有好的交流体验的情况下，无必要多 session，因为模型的单任务的输出速度（区别于 tps）与人类的认知速度相近
- No-workspace，单 session 下就没必要 workspace 了
- 那为了达成"有好的交流体验"这一目的，我们想必要借鉴 SuperAgent 的思路，将职责分离，与用户对话的主脑不承担项目开发或是复杂性任务，于是我在初版开发直接砍掉了 bash 工具，这是简单粗暴的做法，不过也许可以提供 bash 工具但是限制复杂任务以及 bash 的权限？
- 那么不承担复杂任务的同时，要做到"懂你"，显然主脑要具备和外部 harness 相互链接的功能，于是我们开发了 herdr 插件提供通讯与指令工具给主脑，使得主脑可以分发用户的任务给对应 agent 同时获取 agent 的状态信息，并将本机其他 harness 的会话文件清洗后放入和 amadeus 一样的 SQLite FTS5 里供 amadeus 检索
- 还有记忆，记忆除了可以个性化，还有一个非常重要的功能就是提升模型智能（不在同一件事上踩坑），有效缓解没有 bash 工具带来的麻烦
- 插件化，个性化不可缺的一环，通过定 session host 主干，解耦内核与插件，使得 amadeus 具备自定义功能

顺带提一句，之前的 amadeus 和 amadeus-next 项目荒废的原因，一是没有建立工程规范，纯在 wish 没有对部分需要做决策的细节进行掌握；二是依托于 dsh，想要做一个插件包，忽视了 dsh 虽然一切皆插件，但是多 session 结构，工作区限制等等反而会成为开发的局限

# Vibe Coding 工程规范

之前研究过 deepseek harness 的源码仓库，真是令人震撼的 vibe 协作项目，将无数的旧软件工程规范和 vibe 时代的规范结合在一起，还有很多资深工程师的品味在里面

一开始我也尝试照搬过来，可是显然的就是对于个人项目，根本不需要那么重的规范，也没人跟我协作，只有自己从零沉淀出来的规范才是有价值的

下面我从两个角度，来介绍一下

## 机械门槛

这部分多是旧的软件工程规范的迁移说实在的对于我这一个没有代码经验的人来说，这部分可做的确实少

大概也就是迁移点 lint 规范、pre-commit 与 pre-push，挂上 git hooks 跑测试、在 AGENTS.md 里约束 ai git 的提交规范

门禁除了测试门禁，对部分文档也可以设门禁，方便 ai 撰写文档时按规范，也方便人类阅读

## 文档资料

- AGENTS.md 负责约束 ai，添加的原则很简单，你觉得 ai 的输出不符合心意，就加一条
- docs/* 下放需要持续维护的文档资料，是人和 ai 需要共同阅读的，负责解释代码结构无法体现的架构与策略、做出的重要决定、其他实现方式否决的理由等

### 根目录 AGENTS.md

```markdown
# AGENTS.md


Amadeus 是集长期记忆、连接器（MCP / 浏览器外设等）与外部 harness 共生的插件化的单 session Windows 原生 Personal Agent，使用 TypeScript + Bun 编写。
 
## 工作纪律
- 讨论与文档使用简体中文；代码、类型标识符与 Git 提交信息使用英文。
- 向用户解释架构与原理时，非必要不加入代码名词。
- 新模块或架构改动在未编写架构文档或未得到用户明确允许前，严禁提前动手编写实现代码；架构文档编写完成后也必须等用户审核通过后再动手实施。
- 代码中不写注释，用代码体现逻辑。
- 后端模块坚持无全局单例、显式传参可实例化（仅应用启动入口负责组装依赖）。
- 仅在用户明确要求时执行 `git commit` / `git push`。
- 未经用户明确允许，不修改 `AGENTS.md`。
- 编写或修缮文档时，遵守 [docs/AGENTS.md](docs/AGENTS.md)。
- 可以调用 codex gpt-6.2-sol high 进行文档和代码的技术的审核与讨论，审核适合是否符合我们的设计哲学、有无安全漏洞、功能架构缺陷，讨论认可的问题直接修复，涉及到功能架构缺陷可以先探索开源实践，再汇报给 user 决定。此模型后端能力强，但是容易防御式编程。


## 常用命令
- `bun install` — 安装依赖
- `bun run typecheck` — 严格类型检查（`tsc --noEmit`）
- `bun run lint` — 静态代码检查（`oxlint`）
- `bun run check:arch` — 校验代码类型底线、安全红线与内核/插件单向依赖边界
- `bun run check:arch-docs` — 校验 `docs/architecture/` 与 `docs/plugins/` 文档格式与相关代码路径
```

### docs/ 下的 AGENTS.md

````markdown
# docs/AGENTS.md


## 目录
- `docs/architecture/`：记录项目核心架构文档，按模块或核心机制拆分为独立 `.md` 文件。
- `docs/plugins/`：与 `docs/architecture/` 同级，记录挂载于 `SessionHost` 的扩展插件架构文档（对应 `src/plugins/`，如 MCP 客户端、浏览器外设等），遵循与 `docs/architecture/` 相同的文档规范并纳入 `bun run check:arch-docs` 校验。


## 文档规范


### docs/architecture/\*.md 与 docs/plugins/\*.md


每篇核心架构文档与插件架构文档必须包含以下结构：


1. **开头元数据（YAML Frontmatter）**：
   - `date`：文档日期，格式 `YYYY-MM-DD`。
   - `code`：相关代码路径列表（至少 1 项，且路径在仓库内真实存在）。
2. **一级标题**：需与文件名（不含 `.md`）一致，不附括号说明（如 `agent-loop.md` 对应 `# Agent Loop`）。
3. **必填二级章节（正文不可为空）**：
   - `## 是什么`
   - `## 与其他架构的关系`
   - `## 曾经否决的方案`


示例骨架：


```markdown
---
date: 2026-11-20
code:
  - src/index.ts
---


# Example Name


## 是什么


## 与其他架构的关系


## 曾经否决的方案
```


## 写作规范
- **只写代码结构不能说明的内容**：聚焦定位、模块边界、设计意图、关键不变量（原因与后果）及曾否决的方案；不复述源码与类型定义已明示的文件分工列表、字段清单、方法枚举、正则规则、参数常量、提示词全文拷贝或逐行实现步骤。
- **不用"不是……而是……"的冗余表达。**
- **只看 `HEAD`，只写现状**：文档必须让只看当前仓库的读者直接读懂并验证；用现在时描述当前已落地的行为与契约（回归原因可写"缺少 X 会导致 Y"），不写变更叙事、过程记录或辩护词，也不保留未来设想式的 `后续演进（TODO）` 清单。
- **不重复、不手抄**：每条规则只在一处定义，其余用相对路径链接；源码已有定义的接口、提示词与配置结构直接链接而不手抄。
- **示意图少写代码细节**：架构图与流程图优先使用模块职责与概念名表达结构、流向和装配顺序，避免在图节点中堆砌函数名、内部变量名、字段名或底层系统调用细节。
````

只写代码结构不能说明的内容 这一点我在开发之初没有遵守，因为我想说让 gpt 审核这个实现方式是否合理，然后自己也浪费了大量认知资源去理解一堆代码变量逻辑（显然后面放弃了），后面才让 ai 把这部分冗余都删了

# 架构思想

## 微内核

代表 agent loop，以微内核为基础开始往上构建

![AGENTLOOP 微内核与四大 HOOK 架构图](/images/posts/amadeus-personal-agent/amadeus-agentloop-hooks.png)

agent loop 只用来表示一次对话的生命周期过程，具体每个环节的细节则分配在微内核的其他部分

![SessionHost 与五大核心模块架构图](/images/posts/amadeus-personal-agent/amadeus-sessionhost-modules.png)

Context Engine：负责 Context 的组装、压缩，清理过长的工具输出

Model Provider：负责 LLM 流式响应与协议等等

Event Sourcing：负责以 Append Only 的形式管理存储会话日志

Tool Permission Hook：负责工具的注册、权限的管理以及 hook 的挂载

## Session Host

虽然有这五大模块了，但是依旧只能停留在一问一答，不知道什么时候压缩，不知道审批如何提交给用户，插件也只能注册工具和 hook 到内核其他运行期的能力一点都改不了

为此我们再一次抽象，抽象出一个 Session Host 负责整个会话的后端运行生命周期、向上负责外部 channel 交互层的输入，向下负责提供五大模块装配期的注册接口（tool、hook、permission、context……）、运行时的接口（事件广播与订阅、发消息啥的）

![SessionHost 全景架构图](/images/posts/amadeus-personal-agent/amadeus-sessionhost-overview.png)

## 插件

有了 session host 就可以并行开发插件了，简单介绍一下六个原始插件

- Mind（人格与长期记忆）采用简单的 md 文档存储形式，SOUL.md（人类写）+MEMORY.md+topics/*.md，平时用户明说记下来，在 compact 的时候进行 daydreaming 回写，另外 FTS5 索引了清洗后的 amadeus 的会话和其他 harness 的会话，提供工具供 amadeus 检索
- MCP Client（通用工具连接器）负责接入 mcp 工具，按需披露，不直接暴露所有 mcp 工具
- Herdr（外部编程助手管控）提供 herdr 的一系列工具，负责主脑与外部 harness 的沟通，以及目前做了从本地会话日志渲染 herdr 中的 agent 会话
- Scheduler（定时与事件自动化）通过 session host 提供的事件和消息的广播机制提供定时任务以及绑定一些事件触发 agent 生成回复
- Ds Web Tools（独立联网搜索与抓取）在模型没有云端内置搜索和网页抓取能力的时候，配置了 ds 的 web search 和 web fetch 能力

## TUI & GUI

tui 托管给 ai 了，GUI 还是 NULL

# 一些开发过程记录

做到 session host 及之前都是我和 gemini 4 neon 交流，制定文档，实施，gpt 6.2 sol high review

开始做插件时同时并发两三个插件线程也是我和 gemini 4 neon 交流，制定文档，实施，gpt 6.2 sol high review

tui 是制定了一份功能清单，交给 opus 5.5 制定视觉规范，neon 实施

然后就是各种 bug 和功能补全，使用的是与 gemini4 neon high 交流，负责找到根因和发布到 swarm 功能的 board 上，然后 subagent neon 负责修复，gpt 6.2 sol high review，一个 gemini neon 负责 merge 到 main，然后 hydrogen 4 medium 负责端到端实测 bug fix 截图 or 录制 gif 验证

[whyself/amadeus：Windows-native single-session personal AI agent with long-term memory, MCP connectors, external coding-agent orchestration, and a native TUI](https://github.com/whyself/amadeus)

欢迎来玩！
