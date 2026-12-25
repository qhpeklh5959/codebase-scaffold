# Codebase Agent 脚手架

将 Codex / Claude Code / DSH 的能力与大型代码库结合，提供**扩展实现、测试生成、调用链追踪、遮蔽与恢复**能力，并通过持续学习机制形成代码库专属知识库。

## 快速开始

### 1. 部署到目标代码库

将以下内容复制到你的代码库根目录：

```
your-project/
├── AGENTS.md                      ← Codex / DSH 项目行为规则
├── .codex/
│   └── skills/
│       ├── bootstrap/SKILL.md     ← Codex / DSH 可直接加载的 skills
│       ├── companion/SKILL.md
│       ├── extend/SKILL.md
│       ├── test-gen/SKILL.md
│       ├── trace/SKILL.md
│       ├── gen-command/SKILL.md
│       ├── import-dep/SKILL.md
│       ├── ref-from/SKILL.md
│       ├── shadow/SKILL.md
│       ├── rollback/SKILL.md
│       ├── reflect/SKILL.md
│       ├── review/SKILL.md
│       ├── update-ref/SKILL.md
│       └── explain/SKILL.md
└── .agent/
    ├── refs/
    │   ├── failures.md           ← 从本脚手架复制（空模板）
    │   ├── shadow-state.md       ← 从本脚手架复制（空模板）
    │   ├── deps.md               ← 从本脚手架复制（空模板）
│   │   ├── refs-registry.md      ← 从本脚手架复制（空模板）
    │   └── command-suggestions.md ← 从本脚手架复制（空模板）
    ├── shadows/                  ← 由 `$shadow` 自动创建，存放原始代码备份
    └── refs/deps/                ← 由 `$import-dep` 自动创建，存放依赖库接口描述
```

或直接在项目根目录运行：

```bash
cp -r /path/to/codebase-agent/AGENTS.md .
cp -r /path/to/codebase-agent/.codex .
cp -r /path/to/codebase-agent/.claude .  # Claude Code 命令入口（同时是 Codex/DSH 引用的共享工作流）
mkdir -p .agent/refs
cp /path/to/codebase-agent/.agent/refs/{failures,deps,refs-registry,shadow-state,command-suggestions}.md .agent/refs/
```

不要复制脚手架自身生成的 `.agent/refs/CODEBASE.md`、`symbols.md`、`conventions.md`、`patterns.md`，也不要复制 `AGENT-DEVELOPMENT.md` 或 `.agent/self/`；目标代码库应在部署后自行运行 `$bootstrap` 生成这些项目专属文档。

### 2. 初始化知识库（仅需一次）

```
$bootstrap
```

或指定路径：

```
$bootstrap /path/to/your/project
```

### 3. 初次进入代码库：典型工作流

以一个 Java Spring Boot 项目为例，从零开始理解并开发：

```bash
# Step 1：初始化知识库（分析目录结构、提取符号、归纳规范）
$bootstrap

# bootstrap 完成后，agent 会输出类似：
# 建议的 trace 任务：
# 1. $trace UserController.createUser  — 入口链路，了解请求如何流转
# 2. $trace UserService.createUser     — 核心业务方法
# 3. $trace UserRepository.save        — 持久化层实现

# Step 2：按建议追踪核心调用链，建立对代码库的立体认知
$trace UserController.createUser

# Step 3：若依赖了外部库（如 common-utils），导入其接口描述
$import-dep ../common-utils --name common-utils

# Step 4：若有参考库可借鉴实现思路（如另一个服务的缓存方案）
$ref-from ../order-service --name order-service --focus "缓存层实现"

# Step 5：让 agent 分析代码库，建议适合封装的定制 command
$gen-command --suggest
# 输出示例：
# - gen-controller：为新 API 生成 Controller + Service + Repository 三件套
# - run-migration：清理 + 构建 + 执行数据库 migration

# 生成建议中的 command
$gen-command --create gen-controller

# 或直接描述需求生成
$gen-command 为每个新 API 接口生成 Controller + Service + Repository 三件套骨架

# Step 6：开始实现新功能
$companion 实现 UserService.updateProfile 方法，支持修改昵称和头像

# Step 7：生成测试
$test-gen src/service/UserService.java 85

# Step 8：任务结束后更新知识库
$reflect
```

