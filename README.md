# @deepwhale-cn/dsh-algorithm-filing

给带推荐 / 个性化 / 信息流功能或 AI 生成内容的项目团队用：在代码仓库里查有没有「关闭算法推荐」的选项、算法推荐服务说明、算法备案号和 AI 生成标识，每一项都对应一条法规条款。

## 这是什么

它是一个 DSH 插件，也可以当独立的命令行程序用。它对一个项目目录做文本检查：先看项目里有没有推荐算法或 AI 生成功能，有的话再按 `rules/` 下的 4 条规则逐条找关键词，找不到的项报出来，并附上法规依据和整改建议。

入口形态以 `package.json` 和代码为准：

- **命令行**：`bin` 字段把 `dsh-algorithm-filing` 指向 `./bin/cli.mjs`，后者只负责调用依赖 `@deepwhale-cn/dsh-guard-core/cli` 的 `runCli`，显示名是 `深鲸守护 · 算法备案与告知`。
- **插件入口**：`main` 为 `./lib/index.js`，用 `@deepwhale-cn/dsh-guard-core/plugin` 的 `createPlugin` 导出 `name`、`inject`、`apply`，插件名 `algorithm-filing`，并声明 `skillFile: 'skill/algorithm-filing.md'` 和 `binFile: 'bin/cli.mjs'`。
- **组合层**：`dsh.bundle.patch` 指向 `cordis.patch.yml`，内容是 `insert` 一条 `id: algorithm-filing`。
- **规则包**：`rules/` 下 4 个 JSON 文件，`check.type` 都是 `files-lack`。

扫描引擎、命令行参数解析和插件装载逻辑都在依赖 `@deepwhale-cn/dsh-guard-core` 里，本插件只带入口、规则和样例。

适合的场景：

- 上线前自查，项目里有推荐 / 个性化 / 信息流代码，或有文生图、文生视频、AI 写作这类生成功能。
- 需要一份带法规依据的问题清单，交给产品或法务逐条确认。

不适合的场景：

- 核实备案号真伪、确认关闭开关在产品上真的生效。规则只做关键词匹配，这两件事要人工验证。
- 没有推荐算法也没有 AI 生成功能的项目。4 条规则会全部判为不适用，报告里不会有命中。

## 安装

前提：Node `>=18`。作为 DSH 插件安装时，DSH 版本要在 `>=0.1.0-rc.6 <0.3.0` 之内。

```bash
dsh plugin --profile web add @deepwhale-cn/dsh-algorithm-filing
```

不通过 DSH、只在命令行里用：

```bash
npx @deepwhale-cn/dsh-algorithm-filing
```

运行时依赖 `@deepwhale-cn/dsh-guard-core`（`^0.9.0`）；以插件形式加载时还需要 peer 依赖 `@deepseek-ai/dsh-skill`。

## 快速开始

先跑内置样本，确认命令可用：

```bash
dsh-algorithm-filing --demo
dsh-algorithm-filing --list-rules
dsh-algorithm-filing --html r.html
```

`--demo` 不碰真实项目，输出节选：

```text
【演示模式】使用内置样本，不是你的真实项目。

深鲸守护 · 算法备案与告知
──────────────────────────────────────────────────────────
扫描范围   内置演示样本 · 故意有问题的项目
           2 个文件 · 0 个目录已跳过
检查规则   4/4 条
命中       4 条

【高】1 条
  · 有推荐算法，但找不到关闭算法推荐的选项
    位置  **/*.js
    证据  已检查 1 个文件，均未提到

【中】3 条
  · 有推荐算法，但找不到算法推荐服务说明
    位置  README.md
    证据  以下文件都不存在：README.md / docs/*.md / docs/**/*.md …
  · 有推荐算法，但找不到算法备案号
  · 生成式内容找不到 AI 生成标识
```

每条命中除了位置和证据，还带「依据」（法规原文）和「建议」（整改方向）两行。

`--list-rules` 只列规则清单：开头是「深鲸守护 · 算法备案与告知 —— 4 条规则」，每条以 `[high]` 或 `[medium]` 加规则 id 起头，下面是标题和依据。

`--html r.html` 会把检查结果写成报告页 `r.html`：标题「深鲸守护 · 算法备案与告知 · 检查报告」，顶部是扫描文件 / 检查规则 / 命中 / 已跳过目录四个数字，正文表格的列是级别 / 问题 / 位置 / 证据 / 建议，页脚写扫描范围和生成时间。

装成插件后，也可以在 DSH 会话里直接对模型说：「用 algorithm-filing 插件检查当前项目的算法推荐关闭选项、服务说明、备案号和 AI 生成标识」。

## 配置

本插件的源码里没有配置文件，也没有读取环境变量。能调的只有命令行参数，其余字段都写在代码里。

