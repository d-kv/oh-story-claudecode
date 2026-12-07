# Google Antigravity развертывание

`target_cli` 含 `antigravity` 时，由 SKILL.md Phase 2 完整读取并依次执行本文件。路径检查、幂等重跑、残留清理、部署标记、模板占位符和报告遵循 SKILL.md 的公共规则。`references/antigravity/` 提供 Always-On Rule、named-group hooks 与 I/O adapter；写后 findings 经 session artifact 交给 PreInvocation/Stop。

## 部署清单 — Файлы для развертывания

| Source path | Target path | Owner class | Merge mode | Validation check |
|-------------|-------------|-------------|------------|------------------|
| current package skill root + `scripts/deploy-antigravity-skills.js` | `.agents/skills/{browser-cdp,story*}/` | story-setup managed for 14 known skill names | atomically replace known dirs; preserve unknown skills; never write through symlink | 14 real skill directories with valid `SKILL.md` exist |
| `skills/story-setup/scripts/generate-antigravity-agents.mjs` + Claude agent sources | `.agents/agents/agent-name/agent.md` (`agent-name` — настоящее имя) | story-setup managed for 7 known agent definitions | generate then atomically replace known definitions; preserve unknown user agents | 7 Markdown agents parse; exact Antigravity tool names; `mainAgent: false`, `subagent: true` |
| `skills/story-setup/references/antigravity/rules/oh-story.md` | `.agents/rules/oh-story.md` | story-setup managed | replace | `trigger: always_on`; under 12,000 characters |
| `skills/story-setup/references/antigravity/hooks/hooks.json` | `.agents/hooks.json` | user+managed | replace only top-level `oh-story` group | valid Antigravity named-group schema; user groups preserved; idempotent |
| `skills/story-setup/references/antigravity/hooks/story_antigravity_hook.js` + `references/templates/hooks/story_hook_core.js` | `.agents/hooks/` same names | story-setup managed | replace | Node syntax valid; shared hook core copied from `templates/hooks/`; hook contract tests pass |
| `skills/story-setup/scripts/merge-hooks.js` | deployment helper only | story-setup helper | execute (`--host antigravity`) | atomically replaces only `oh-story`, preserves user groups, idempotent |

## Развертывание антигравитационных агентств

- Подтвердите сначала, что `node` недоступен в PATH (генерация агентов и крючки не являются), если вы пропустите, прекратите развертывание Антигравитации, не заканчивая его наполовину, и предложите установить Узел и запустить снова.
- Текст Агента основан на Claude Code Markdown. При развертывании называется `scripts/generate-antigravity-agents.mjs`, а имя инструмента, файл модели, корень ссылки и терминологическая определенность вызова Клода преобразуются в контракт Antigravity 2.0; Клод Фронтмоттер не может быть скопирован таким, какой он есть.
- 执行 `node "{story-setup skill目录}/scripts/generate-antigravity-agents.mjs" --source "{story-setup skill目录}/references/templates/agents" --dest "{项目}/.agents/agents"`。生成器先渲染全部 7 个 agent，再原子替换 `.agents/agents/agent-name/agent.md` 并清理旧版同名扁平 `.md`；保留其他用户 agent，源 frontmatter 异常时不留半更新目录，也不沿 managed agent symlink 写出项目外。
- 校验 7 个 `.md`：`name` 与父目录一致；`mainAgent: false`、`subagent: true`；模型只用 `flash` / `pro`；工具只来自官方名称 `view_file`、`find_by_name`、`grep_search`、`write_to_file`、`replace_file_content`、`multi_replace_file_content`、`run_command`；不得残留 `Read/Glob/Grep/Write/Edit/Bash` 或 `.claude/skills/` 前缀（只用 `.agents/skills/`）。
- Читайте только angent (`consistency-checker`, `story-explorer`) без письменного файла или командного инструмента; `chapter-extractor` только читает и пишет файл, без командного инструмента; остальное отображается реальными оригинальными границами Клода.
- Antigravity 用 `invoke_subagent`（`TypeName`、`Role`、`Prompt`）异步调用子代理，完成后由 `send_message` 唤醒主会话；`agy` CLI 只读子代理未暴露 `find_by_name`/`grep_search` 时，主会话在 `Prompt` 传入具体文件路径供 `read_file`（`view_file`）读取。部署后新开会话并用 `story-review` 验证 full/lean；无法解析 custom agent 时走 solo/direct fallback。

## Алгоритм развертывания антигравитации

Antigravity 2.0 использует корень проекта `.agents/` для создания `.agents/skills`, `.agents/agents`, `.agents/rules`, `.agents/hooks` и консолидирует `.agents/hooks.json`, развертывая Skills, Always-On Rule, 7 субагентов и Hooks; без изменения `~/.gemini/`.