### 4. 开始使用

```bash
# 实现一个方法
$extend 实现 UserService.createUser 方法，要求持久化到数据库并发送欢迎邮件

# 陪跑开发：先生成计划和 checklist，再持续同步已验证的知识库
$companion 实现 UserService.updateProfile，支持修改昵称和头像
# `.agent/work/` 保存本次任务过程；`.agent/refs/` 只保存已经验证、可复用的项目知识。

# 实现一个新类
$extend 实现 EmailNotifier 类，实现 Notifier 接口

# 为某个文件生成测试，目标覆盖率 85%
$test-gen src/service/UserService.java 85

# 查看 agent 自动建议的定制 command
$gen-command --list

# 分析代码库，主动生成建议（不主动调用时也会由 bootstrap/reflect 触发）
$gen-command --suggest

# 生成某条建议
$gen-command --create gen-controller

# 直接描述需求，生成定制 command
$gen-command 为每个新 API 接口生成 Controller + Service + Repository 三件套骨架

# 导入有调用关系的依赖库 API
$import-dep ../codebase-a --name codebase-a

# 依赖库升级后刷新
$import-dep ../codebase-a --name codebase-a --refresh

# 参考另一个代码库的实现模式（无调用关系）
$ref-from ../codebase-b --name codebase-b

# 聚焦特定领域提取参考模式
$ref-from ../codebase-b --name codebase-b --focus "缓存层实现,错误处理"

# 追踪方法调用链（自动识别跨库调用节点）
$trace UserService.createUser

# 追踪调用链（同时显示谁调用了它）
$trace UserService.createUser --callers

# 遮蔽一个方法（替换为 stub，原始代码自动备份 + 生成功能描述）
$shadow UserService.createUser --mode throw --reason "隔离排查依赖问题"

# 遮蔽整个类（stub 模式）
$shadow PaymentService --mode log

# 遮蔽整个子包（stub 模式）
$shadow com.example.service --mode no-op

# 遮蔽子包，同时中性化所有调用方的依赖（可选）
$shadow com.example.service --mode no-op --strip-callers

# 完全卸载子包：删除目标文件，修改所有依赖方使代码库可编译
$shadow com.example.service --mode unload

# 恢复被遮蔽的方法（extend 自动检测 shadow 状态，读功能描述重写）
$extend 实现 UserService.createUser

# 直接回滚到原始备份代码（跳过 agent 重写）
$rollback UserService.createUser

# 查看所有遮蔽状态 / 可回滚项
$rollback --list

# 更新知识库（建议每次任务后运行）
$reflect
```

## 目录说明

