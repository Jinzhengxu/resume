# 说法与证据

统计日期：2026-12-05。PR 数量以后还会变，以 GitHub 上的实时状态为准。

| 简历部分 | 证据状态 |
|---|---|
| 开源 PR（24 个已合并或合入，10 个 open） | 公开可查 |
| DeerFlow 安全公告 | 暂无法核验：公告还没公开；修复已随 v2.2.0 发布 |
| poker-table | 公开可查：测试能离线跑；评测数字要 API key 才能复现 |
| 浪潮软件集团的项目 | 仅自述 |
| 教育、实习、获奖 | 仅自述 |

## 怎么核验

- 我 2026 年的全部 PR，不用登录，一次搜索就能拿到：
  `https://api.github.com/search/issues?q=author:Jinzhengxu+type:pr+created:%3E%3D2026-01-01&per_page=100`
- 单个 PR，有 gh：`gh pr view <编号> -R <仓库> --json state,mergedAt,mergedBy`
- 单个 PR，没有 gh：`curl -s https://api.github.com/repos/<仓库>/pulls/<编号>`，看 `merged`、`merged_at`、`merged_by` 三个字段
- 也可以直接打开下面表格里的链接

## 1. 开源贡献

简历写的是「11 个仓库合并 24 个 PR（代码修复 15 个），另有 10 个在审」。统计口径如下：

- 只算 2026 年提交给 AI Agent / LLM 开源项目的 PR。上面那个搜索会返回 39 个：4 个在我自己的仓库，没有计入；另外 35 个就是下面列的 24 个已合并或合入、10 个 open、1 个关闭未合并。
- 24 个里，22 个在 GitHub 上显示 merged。另外 2 个是 google/adk-python 的，经 Google 的 Copybara 合入：PR 页面显示 closed、带 `merged` 标签，提交以我的署名进了 main，commit 见下表。
- 不登录搜我名下所有已合并的 PR 大约有 40 个。多出来的是 2018–2024 年的课程作业、个人仓库和资料上传，没有计入。
- 「代码修复 15 个」包括 12 个生产代码修复和 3 个只改测试的修复，另外 9 个是文档或配置注释。

AI 辅助的边界：这些 PR 的排查和补丁都是用 Claude Code 做的；选方向、逐行审阅 diff、以本人账号提交、回应维护者 review 由我负责。PR 正文里写了 AI 使用声明的有 9 个：DeerFlow 的 8 个（它的 PR 模板要求填写）和 pydantic-ai 的 1 个。其余项目的模板没有要求，我也没写。

### 已合并或已合入（24 个）

