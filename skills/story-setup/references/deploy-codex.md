# Развертывание кода

<!-- `target_cli` 含 `codex` -->
`target_cli` содержит `codex`, этот документ прочитан в полном объеме и выполнен в порядке SKILL.md Фаза 2.Проверка пути, обратный запуск, остаточный клиренс, маркер развертывания, шаблонный заполнитель, консолидация команд проекта и отчетность следуют публичным правилам SKILL.md.

## 部署清单 — Файлы для развертывания

| Source path | Target path | Owner class | Merge mode | Validation check |
|-------------|-------------|-------------|------------|------------------|
| `skills/story-setup/references/codex/AGENTS.md.tmpl` | `AGENTS.md` | user+managed | managed block merge | contains Codex story skill routing sections |
| `skills/story-setup/scripts/generate-codex-agents.mjs` + `references/templates/agents/` | `.codex/agents/` | story-setup managed | generate then replace | 7 TOML agent files parse and contain `name`/`description`/`developer_instructions` |
| `skills/story-setup/references/codex/hooks/hooks.json` | `.codex/hooks.json` | user+managed | replace managed registrations by stable hook identity | hook JSON valid; all stale direct/launcher registrations removed, current 6 registrations present exactly once |
| `skills/story-setup/references/codex/hooks/{story_codex_hook.js,run-story-hook.sh,run-story-hook.cmd}` + `references/templates/hooks/story_hook_core.js` | Файл `.codex/hooks/` с одинаковым именем | story-setup managed | Заменить (обновлено и удалено `story_codex_hook.py`) | Адаптер, общий ядерный и непенсионный `story_codex_hook.py`; общий ядерный от `templates/hooks/story_hook_core.js` |
| `skills/story-setup/scripts/merge-hooks.js` | Реализовано при развертывании, не скопировано в проект | story-setup helper | execute (`--host codex`) | Замените известный реестр управления, сохраните пользовательские крючки с неизвестными полями верхнего уровня, результатами и т. д. |
| `skills/story-setup/references/agent-references/` | `.codex/skills/story-setup/references/agent-references/` | story-setup managed | recursive replace (`--prune-orphans`) | all refs resolve |

## Развертывание агентов Кодекса

- Исполнение `node "{story-setup skill目录}/scripts/generate-codex-agents.mjs" --source "{story-setup skill目录}/references/templates/agents" --dest "{项目}/.codex/agents"` является окончательным поколением 7 `.toml` (полная проверка и высвобождение атомов, сохранение файлов пользователя, не являющихся `.toml`)
- Убедитесь, что каждый TOML может быть разборчив и содержит поля, необходимые для кода: `name`, `description`, `developer_instructions`
- Агент только для чтения (`consistency-checker`, `story-explorer`) должен хранить `sandbox_mode = "read-only"`; `chapter-extractor` должен записывать пакетные входные файлы без песочницы только для чтения.
- **部署后必须 trust + 新开 Codex 会话**（报告文案与 fallback 规则见下方「安装报告必须提示」）；hooks 未在 `/hooks` 信任前会被 Codex 直接跳过（不报错也不提示），包括写正文前的大纲守卫；若运行时返回 `unknown agent_type`，调用方必须降级 solo/direct 并报告 fallback。
- Начните с `copy-path-safety.js --prune-orphans`, чтобы очистить удаленные файлы и пустые подкаталоги, а затем перекопировать `skills/story-setup/references/agent-references/` (в натуральной форме) в `.codex/skills/story-setup/references/agent-references/`; используйте `.codex/skills/` только, не проходя через исторические пути.

## Код hooks.json Слияние алгоритм

Codex 项目 hooks 部署到 `.codex/hooks.json`；运行脚本从 `references/codex/hooks/`（`story_codex_hook.js`、`run-story-hook.sh`、`run-story-hook.cmd`）与 `references/templates/hooks/story_hook_core.js` 部署到 `.codex/hooks/`（升级若残留退役 `.codex/hooks/story_codex_hook.py` 则删除并记入报告）。JSON 只负责定位项目根与传递 event，Node.js 运行时探测由平台 launcher 统一处理。

1. Позиционирует текущий каталог навыков story-setup и читает `references/codex/hooks/hooks.json` как единственный текущий шаблон для чтения элементов `.codex/hooks.json` (который считается пустым объектом, когда они не существуют).
2. Подтверждает, что `node` (Node.js 18+) существует в PATH; останавливается, когда недоступен, без рукописной или упрощенной консолидации JSON.
3. 调用 `node "{story-setup skill目录}/scripts/merge-hooks.js" --host codex --existing "{项目}/.codex/hooks.json" --template "{story-setup skill目录}/references/codex/hooks/hooks.json" --output "{项目}/.codex/hooks.json"`。该 helper 会识别旧直调 `story_codex_hook.py`、当前 `run-story-hook.sh` 和 `run-story-hook.cmd` 三类管理身份，先移除所有已知管理注册，再追加当前模板。
4. 保留用户已有的非 story-setup hooks、matcher 块与未知顶层字段。重复执行必须幂等；禁止再按原始 `command` 字符串追加去重，否则 v17 直调命令会与 v18 launcher 双重注册。
5. 写入后解析 JSON 验证：旧直调 `story_codex_hook.py` 命令数为 0，当前模板 6 个注册各存在且仅存在一次，用户 hook 与未知顶层字段仍在。然后提示用户：项目 `.codex/` 层需要被 Codex trust，非 managed command hooks 还需要在 `/hooks` 中 review/trust 后才会运行；Windows 下走 `commandWindows`，launcher 从当前目录向上定位项目 `.codex/hooks/`，与 POSIX 路径的嵌套目录行为一致。

## AGENTS.md и маркер развертывания

- 将 `references/codex/AGENTS.md.tmpl` 按 SKILL.md「项目指令合并」写入根 `AGENTS.md`（`--host codex`）。
- `target_cli` для `.story-deployed` пишет `codex` или многоконцевые комбинации, `references_dir` пишет `.codex/skills/story-setup/references/agent-references`.

## 验证 — Проверка

- Check `AGENTS.md` содержит разделы маршрутизации с описанием истории Codex
- 检查 `.codex/agents/` 下 7 个 `.toml` agent 定义文件存在并可解析
- Убедитесь, что `.codex/hooks.json` существует и действителен для JSON, Unix `command` запускается только через `run-story-hook.sh`, Windows `commandWindows` запускается только через `run-story-hook.cmd`; никакая регистрация `story_codex_hook.py` не является прямой.
- Проверка `.codex/hooks/story_codex_hook.js`, `story_hook_core.js`, `run-story-hook.sh`, `run-story-hook.cmd` существует и `node --check` действителен, диск не списан `.codex/hooks/story_codex_hook.py`, пусковая установка POSIX/Windows может позиционировать корень проекта из вложенного cwd
- Проверка `.codex/skills/story-setup/references/agent-references/` с помощью относительного пути каталога источника, содержащего подкаталоги, и очистка удаленных файлов с помощью каталога источника SKILL.md

## 安装报告必须提示 — Отчёт об установке

Codex 需要 trust 项目 `.codex/` 配置层，并在 `/hooks` review/trust 非 managed hooks——**未信任前 Codex 会直接跳过这些 hooks，写正文前的大纲守卫也不生效，且不报错**；自动化里的 `codex exec` 可加 `--dangerously-bypass-hook-trust`；部署后新开 Codex 会话让 custom agents 生效；若当前运行时仍返回 `unknown agent_type`，按各 skill 的 fallback 规则降级 solo/direct。