| 路径 | 说明 |
|------|------|
| `AGENTS.md` | Codex / DSH Agent 行为规则（前置检查、进展汇报、重试规则、输出规范） |
| `.codex/skills/bootstrap/SKILL.md` | 分析代码库，初始化 `.agent/refs/` |
| `.codex/skills/companion/SKILL.md` | 计划与 checklist 先行地陪跑开发，同步已验证的知识库 |
| `.codex/skills/extend/SKILL.md` | 实现方法或类；若目标处于 shadow 状态，自动切换为恢复模式（支持包级） |
| `.codex/skills/test-gen/SKILL.md` | 生成测试，达到指定覆盖率 |
| `.codex/skills/trace/SKILL.md` | 静态调用链追踪 |
| `.codex/skills/gen-command/SKILL.md` | 扩展 agent 自身：自动建议或按需生成定制 skill |
| `.codex/skills/import-dep/SKILL.md` | 导入有调用关系的依赖库公共 API，建立依赖接口层 |
| `.codex/skills/ref-from/SKILL.md` | 从无调用关系的参考库中提取实现模式和架构思路 |
| `.codex/skills/shadow/SKILL.md` | 遮蔽方法/类/子包为 stub；可选 `--strip-callers` 同时中性化调用方 |
| `.codex/skills/rollback/SKILL.md` | 直接将备份代码覆写回代码库，支持包级和调用方一并回滚 |
| `.codex/skills/reflect/SKILL.md` | 更新知识库，总结经验 |
| `.codex/skills/review/SKILL.md` | 按 refs 审查当前改动，输出带引用的只读报告 |
| `.codex/skills/update-ref/SKILL.md` | 拉取远端并快进本地（脏工作区自动暂存并恢复），按变更更新 refs 并给出 trace 建议 |
| `.codex/skills/explain/SKILL.md` | 用说人话方式解释 MR/提交的需求与实现（可画图），并检查 refs 与 failures |
| `.claude/commands/` | Claude Code 的 `/` 命令入口；同时是 Codex/DSH skills 引用的共享工作流 |
| `.agent/refs/CODEBASE.md` | 代码库概览（由 bootstrap 生成） |
| `.agent/refs/symbols.md` | 关键符号索引（由 bootstrap 生成） |
| `.agent/refs/conventions.md` | 编码规范（由 bootstrap 生成） |
| `.agent/refs/patterns.md` | 扩展模式（由 bootstrap 生成） |
| `.agent/refs/failures.md` | 失败记录，持续更新 |
| `.agent/refs/deps.md` | 依赖库注册表（有调用关系，由 `$import-dep` 维护） |
| `.agent/refs/deps/{name}/` | 依赖库的接口描述（symbols + 可选 conventions） |
| `.agent/refs/refs-registry.md` | 参考库注册表（无调用关系，由 `$ref-from` 维护） |
| `.agent/refs/refs/{name}/` | 参考库的模式描述（patterns + 可选 conventions） |
| `.agent/refs/command-suggestions.md` | 定制 command 建议清单（由 bootstrap/reflect/gen-command 写入） |
| `.agent/refs/shadow-state.md` | 遮蔽状态记录（Active / Restored / Rolled Back） |
| `.agent/shadows/` | 原始代码备份（由 `$shadow` 自动创建） |

## 设计原则

- **高内聚**：每个 skill 职责单一，refs 文件按主题隔离
- **低耦合**：skill 之间不互相调用，只通过 `.agent/refs/` 共享知识
- **可复用**：skills 是通用的，refs 是代码库专属的
- **持续学习**：failures.md 随每次任务积累，避免重复犯错

## 注意事项

- `bootstrap` 生成的 refs 是起点，会随使用逐渐完善
- `trace` 是纯静态分析，接口多态场景会标注 `[dynamic]` 提示
- `shadow` / `extend`（恢复模式） / `rollback` 具有依赖关系：必须先 shadow 才能触发恢复或回滚；extend 恢复后仍可 rollback（备份默认保留）
- `extend` 恢复模式使用 agent 重写，设计语言一致但结果可能与原始有差异；`rollback` 直接复原原始代码，结果确定但可能与当前代码库存在兼容性问题
- 建议将 `.agent/refs/` 提交到版本控制，团队共享知识库；`.agent/shadows/` 按需决定是否提交
- `failures.md` 尤其值得保留，记录了代码库特有的"坑"

## 三种 CLI 入口

| CLI | 入口 | 调用方式 |
|---|---|---|
| Codex | `.codex/skills/<name>/SKILL.md` | `$name` |
| Claude Code | `.claude/commands/<name>.md` | `/name` |
| DSH | `.dsh/skills -> ../.codex/skills` | `skill` 工具 |

三个入口共享同一份工作流：`.claude/commands/<name>.md` 保存完整步骤，`.codex/skills/<name>/SKILL.md` 是指向它的薄入口；DSH 通过软链复用 Codex 入口。

部署到新仓库时，除上面的复制步骤外，还要为 DSH 建立软链：

```bash
mkdir -p .dsh && ln -s ../.codex/skills .dsh/skills
```

Windows 无软链权限时使用 `mklink /D .dsh\skills ..\.codex\skills`，或直接复制 `.codex/skills`。

Claude Code 还需要项目根的行为规则 `CLAUDE.md`；目标仓库没有时一并复制：

```bash
cp /path/to/codebase-agent/CLAUDE.md .
```