| 仓库 | PR | 类型 | 内容 | 合并时间 |
|---|---|---|---|---|
| xorbitsai/inference | [#5682](https://github.com/xorbitsai/inference/pull/5682) | 代码 | XML 类工具解析器把字符串参数按 JSON 解码，改为按工具 schema 判断 | 2026-10-16 |
| xorbitsai/inference | [#5670](https://github.com/xorbitsai/inference/pull/5670) | 代码 | DeepSeek V3.2 / V4 流式工具调用解析器跨请求共享状态，改为按请求隔离 | 2026-10-13 |
| bytedance/deer-flow | [#6585](https://github.com/bytedance/deer-flow/pull/6585) | 代码 | 4 个远程沙箱的 read_file 行号与本地沙箱对齐 | 2026-10-09 |
| bytedance/deer-flow | [#6730](https://github.com/bytedance/deer-flow/pull/6730) | 代码 | QQ 渠道白名单改为 fail-closed | 2026-10-12 |
| bytedance/deer-flow | [#6742](https://github.com/bytedance/deer-flow/pull/6742) | 代码 | Slack、钉钉渠道白名单改为 fail-closed，是 #6730 review 的跟进 | 2026-10-14 |
| bytedance/deer-flow | [#5807](https://github.com/bytedance/deer-flow/pull/5807) | 代码 | 图片搜索的 max_results 从环境变量读成字符串，导致 TypeError | 2026-09-24 |
| opensandbox-group/OpenSandbox | [#2216](https://github.com/opensandbox-group/OpenSandbox/pull/2216) | 代码（Go） | 下载接口先写响应头再解析 Range，416 响应的长度不对 | 2026-10-14 |
| infiniflow/ragflow | [#20814](https://github.com/infiniflow/ragflow/pull/20814) | 代码（Go） | URL 上传的长文件名按字节截断，丢扩展名、切坏 UTF-8 | 2026-10-12 |
| infiniflow/ragflow | [#20909](https://github.com/infiniflow/ragflow/pull/20909) | 代码（Go） | Agent 文档生成组件的文件名截断，抽出共享函数 | 2026-10-15 |
| Tencent/WeKnora | [#4148](https://github.com/Tencent/WeKnora/pull/4148) | 代码（Go） | 文本附件单行超过 64 KiB 时报错，改为 32 KiB 上限截断 | 2026-10-26 |
| agentscope-ai/ReMe | [#612](https://github.com/agentscope-ai/ReMe/pull/612) | 代码 | 搜索词是 404、NaN、0 这类值时，CLI 类型转换出错 | 2026-10-16 |
| google/adk-python | [#7505](https://github.com/google/adk-python/pull/7505) | 代码 | `adk run` 在已回答的人机协同中断之后，仍把新问题当成中断回复 | Copybara 合入 2026-10-15，commit [23bc0bb](https://github.com/google/adk-python/commit/23bc0bb) |
| google/adk-python | [#7158](https://github.com/google/adk-python/pull/7158) | 测试 | 会话服务测试共享可变数据，执行顺序一变就失败 | Copybara 合入 2026-09-22，commit [cb87541](https://github.com/google/adk-python/commit/cb87541) |
| openai/openai-agents-python | [#5049](https://github.com/openai/openai-agents-python/pull/5049) | 测试 | 测试替换 sys.modules 后没有恢复，引起间歇失败 | 2026-09-20 |
| pydantic/pydantic-ai | [#8567](https://github.com/pydantic/pydantic-ai/pull/8567) | 测试 | 测试原地 reload 模块，破坏了 UNSET 单例 | 2026-09-29 |
| bytedance/deer-flow | [#5778](https://github.com/bytedance/deer-flow/pull/5778) | 文档 | 文档里的技能 / MCP 启停接口不存在，改成真实路由 | 2026-09-24 |
| bytedance/deer-flow | [#6038](https://github.com/bytedance/deer-flow/pull/6038) | 文档 | Helm chart README 里外部 PostgreSQL 的示例字段从没被读取 | 2026-09-29 |
| bytedance/deer-flow | [#6561](https://github.com/bytedance/deer-flow/pull/6561) | 文档 | 文档推荐安装不存在的 extras | 2026-10-09 |
| bytedance/deer-flow | [#5652](https://github.com/bytedance/deer-flow/pull/5652) | 配置注释 | config.example.yaml 里 Sandbox 的注释块放错了位置 | 2026-09-22 |
| Tencent/WeKnora | [#3545](https://github.com/Tencent/WeKnora/pull/3545) | 文档 | RAG 管线和 Agent 文档还指向已经合并掉的旧包 | 2026-09-22 |
| Tencent/WeKnora | [#3631](https://github.com/Tencent/WeKnora/pull/3631) | 文档 | 三处引用了不存在的源文件 | 2026-09-25 |
| infiniflow/ragflow | [#19990](https://github.com/infiniflow/ragflow/pull/19990) | 文档 | CLAUDE.md 改名为 AGENTS.md 后残留的 8 处引用 | 2026-09-21 |
| agentscope-ai/docs | [#71](https://github.com/agentscope-ai/docs/pull/71) | 文档 | Bash 工具的参数名写错，照示例构造会 TypeError | 2026-09-28 |
| google/adk-docs | [#2242](https://github.com/google/adk-docs/pull/2242) | 文档 | 迁移指南里的失效锚点 | 2026-09-18 |

核验 Copybara 合入的两个 PR：查上表的 commit，作者是 Jinzhengxu，提交信息里有 `Merge https://github.com/google/adk-python/pull/7505`（或 `/7158`）。

```
curl -s https://api.github.com/repos/google/adk-python/commits/23bc0bb
```

DeerFlow v2.2.0 的[发布说明](https://github.com/bytedance/deer-flow/releases/tag/v2.2.0)在安全加固部分列了 #6730 和 #6742（IM 渠道的 `allowed_users` 改为 fail-closed）。

维护者提了意见、我按意见改完才合并的：inference#5682、deer-flow#5807、deer-flow#6730、OpenSandbox#2216、WeKnora#4148、openai-agents-python#5049。review 记录在各自的 PR 页面上。

### 还 open 的（10 个）

ragflow#20263、pydantic-ai#10053、agentscope#3214、OpenViking#5939、magpie-community/plugins#1331、cloudwego/eino-ext#1007 和 #1008、strands-agents/harness-sdk#4429、volcengine/ai-app-lab#263、google/adk-docs#2241。简历里写的「在审」指的就是这些，其中多数还没有维护者 review。

关闭未合并的有 1 个：openai-agents-python#5076。

## 2. DeerFlow 安全公告（暂无法核验）

- 编号 GHSA-8x59-jh7m-m278：登录页和 SSO 回调的 next 参数存在开放重定向。我在 2026-10-12 私下报告，维护者定为中危（CWE-601），公告的致谢里我是报告人。
- 受影响的是 v2.1.0，修复随 v2.2.0 发布（2026-11-04）。修复代码不是我写的，是 DeerFlow 的贡献者提交的；我只负责发现和报告。
- 截至 2026-12-05，公告还是维护者那边的草稿，没有公开发布，公开链接会返回 404。公告公开之前，这里不写漏洞细节。
- 发布后可以在这里看到报告人：https://github.com/bytedance/deer-flow/security/advisories/GHSA-8x59-jh7m-m278

## 3. poker-table（公开可查）

- 仓库：https://github.com/Jinzhengxu/poker-table ，个人项目，用 Claude Code 辅助开发。
- 测试：`npm install && npm test`，不需要 API key。国内网络装依赖慢的话，可以加 `--registry=https://registry.npmmirror.com`。2026-12-05 实测 475 个，全部通过。旧版 PDF 简历写的 458 是更早的统计。
- 评测：题库在 `server/eval/spots.js`，46 题，其中 33 道判对错；跑分脚本是 `scripts/agent-eval.mjs`。方法和结果写在 README.zh-CN.md 的「评测：范围建模到底值多少」和「Jev 版人机」两节。
- 简历里的「四条决策线」指 Jev、多轮工具循环、单轮大模型和规则策略，它们都跑过这一套题。README 那张对照表里是规则、单轮和工具循环（分带不带 `plan_bet` 两种配置）；Jev 的结果另写在「Jev 版人机」一节，原话是「范围读数和大模型一样准、快 6 到 40 倍」。
- 「模型往返从典型的三四次降到一两次」见 README 里「把往返本身减掉」那一段。
- 边界：跑分数字是我在单一模型（deepseek-v4-flash）和这一套题库上跑出来的，仓库里没有原始日志，复现需要模型或 Jev 的 API key。33 道判分题的分辨率大约是 ±2 题，README 里写明了这一点。Jev 是 TypeSafe 的第三方决策模型，我做的是接入、问题设计和代码侧的期望收益计算。

## 4. 浪潮软件集团的项目（仅自述）

这些都是公司内部项目，没有公开证据，只能在面试里验证。简历里写明的个人范围：

- 金融行业文书写作 Agent 平台：通用文档 Agent、会话层、三个专用写作助手（后端 76 个提交），以及前端的对话式创作页。
- 智撰文书 · 深度研究 Agent：深度研究功能的 Agent 服务端和业务后端接入。智撰文书平台本身是团队产品。
- Dify 工作流自动生成：这个功能是我做的。
- Hermes 写作 Agent 服务化：把 Hermes 写作 Agent 包成异步服务接进 Dify。
- 企业级模型广场：配额与计量的接口和数据层，以及多模态接入。流式链路是参与，网关整体是团队项目。
- Agent 一体机：停在立项阶段，我写了一期、二期方案，没有进入研发。

## 5. 教育、实习和获奖（仅自述）

UIUC 硕士、UMN 学士，普渡大学和中科院自动化所的实习，以及 ACM/ICPC 获奖，这里都没有放公开证据，可以走常规的学历核验和背调。
