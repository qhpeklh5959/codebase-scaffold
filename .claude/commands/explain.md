解释一个 MR/PR 或提交：用说人话的方式讲清它要解决什么问题、怎么实现，并用 `/review` 的口径检查是否违背 `.agent/refs/` 原则、是否复踩 `failures.md` 的坑。用法：`/explain <提交|A..B|MR URL|!IID|#PR>`

本命令只读：不修改源码、`.agent/refs`、shadow 或工作区；解析 MR 所需的 fetch 只新增临时 remote ref。解释中的推断必须标注来源。

---

## Step 1：加载知识库与失败记录

- `.agent/refs/CODEBASE.md` — 缺失则停止并提示先运行 `/bootstrap`。
- `AGENTS.md`（若存在）与 `.agent/refs/conventions.md`。
- `.agent/refs/patterns.md`、`.agent/refs/symbols.md`、`.agent/refs/shadow-state.md` 的 `## Active` 节。
- `.agent/refs/failures.md` — 逐条读取已有失败模式（错误类型、现象、根因、修正方式）；空模板时记录“暂无历史失败”。
- 仓库根 `AGENT-DEVELOPMENT.md`（若存在）。
- 需要判断依赖或引用关系时，读取 `deps.md`、`refs-registry.md` 及对应子文件。

## Step 2：解析目标

1. 解析 `$ARGUMENTS`：
   - 提交：完整/短 SHA、`HEAD`、`HEAD~2`。
   - 范围：`A..B`。
   - MR/PR：`!123`（GitLab）、`#123`（GitHub），或包含 `/merge_requests/<iid>`、`/pull/<n>` 的 URL。
2. 用 `git remote get-url origin` 识别平台（github.com / gitlab）。
3. 解析出 `BASE` 与 `HEAD_REF`：
   - 提交：`BASE=<sha>^`、`HEAD_REF=<sha>`；根提交用空树 `4b825dc642cb6eb9a060e54bf8d69288fbee4904` 作为 BASE。
   - 范围：`A..B`。
   - GitHub PR：优先 `gh pr view <n> --json title,body,baseRefName,headRefOid`；否则 `git fetch origin refs/pull/<n>/head:refs/remotes/explain/pr-<n>`，BASE 取 `git merge-base origin/<base> explain/pr-<n>`，base 未知时用 `origin/HEAD`。
   - GitLab MR：优先 `glab mr view <iid>`；否则 `git fetch origin refs/merge-requests/<iid>/head:refs/remotes/explain/mr-<iid>`，BASE 同理。
4. 取不到 MR 元数据时继续，但输出中必须标注“MR 描述不可用，需求由提交信息/代码推断”。
5. 记录 `git log --oneline --no-merges $BASE..$HEAD_REF` 与 `git diff --stat $BASE..$HEAD_REF`。

## Step 3：还原需求（说人话）

按顺序找证据，找不到就标“推断”：

1. MR/PR 标题与描述（若可用）。
2. 提交信息（标题 + body，含 issue 链接）。
3. 测试/断言变化：测试新增了什么行为，通常就是需求。
4. 文档、配置、接口契约变化。
5. 代码注释与命名。

输出：

- 2~4 句话讲清“原来有什么问题/缺口 → 这次要达成什么”。
- 明确谁在什么场景下受益或受影响。
- 区分【事实】（有引用）与【推断】（标注依据）。

## Step 4：拆解实现（人话 + 图）

1. 改动地图：按模块/文件类型列表（源码、测试、文档、配置、skill/command），每个文件一句话说明改了什么；大 MR 只列关键文件，其余聚合。
2. 实现原理：
   - 变更前：旧流程/旧行为。
   - 变更后：新流程/新行为。
   - 关键决策：为什么这样做（有证据才写，否则标推断）。
   - 领域名词首次出现时用一句业务语言解释。
3. 示意图（认为必要时才画，最多 1~2 张）：
   - 请求/调用流：`sequenceDiagram`。
   - 状态/生命周期：`stateDiagram-v2`。
   - 数据/处理流或分支决策：`flowchart LR`。
   - 图不超过 15 个节点，节点名用业务词，不堆文件名。
   - 目标环境可能不渲染 Mermaid 时，附等价 ASCII 简图。
4. 不贴大段代码；引用关键行用 `文件:行号`，必要时引用 ≤3 行。

## Step 5：行为变化、兼容性与验证

- 对外行为、接口、数据格式是否变化，是否破坏兼容。
- 配置、迁移、回滚影响。
- 测试覆盖了什么、没覆盖什么，列出未覆盖分支。
- 验证命令从 README / CI / 构建配置中提取；找不到就写“未找到”。

## Step 6：知识库合规审查（复用 review）

先读取 `.claude/commands/review.md`，按其中的检查项和严重级别对 `$BASE..$HEAD_REF` 做只读审查，不另起一套规则：

- 前置/遮蔽、refs 记录、skill/command 结构、依赖来源、模式一致性、失败与验证、部署边界。
- 每条 Blocker/Warning 给 refs 实际 `文件:行号` + 改动侧 `文件:行号`。
- 回读 refs 锚点；过期/缺失标 `[refs-stale]` 或 `Unverifiable`。
- 只读；修复建议指向 `/extend`，知识更新指向 `/reflect`。

## Step 7：failures.md 复踩检查

对 `failures.md` 每个条目做匹配：

- 匹配维度：错误类型、涉及文件/模块、触发条件、症状。
- 结论三档：`命中`（本次改动直接重现该坑）/ `可能命中`（条件相似但证据不足）/ `未命中`。
- 命中项给出失败条目、匹配证据、规避建议；空模板写“failures.md 暂无历史失败，无法比对”。
- 发现新的可复用失败模式时建议 `/reflect` 写入；本命令不直接改 refs。

## Step 8：输出

按以下结构输出（中文、说人话）：

```
# <MR/提交标题> 解释
## 一句话
## 需求与背景
## 改动地图
## 实现原理
## 示意图（可选）
## 行为变化与兼容性
## 测试与验证
## 知识库审查
## failures.md 复踩检查
## 未确认项
```

- 开头先给“这个改动到底在干嘛”的 2~4 句总结。
- 事实与推断分开；推断必须标注依据。
- 审查表格按 Blocker / Warning / Unverifiable 排序并给汇总。
- 明确列出未能获取的上下文（MR 描述、CI 结果等）。

## Step 9：更新 failures.md

仅当解释过程本身失败（引用无法解析、fetch 失败、平台 API 不可用且无本地 ref）时，按错误类型记录根因与修正方式；不记录解释结论或审查发现。

## 重试规则

解析/fetch 失败时：1. 解析错误；2. 查阅 `.agent/refs/failures.md`；3. 修正后重试，最多 3 次；3 次失败后报告根因并停止。