参数由 `@deepwhale-cn/dsh-guard-core` 的 `runCli` 解析，下表只列仓库里出现过的 6 个：

| 名称 | 类型 | 默认值 | 作用 |
|---|---|---|---|
| `--demo` | 开关 | 关 | 用内置演示样本跑一遍，不扫描真实项目 |
| `--list-rules` | 开关 | 关 | 只列出 4 条规则，不扫描 |
| `--html` | 参数，后跟文件路径 | 关 | 把检查报告写成 HTML 文件，如 `--html r.html` |
| `--root` | 参数，后跟目录路径 | 仓库未写明 | 指定要扫描的目录，如 `--root tests/fixtures/fail/demo-project` |
| `--json` | 开关 | 关 | 以 JSON 输出：`findings` 是命中列表，每项带 `ruleId`；`stats.notApplicable` 是判为不适用的规则 |
| `--quiet` | 开关 | 关 | 精简输出，开头是命中条数 |

`--root` 不传时扫哪里由 `runCli` 决定，本仓库没有写明；要扫描指定目录就显式传它。

规则文件（`rules/*.json`）的字段决定每条规则查什么、何时适用：

| 字段 | 类型 | 作用 |
|---|---|---|
| `id`、`title`、`severity` | 字符串 | 规则 id、显示标题、级别（`high` 或 `medium`） |
| `source`、`advice` | 字符串 | 法规依据和整改建议，命中时显示 |
| `check.pattern`、`check.flags` | 正则字符串、标志 | 要找的关键词；`flags` 都是 `i` |
| `check.paths` | 字符串数组 | 查找范围的 glob |
| `check.when` | 正则字符串 | 适用条件，项目里匹配到它这条规则才生效 |
| `check.evidence` | 字符串 | 证据说明文案 |

## 它能做什么

**规则**（`rules/` 下 4 个文件）：

| 规则 id | 级别 | 标题 | 依据 |
|---|---|---|---|
| `ALGO-NO-OPT-OUT` | `high` | 有推荐算法，但找不到关闭算法推荐的选项 | 《互联网信息服务算法推荐管理规定》第十七条 |
| `ALGO-NO-DISCLOSURE` | `medium` | 有推荐算法，但找不到算法推荐服务说明 | 《互联网信息服务算法推荐管理规定》第十六条 |
| `ALGO-NO-FILING` | `medium` | 有推荐算法，但找不到算法备案号 | 《互联网信息服务算法推荐管理规定》第二十四条 |
| `ALGO-NO-AI-LABEL` | `medium` | 生成式内容找不到 AI 生成标识 | 《互联网信息服务深度合成管理规定》第十七条；《生成式人工智能服务管理暂行办法》第十二条 |

每条规则的适用条件、查找范围和关键词如下（正则里的备选项已拆开列出）：

| 规则 id | 适用条件 `check.when` | 查找范围 `check.paths` | 关键词 `check.pattern` |
|---|---|---|---|
| `ALGO-NO-OPT-OUT` | 以 `recommend`、`recommendation`、`feed`、`feedRank`、`personalized`、`personalize` 开头的标识符后跟 `:`、`=` 或 `(`；或出现 `推荐算法`、`个性化推荐`、`猜你喜欢` | `**/*.js` `**/*.mjs` `**/*.cjs` `**/*.ts` `**/*.tsx` `**/*.jsx` `**/*.vue` `**/*.py` `**/*.go` `**/*.java` `**/*.kt` `**/*.ets` `**/*.wxml` `**/*.html` | `关闭推荐`、`关闭算法`、`关闭个性化`、`关闭推荐服务`、`optOutRecommend`、`disableRecommend`、`recommendSwitch`、`个性化开关`、`算法推荐开关`、`不使用个性化`、`取消个性化` |
| `ALGO-NO-DISCLOSURE` | 以 `recommend`、`recommendation`、`feed`、`personalized` 开头的标识符后跟 `:`、`=` 或 `(`；或出现 `推荐算法`、`个性化推荐` | `README.md` `docs/*.md` `docs/**/*.md` `*.md` `**/*.html` `**/*.vue` `**/*.tsx` `**/*.jsx` | 「推荐」和「说明」相隔不超过 8 个字符的写法；`算法推荐`、`推荐机制`、`推荐原理`、`算法说明`、`算法公示`、`为什么推荐`；`推荐算法` 后接 `原理`、`机制` 或 `说明`；`recommendation` 后接 `explain`、`how`、`why`、`mechanism` |
| `ALGO-NO-FILING` | `热搜`、`资讯`、`信息流`、`社交`、`直播`、`feed`、`newsFeed`、`trending`、`hotSearch`、`recommend` | `**/*.html` `**/*.vue` `**/*.tsx` `**/*.jsx` `**/*.md` `**/*.json` `**/*.ets` | `算法备案`、`备案号`、`网信算备`、`algorithm filing`、`beian` |
| `ALGO-NO-AI-LABEL` | `text2image`、`txt2img`、`text.to.image`、`text2video`、`txt2video`、`生成图片`、`生成视频`、`生成文案`、`aiWrite`、`ai_write`、`generateImage`、`generateVideo` | `**/*.js` `**/*.mjs` `**/*.ts` `**/*.tsx` `**/*.jsx` `**/*.vue` `**/*.py` `**/*.go` `**/*.java` `**/*.html` `**/*.ets` `**/*.md` | `AI生成`、`AI 生成`、`人工智能生成`、`生成标识`、`内容标识`、`aiGenerated`、`ai_generated`、`generated` 与 `label` 连用、`合成标识`、`深度合成` |

