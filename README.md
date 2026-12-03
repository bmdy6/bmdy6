<div align="center">

# bmdy6

[个人主页 · xiaoliang.tech](https://xiaoliang.tech)

**给 AI agent 做工具，也把它们放进每天在用的产品里。**

Tools for AI agents, and personal projects built around real workflows.

[通用 Agent 工具](#通用-agent-工具) · [场景应用](#场景应用) · [开发技能](#开发技能) · [网站与收藏](#网站与收藏)

</div>

## 从这几个开始

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/bmdy6/job-agent-mcp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bmdy6/job-agent-mcp/main/docs/readme/hero-dark.zh-CN.png"><img src="https://raw.githubusercontent.com/bmdy6/job-agent-mcp/main/docs/readme/hero-light.zh-CN.png" width="400" alt="job-agent-mcp：合成岗位数据的实际离线查询与看板输出"></picture></a><br><strong><a href="https://github.com/bmdy6/job-agent-mcp">job-agent-mcp</a></strong> · 招牌项目<br>让 Codex / Claude Code 协助采集岗位、评分与拟稿，审核投递批次，再核对原站回执。<br><sub>图为合成数据的离线演示。</sub></td>
<td width="50%" valign="top"><a href="https://github.com/bmdy6/research-mcp"><img src="https://raw.githubusercontent.com/bmdy6/research-mcp/main/docs/readme/showcase/banner.zh-CN.webp" width="400" alt="research-mcp：旧版五源搜索的真实终端输出"></a><br><strong><a href="https://github.com/bmdy6/research-mcp">research-mcp</a></strong> · MCP 服务<br>按问题选择搜索渠道，检索网页、论文、代码与视频，再读取原文。</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/bmdy6/stylepolish"><img src="https://raw.githubusercontent.com/bmdy6/stylepolish/main/docs/images/promo-poster.jpg" width="400" alt="StylePolish：输入框下方显示整句润色预览"></a><br><strong><a href="https://github.com/bmdy6/stylepolish">stylepolish</a></strong> · macOS 应用<br>在输入框停笔后帮你润色，保留你的口吻。<a href="https://github.com/bmdy6/stylepolish/releases/latest">下载</a></td>
<td width="50%" valign="top"><a href="https://github.com/bmdy6/knowledge-mcp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bmdy6/knowledge-mcp/main/docs/images/zh/hero-dark.png"><img src="https://raw.githubusercontent.com/bmdy6/knowledge-mcp/main/docs/images/zh/hero-light.png" width="400" alt="knowledge-mcp：搜索返回行号和片段，再预览修改 diff"></picture></a><br><strong><a href="https://github.com/bmdy6/knowledge-mcp">knowledge-mcp</a></strong> · MCP 服务<br>Markdown + Git 的个人知识库，搜索定位到行号，写入前预览 diff。</td>
</tr>
</table>

继续探索：[zhiyin](https://github.com/bmdy6/zhiyin) 的微信离线导出与上下文 MCP、[agent-skills](https://github.com/bmdy6/agent-skills) 的 17 个开发技能、[footage-mcp](https://github.com/bmdy6/footage-mcp) 的媒体素材工作流，以及 [repo-tutor](https://github.com/bmdy6/repo-tutor) 生成的带源码出处课程。

<sub>research-mcp 卡片图片记录旧版五源搜索；当前渠道与选源方式见项目仓库。</sub>


<a id="mcp-服务"></a>

<a id="命令行工具"></a>

## 通用 Agent 工具

提供搜索、知识、代码学习、媒体素材和本机管理能力；按需要选用 CLI 或 MCP。

| 项目 | 做什么 | 使用入口 | 技术 · 许可 |
|:---|:---|:---|:---|
| [**research-mcp**](https://github.com/bmdy6/research-mcp) | 按题选择渠道，搜索 GitHub、HN、B 站、掘金、网页与论文，再读取原文 | CLI / MCP | Python · MIT |
| [**knowledge-mcp**](https://github.com/bmdy6/knowledge-mcp) | 用 Markdown + Git 管理个人知识库：搜索定位到行号，写入前校验版本、预览 diff | MCP | Python · MIT |
| [**repo-tutor**](https://github.com/bmdy6/repo-tutor) | 把陌生 Python 代码库变成带源码出处的课程。[Flask 示例](https://github.com/bmdy6/repo-tutor/tree/main/examples/flask) | CLI / MCP | Python · MIT |
| [**footage-mcp**](https://github.com/bmdy6/footage-mcp) | 按文案搜索视频、音乐和音效，抽帧检查后下载，导出署名与授权信息 | CLI / MCP | Python · MIT |
| [**mac-doctor-mcp**](https://github.com/bmdy6/mac-doctor-mcp) | 让 AI 检查 Mac 内存和存储，出带确认码的清理方案，先移入隔离区、可回滚 | MCP | Python · MIT |

<a id="应用"></a>

<a id="产品实践"></a>

## 场景应用

把工具接进写作、沟通、求职、创作与日常记录。运行要求和接入边界见各项目。

| 项目 | 做什么 | 使用入口 | 技术 · 许可 |
|:---|:---|:---|:---|
| [**job-agent-mcp**](https://github.com/bmdy6/job-agent-mcp) | 让 Claude Code / Codex 协助采集岗位、评分和写招呼语；配置 BOSS、智联、猎聘、51job 的投递与回执核对，HR 回复可推送 Telegram | MCP | Python · MIT |
| [**stylepolish**](https://github.com/bmdy6/stylepolish) | macOS 菜单栏润色应用：在输入框停笔后给出润色建议，保留你的口吻，发送仍由你确认。[下载最新版](https://github.com/bmdy6/stylepolish/releases/latest) | macOS | Swift · MIT |
| [**zhiyin**](https://github.com/bmdy6/zhiyin) | 知音：内置原 wechat-mac-export 离线导出与知识库增量刷新，向 Agent 提供本机微信统计、原文与历史回复上下文，由 Agent 分析和起草 | CLI / MCP / Skill | Python · MIT |
| [**visionary**](https://github.com/bmdy6/visionary) | AI 生图工作台：网页、AI 助手和 MCP 三个入口共用积分；参考图继续改、作品历史、管理后台，agent 用个人 Token 积分够就直接生成。由原 media-workspace 和 image-mcp 合并而来 | Web / MCP | React + FastAPI · MIT |

<a id="agent-技能"></a>

## 开发技能

给已有 Agent 补充一套做事方法，按任务选择安装。

| 项目 | 做什么 | 使用入口 | 技术 · 许可 |
|:---|:---|:---|:---|
| [**agent-skills**](https://github.com/bmdy6/agent-skills) | 日常开发与写作的 17 个 Agent 技能合集：提交前复核、写 Issue、读代码写 README、提取设计规范、中文文风润色、会话保活、学习沉淀与任务交接（已收编原 `skill-*` 独立仓） | Skill | Python / JS / Markdown · MIT |

<a id="精选资源"></a>

## 网站与收藏

个人作品入口，以及按用途维护的项目目录。

| 项目 | 做什么 | 使用入口 |
|:---|:---|:---|
| [**xiaoliang-tech**](https://github.com/bmdy6/xiaoliang-tech) | 个人主页：作品、书房和做法，纯静态单页 | [个人主页](https://xiaoliang.tech) |
| [**awesome-picks**](https://github.com/bmdy6/awesome-picks) | 按用途整理 GitHub 项目，区分收藏、试用和在用，保留亮点与取舍 | [项目收藏](https://github.com/bmdy6/awesome-picks) |

---

<sub>安装方式、运行要求、测试范围和未验证项以各仓库为准。[历史验收记录（2026-11-09 至 11-10）](docs/acceptance-2026-11-09.md)仅保留当时结果。</sub>

<!--
维护原则：按主要用途归入通用 Agent 工具、场景应用、开发技能、网站与收藏；MCP、CLI、Skill、Web 等作为使用入口，不重复列项目。
保留有明确用途的公开项目，已归档前身和 fork 不作为独立代表作重复展示。
介绍依据项目当前 README 和实际入口，许可以各仓库 LICENSE 为准；历史图像注明版本，不将历史验收当作当前全部功能承诺。
新增或下线项目时检查完整目录、首屏推荐和链接，避免维护手填数量徽章。
示例只用合成数据；不提交真实会话、个人记录、密钥和内部部署地址。
-->
