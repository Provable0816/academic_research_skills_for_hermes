# Academic Research Skills — Claude Code → Hermes 适配报告

原仓库: https://github.com/Imbad0202/academic-research-skills (v3.11.0)
适配日期: 2026-06-04
适配者: Provable (Hermes Agent)

---

## 总体概览

将 4 个 Claude Code Skill 及其全部支持文件转换为 Hermes Agent Skill 格式。
总计转换 **215 个文件**（~3MB），分布如下：

| Skill | 原始规模 | 文件数 | 大小 |
|-------|---------|--------|------|
| academic-paper | 12 个 agent, 10 个 mode | 60 | 940 KB |
| academic-paper-reviewer | 7 个 agent, 6 个 mode | 25 | 352 KB |
| academic-pipeline | 5 个 agent, 10 阶段工作流 | 30 | 500 KB |
| deep-research | 14 个 agent, 7 个 mode | 52 | 700 KB |
| shared | 共享协议/框架/合同 | 48 | 536 KB |

---

## 存放位置

所有转换后的 skill 存放在:

```
~/.hermes/skills/research/
├── academic-paper/
│   ├── SKILL.md
│   ├── agents/           (12 个 agent 提示文件)
│   ├── references/       (26 个参考文档)
│   ├── templates/        (11 个论文模板)
│   └── examples/         (10 个示例)
├── academic-paper-reviewer/
│   ├── SKILL.md
│   ├── agents/           (7 个 agent 提示文件)
│   ├── references/       (12 个参考文档)
│   ├── templates/        (3 个模板)
│   └── examples/         (2 个示例)
├── academic-pipeline/
│   ├── SKILL.md
│   ├── agents/           (5 个 agent 提示文件)
│   ├── references/       (20 个参考文档)
│   ├── templates/        (1 个模板)
│   └── examples/         (3 个示例)
├── deep-research/
│   ├── SKILL.md
│   ├── agents/           (14 个 agent 提示文件)
│   ├── references/       (23 个参考文档)
│   ├── templates/        (6 个模板)
│   └── examples/         (8 个示例)
└── shared/               (48 个跨 skill 共享文件)
    ├── mode_spectrum.md
    ├── handoff_schemas.md
    ├── raise_framework.md
    ├── collaboration_depth_rubric.md
    ├── contracts/
    ├── references/
    ├── agents/
    └── ...
```

---

## 修改清单

### 1. SKILL.md 前导信息 (Frontmatter) 格式转换

#### 原始 Claude Code 格式:
```yaml
---
name: academic-paper
description: "..."
metadata:
  version: "3.2.0"
  last_updated: "2026-06-01"
  status: active
  data_access_level: redacted
  task_type: open-ended
  related_skills:
    - deep-research
---
```

#### Hermes 格式:
```yaml
---
name: academic-paper
description: "..."
version: 3.2.0
author: Cheng-I Wu (original), adapted for Hermes by sizheng
license: CC-BY-NC-4.0
metadata:
  hermes:
    tags: [academic, paper-writing, ...]
    related_skills: [deep-research, academic-paper-reviewer, ...]
---
```

**变更说明:**
- `metadata` 移至顶层字段 (`version`, `author`, `license`)
- 新增 `metadata.hermes.{tags, related_skills}` Hermes 特有元数据
- 移除 Claude 专用字段: `data_access_level`, `task_type`, `status`, `last_updated`
- 保留原始版本号和许可协议 (CC-BY-NC-4.0)

### 2. 删除的内容

| 删除项 | 原因 |
|--------|------|
| `.claude/CLAUDE.md` | Claude Code 专用配置，Hermes 不需要 |
| `.claude-plugin/` | Claude Code 插件元数据 |
| `.claude/CHANGELOG.md` | Claude Code 版 CHANGELOG |
| `commands/` | Claude Code 斜杠指令 (在 Hermes 中 skill 由触发词自动加载) |
| `.github/` | CI/CD 工作流，项目无关 |
| `tests/` | Claude Code 测试基础设施 |
| `evals/` | Claude Code 评测框架 |
| `docs/` 设计文档 | Claude Code 版本特定设计文档 |
| `scripts/` | Claude Code 运行脚本 |
| `agents/` (顶层共享) | Claude Code 共享 agent |
| `.gitignore`, `CHANGELOG.md`, `CONTRIBUTING.md` 等 | 项目元数据 |

### 3. 文本内容替换

以下替换应用于所有 4 个 SKILL.md 的正文部分:

| 原始引用 | 替换为 | 原因 |
|---------|--------|------|
| `.claude/CLAUDE.md` | `this skill documentation` | Claude 配置引用 → 自引用 |
| `shared/references/` | `shared/` | 目录结构扁平化 |
| `WebSearch` | `web_search` | Claude 工具 → Hermes 工具 |
| `WebFetch` | `web_extract` | Claude 工具 → Hermes 工具 |
| `Glob` | `search_files` | Claude 文件搜索 → Hermes 文件搜索 |
| `Grep` | `search_files` | Claude 内容搜索 → Hermes 内容搜索 |
| `Bash` | `terminal` | Claude Shell → Hermes terminal |

### 4. 新增内容

每个 SKILL.md 开头新增 Hermes 适配说明:

```
> **Hermes Adaptation Note**: This skill was originally designed for Claude Code
> and has been adapted for Hermes Agent. Subagent delegation uses Hermes
> `delegate_task` with agent prompt files from `agents/`. Web operations use
> `web_search`/`web_extract`. File operations use `search_files`/`read_file`/
> `write_file`/`patch`. Shell commands use `terminal`.
> Original source: https://github.com/Imbad0202/academic-research-skills
```

### 5. 保留内容 (未修改)

以下内容 **完全保留原样**，无需修改即可在 Hermes 中使用:

| 目录/文件 | 内容 | 原因 |
|----------|------|------|
| `agents/*.md` | 各 Agent 的角色定义和提示词 | Markdown 自然语言提示，跨平台通用 |
| `references/*.md` | 论文写作/审稿/研究方法论参考 | 纯知识内容，不依赖平台 |
| `templates/*.md`, `templates/*.tex` | 论文模板 | 学术模板，跨平台通用 |
| `examples/*.md` | 使用示例和工作流示例 | 教学材料，平台无关 |
| `shared/*.md` | 跨 skill 共享协议 | 协议定义，平台无关 |

---

## 工具映射参考

当在 Hermes 中使用这些 skill 时，Agent 的指令中涉及的 Claude Code 工具应该这样映射:

| Claude Code 工具 | Hermes 等效工具 | 用途 |
|-----------------|----------------|------|
| `Task` (subagent) | `delegate_task` | 子任务委派 |
| `WebSearch` | `web_search` | 网络搜索 |
| `WebFetch` | `web_extract` | 网页内容提取 |
| `Glob` | `search_files(target='files')` | 文件搜索 |
| `Grep` | `search_files(target='content')` | 内容搜索 |
| `Read` | `read_file` | 文件读取 |
| `Write` | `write_file` | 文件写入 |
| `Edit` | `patch` | 文件编辑 |
| `Bash` | `terminal` | Shell 命令 |

---

## Skill 使用说明

### 在 Hermes 中触发 Skill

Skill 通过描述中的触发关键词自动加载。例如:

- 说 "write a paper on..." 触发 `academic-paper`
- 说 "review this paper" 触发 `academic-paper-reviewer`
- 说 "run the full research pipeline" 触发 `academic-pipeline`
- 说 "deep research on..." 触发 `deep-research`

### Subagent 委派

在 skill 执行过程中需要委派子任务时，使用 `delegate_task` 工具，
将对应的 `agents/<agent_name>.md` 文件作为 context 传入。

示例:
```
delegate_task(
  goal="Conduct configuration interview for paper writing",
  context=read_file("~/.hermes/skills/research/academic-paper/agents/intake_agent.md"),
  toolsets=["terminal", "file", "web"]
)
```

### 跨 Skill 引用

`related_skills` 字段已正确设置为 Hermes 中对应的 skill 名称。
Hermes 会在加载时自动解析引用关系。

---

## 已知限制

1. **无 Slash 命令系统**: Claude Code 的 `/ars-full` 等斜杠命令在 Hermes 中不可用。
   替代方案: 使用自然语言触发词（已在 description 中定义）。

2. **无 Claude Code Plugin 系统**: `.claude-plugin/marketplace.json` 定义的插件元数据不适用。
   Hermes skill 通过 `~/.hermes/skills/` 目录自动发现。

3. **Subagent 上下文大小**: agent 提示文件有些较大（5-20KB）。
   使用 `delegate_task` 时建议只传入对应 phase 的 agent 文件，避免传入所有文件。

4. **首次加载**: 新的 session 才能看到新 skill（skill 加载器在会话启动时初始化）。

---

## 后续建议

1. 在 Hermes 中实际运行一个完整 pipeline 测试
2. 根据运行结果微调 agent 提示中的工具名称引用
3. 考虑将 `shared/` 目录中的协议文件整合为 Hermes skill 的 `references/` 子目录
4. 如果某个 agent 在 Hermes 中表现不佳，可以创建对应的 `skill_manage patch` 调整