1. 找到当前包 14 个已知 skill 目录（`browser-cdp` 与 `story*`），调用 `node "{story-setup skill目录}/scripts/deploy-antigravity-skills.js" --source "{当前 skill 包根}" --dest "{项目}/.agents/skills"` 原子物化。helper 只替换 14 个已知名称、保留用户其他 skills，源目标同 realpath 时 no-op。目标须为**真实目录**，不建 `.agents/skills → ../skills` symlink；与 `reasonix` 多端共存时，由 Antigravity 维护该真实目录（Reasonix 原生扫描 `.agents/skills` 真实目录照常生效，不另建 symlink）。
   - 若 `.agents/skills` 已是 symlink，helper 先停止且不沿链接写入。用宿主可用的提问方式说明：迁移会把链接可见 skills 复制到项目内真实目录、只更新 14 个 oh-story 名称、保留链接目标原样，但把 symlink 换成目录（可能产生较大 git diff）。仅在用户明确同意后加 `--migrate-symlink` 重跑，拒绝则停止部署并报告未获完整支持；多端部署或已有 Codex/Reasonix symlink 不得跳过此确认。
2. Нажмите на генератор «Settlement Antigravity Actes» выше, чтобы обновить семь известных определений под `.agents/agents/` и сохранить других пользователей в качестве агента; не переезжать из дома.
3. Копировать `references/antigravity/rules/oh-story.md` в `.agents/rules/oh-story.md` для проверки `trigger: always_on` и быть менее 12 000 символов.Линейка отвечает за маршрут, жесткое и компактное восстановление; она не заменяется корнем `AGENTS.md`.
4. 复制 `references/antigravity/hooks/story_antigravity_hook.js` 与 `references/templates/hooks/story_hook_core.js` 到 `.agents/hooks/`，验证 `node --check`。hook 命令以 `.agents/` 为工作目录，须写 `hooks/story_antigravity_hook.js`（勿写 `.agents/hooks/...`）；共享 core 来自唯一真源 `references/templates/hooks/story_hook_core.js`。
5. 合并 `references/antigravity/hooks/hooks.json` 到 `.agents/hooks.json`：调用 `node "{skill目录}/scripts/merge-hooks.js" --host antigravity {项目}/.agents/hooks.json {skill目录}/references/antigravity/hooks/hooks.json`，只替换顶层 `oh-story` group、保留用户 groups，复跑比对字节确认幂等；禁止写入外层 `{ "hooks": ... }` schema。
6. 校验事件边界：只注册 `PreToolUse`、`PostToolUse`、`PreInvocation`、`Stop`（`PreToolUse`/`PostToolUse` 的 `matcher` 覆盖 `write_file|edit_file`、`write_to_file|replace_file_content|multi_replace_file_content` 与 `run_command`）。PreToolUse 输出 `decision`；PostToolUse 输出 `{}`，正文 findings 经 `artifactDirectoryPath` 暂存并由下次 PreInvocation 注入；仅存在硬伤 findings（<200B/截断/拒答/占位符/工程词/复读）且模型直接结束（`NO_TOOL_CALL`/`model_stop`）时 Stop 最多续跑一次，纯风格不触发。无 SessionStart/PreCompact/PostCompact，首次上下文仅首轮（`invocationNum=0` 且 `initialNumSteps<=1`）PreInvocation 注入，compact 后由 Always-On Rule 读 `追踪/上下文.md`。
7. `.story-deployed` 的 `target_cli` 写 `antigravity` 或多端组合，`references_dir` 写 `.agents/skills/story-setup/references/agent-references`。安装报告提示新开会话重扫 Skills/Rules/Agents/Hooks，并注明 Node 为 hook 依赖。

IDE делится продуктами `.agents/` с интерактивным `agy`, не опирается на `~/.gemini/*`, поддерживает только реальный каталог в рамках проекта.

## 验证 — Проверка

- Проверьте 14 навыков магазина `.agents/skills/` как реальные каталоги и `SKILL.md` читаемые; `.agents/skills/story-setup/references/agent-references/` завершает
- 检查 `.agents/agents/` 下 7 个 Markdown agent 可解析，名称、模型档、官方工具白名单、只读边界与 `.agents/skills/` reference 前缀正确
- Проверить `.agents/rules/oh-story.md` как `trigger: always_on` и менее 12 000 символов
- 检查 `.agents/hooks.json` 有效、顶层 `oh-story` group 恰有 PreToolUse/PostToolUse/PreInvocation/Stop，用户 hook groups 保留；检查 `.agents/hooks/story_antigravity_hook.js` 与 `story_hook_core.js` 语法有效
- 用 fixture 验证：PreToolUse 缺纲/追踪时 deny、普通写入 allow、commit advisory；PostToolUse stdout 恒为 `{}` 且把正文 findings 写进 session artifact；下一次 PreInvocation 注入 findings；Stop 仅对未处理硬伤 findings 最多 continue 一次（纯风格不续跑）；干净正文清除 pending state

## 安装报告必须提示 — Отчёт об установке

新开 Antigravity conversation 刷新 customization；Hooks 依赖 PATH 中的 `node`；外部 hook API 没有 PreCompact/PostCompact，compact 恢复由 Always-On Rule 读取 `追踪/上下文.md`；IDE 与交互式 `agy` 仍建议分别实机 smoke test；命令行写作从项目目录进入交互式 `agy`，确认 `/skills`、`/agents`、`/hooks` 已发现 oh-story 后再发任务；print 模式 `agy -p` 必须带 `--add-dir "$PWD"`（实测 agy 1.2.10 带上才加载工作区 `.agents/` 的 14 个 skills、7 个 agents 与 hooks，不带则都不加载，可能回退写入 `~/.gemini/antigravity-cli/scratch/`），测试后检查 scratch 无意外小说产物。