**命令**：bin 名是 `dsh-algorithm-filing`，6 个参数见「配置」。

**输出文件**：`--html` 写出的报告页，如 `r.html`。

**样例与自检**：`tests/fixtures/fail/demo-project` 是故意有问题的样本，`tests/fixtures/pass/clean-project` 是合规样本。`tests/run.sh` 从包根目录运行这两条命令做双向验证：

```bash
node bin/cli.mjs --root tests/fixtures/fail/demo-project --json
node bin/cli.mjs --root tests/fixtures/pass/clean-project --quiet
```

前者要求 `findings` 里 4 个 `ruleId` 都有记录，后者要求输出开头的命中条数是 `0`。

## 常见问题

**项目里没有推荐算法，会被报「找不到」吗？**

不会。4 条规则都带 `check.when`，项目里没有匹配到适用条件时规则判为不适用，而不是报缺失；`--json` 输出里记在 `stats.notApplicable`。`tests/run.sh` 对「无推荐算法的项目」有断言：这个列表的长度应为 4。

**明明有「关闭个性化推荐」的开关，为什么还报 `ALGO-NO-OPT-OUT`？**

它是 `files-lack` 规则：在 `check.paths` 列出的文件里按 `check.pattern` 找关键词。开关的命名不在关键词表里，就会被判成找不到，这类命中要人工确认。反过来，命中为 0 也只说明代码里有关键词，开关是否真的让推荐停下来仍要人工验证。

**报了 `ALGO-NO-FILING`，但我们不是资讯 / 社交类产品，一定要备案吗？**

规则的 `advice` 写明：只有「具有舆论属性或社会动员能力」的服务强制备案（资讯、社交、直播、热搜类），电商推荐可能不需要，「报出来请自行确认适用范围」。它的 `check.when` 里有 `feed`、`recommend` 这类通用词，普通推荐项目也会触发。查找范围不含 `.js`、`.ts`，备案号只写在服务端代码里同样会被报出。规则不核对备案号真伪。

**扫描结果是 0 命中，可以认为合规了吗？**

先看扫描范围。HTML 报告在文件很少时会提示「扫描到的文件很少，请确认扫描目录是否正确 —— 不要因「全绿」就放心」；终端输出里的「N 个目录已跳过」表示有目录没被扫描。用 `--root` 确认目录，再对照上面各规则的查找范围，看关键文件是否在其中。

**想知道什么样的写法能通过，有参考吗？**

看 `tests/fixtures/pass/clean-project`：`README.md` 有「算法推荐服务说明」一节，写了基本原理、目的意图、主要运行机制，并列出算法备案号、关闭算法推荐的路径和 AI 生成内容标识；`feed.js` 里用 `getRecommendOptOut` 判断开关，关闭后改走 `rankByTime`，生成图片后调用 `markAsAiGenerated`。

**`--quiet` 输出开头的数字是什么？**

是命中条数。`tests/run.sh` 对合规样本用 `grep -oE '^[0-9]+'` 取首个数字，期望得到 `0`，脚本里可以直接拿它判断有没有命中。

**在 DSH 里装好了，怎么确认生效？**

命令行部分运行 `dsh-algorithm-filing --demo`，看到 4 条命中即说明可用。插件部分由 `cordis.patch.yml` 的 `insert` 条目（`id: algorithm-filing`）注册。注意 `lib/index.js` 传给 `createPlugin` 的 `whenToUse` 目前还是一句没填写的模板文字，插件没有提供「何时使用」的描述，在会话里直接点名 `algorithm-filing` 插件更稳妥。

## 许可

MIT。`package.json` 的 `license` 字段为 `MIT`，仓库内的 `LICENSE` 是 MIT License，版权声明为 `Copyright (c) 2026 深鲸 DeepWhale`。
