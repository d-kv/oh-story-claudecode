# Клауд Код развертывание

<!-- `target_cli` 含 `claude-code` -->
`target_cli` содержит `claude-code`. Этот документ читается в полном объеме и выполняется в порядке SKILL.md Фаза 2. Проверка пути, обратный путь, остаточная очистка, маркер развертывания, шаблонный заполнитель и отчет по публичным правилам SKILL.md.

## 部署清单 — Файлы для развертывания

| Source path | Target path | Owner class | Merge mode | Validation check |
|-------------|-------------|-------------|------------|------------------|
| `skills/story-setup/references/templates/CLAUDE.md.tmpl` | `CLAUDE.md` | user+managed | managed block merge | contains story skill routing sections |
| `skills/story-setup/references/templates/hooks/` | `.claude/hooks/` | story-setup managed | recursive replace | `run-story-hook.sh`, `story_hook_cli.js`, `story_hook_core.js` существуют; `node --check` действителен; `story_hook_core.js` является пятиконечной долей реального источника |
| `skills/story-setup/references/templates/rules/*.md` | `.claude/rules/*.md` | story-setup managed | replace | every rule contains `paths` frontmatter |
| `skills/story-setup/references/templates/agents/*.md` | `.claude/agents/*.md` | story-setup managed | replace | 7 agent files exist |
| `skills/story-setup/references/agent-references/` | `.claude/skills/story-setup/references/agent-references/` | story-setup managed | recursive replace (`--prune-orphans`) | all `agent-references/` refs resolve |
| `skills/story-setup/references/templates/settings-hooks.json` | `.claude/settings.local.json` | user+managed | replace managed registrations by stable hook identity | hoot JSON Valid; старый матчер зарегистрированный мигрировал, одна копия текущих команд шаблона, подключение пользователя |
| `skills/story-setup/scripts/merge-hooks.js` | Реализовано при развертывании, не скопировано в проект | story-setup helper | execute (`--host claude`) | Замените известную регистрацию крючка магазина, пользователя удержания hooks/顶层字段, миграцию v24 ?? v25 и дублирование исполнения и т. Д. |
| `skills/story-setup/scripts/copy-path-safety.js` | Не копируйте в каталог проекта перед каждым шагом рекурсивного копирования. | story-setup helper | execute | JSON позволяет копировать только тогда, когда `copy_allowed: true`; симлинк с объектом no-op; цель останавливается при источнике |
| generated sentinel | `.story-deployed` | story-setup managed | replace | contains `agents_version`, `setup_skill_version`, `target_cli`, `resolver_strategy`, `references_dir` |

`references/templates/hooks/` 内容：`run-story-hook.sh`（统一启动器，探测 Node.js 18+ 并路由 6 个 Claude hook 事件 / 8 处挂载）+ `story_hook_core.js`（正文网/大纲守卫/缺口检测/连续性/commit 侦测的共享实现，与 Codex/OpenCode/ZCode/Antigravity 同一份）+ `story_hook_cli.js`（Claude Code 统一 Node 适配器及 `analysis-input-guard`）。正文兜底限 PostToolUse Write/Edit；`cat>`/`tee` 等 Bash 写正文在 Claude 端仅运行写前守卫。

## Развертывание CLAUDE.md

Записывает корень элемента `CLAUDE.md`: `--host claude-code`, шаблон `references/templates/CLAUDE.md.tmpl`, по SKILL.md «Консолидация команд проекта».

## Развертывание крючков

- ** Возврат к копированию полного дерева каталогов**: сначала очистить старые списанные скрипты с помощью `copy-path-safety.js --prune-orphans` (старые 8 `.sh` и `lib/`), а затем скопировать `skills/story-setup/references/templates/hooks/` в пользовательский элемент `.claude/hooks/`
- 需对 `.claude/hooks/run-story-hook.sh` 设置执行权限（`chmod +x`）
- Hook работает с Node.js 18+ (`session-start` будет запрашивать установку и fail-open, когда узел отсутствует)

## Развертывание правил

- Прочитайте все файлы `.md` от `skills/story-setup/references/templates/rules/`
- Скопировать элемент пользователя `.claude/rules/` каталог

## Развертывание

- Прочитайте все файлы `.md` от `skills/story-setup/references/templates/agents/`
- Скопировать элемент пользователя `.claude/agents/` каталог
- Агентские файлы — это файлы управления story-setup, которые могут быть безопасно покрыты; только эти 7 сторон oh-story покрыты, а собственные агенты автора хранятся в каталоге.
- Текст Агента основан на Claude Code Markdown, который преобразует все остальные принимающие стороны.
- ** После развертывания** должна быть проведена новая сессия: агент регистрируется только в начале сессии; ниже приводится доклад "Доклад о присоединении должен быть указан".

### Развертывание агентских ссылок

- Запустите `copy-path-safety.js --prune-orphans` сначала для очистки отошедших файлов и пустых подкаталогов, а затем скопируйте `skills/story-setup/references/agent-references/` (в натуральной форме) в `.claude/skills/story-setup/references/agent-references/`.
- Проверка: agent/reference все `story-setup/references/agent-references/<file>.md` в источнике и цели
- `.claude/skills/story-setup/references/agent-references/`, который читается только в книге навыков, не может пересекать ссылки на навыки или проходить историю после развертывания.

## Объединить регистрацию крюков с settings.local.json

Посмотрите, существует ли `.claude/settings.local.json`: если есть, прочитайте текущую конфигурацию и сольте ее позже; если нет, создайте новый файл от Helper.

1. Подтверждает, что `node` (Node.js 18+) существует в PATH; останавливается, когда недоступен, без рукописной или упрощенной консолидации.
2. Звони в `node "{story-setup skill目录}/scripts/merge-hooks.js" --host claude --existing "{项目}/.claude/settings.local.json" --template "{story-setup skill目录}/references/templates/settings-hooks.json" --output "{项目}/.claude/settings.local.json"`.
3. helper 会移除所有已知 story-setup hook 的历史注册，再追加当前模板；因此 matcher/timeout/if 能随版本升级，同时混在旧 block 中的用户 hook 与未知顶层字段原样保留。写后解析 JSON，验证模板命令各一份、用户配置仍在，再复跑 helper 比较文件字节确认幂等。

## Добавка с маркером развертывания

- `references_dir`, пишущий `.claude/skills/story-setup/references/agent-references` (смешанный с другими запятыми на нескольких концах).
- Создает одноразовый файл тега `.claude/.agents-pending-restart` (пустого файла достаточно). `session-start` hook подтверждает, что в начале следующего сеанса агенты регистрируются с новым сеансом и тег автоматически удаляется - для подтверждения пользователю, что "перезагрузка эффективна".

## 验证 — Проверка

1. Не удалось закрыть временную папку: %
   - Проверяет, правильно ли поле `.claude/settings.local.json` и ZXZ Qooks (все зарегистрированы по маршруту `run-story-hook.sh`, старая версия независимой `.sh` очищена)
   - Убедитесь, что `.claude/hooks/run-story-hook.sh` существует и имеет разрешение на выполнение.
   - Проверяет существование `.claude/hooks/story_hook_cli.js` и `.claude/hooks/story_hook_core.js` и действительность `node --check`
2. Путь аутентификации:
   - 检查 `.claude/rules/` 下的规则文件是否存在且包含 `paths` frontmatter
3. проверки:
   - Проверяет, существуют ли 7 файлов определения агентов под `.claude/agents/`
4. Не удалось закрыть временную папку: %
   - Проверка `.claude/skills/story-setup/references/agent-references/` с помощью относительного пути каталога источника, содержащего подкаталоги, и очистка удаленных файлов с помощью каталога источника SKILL.md
   - Проверьте все `story-setup/references/agent-references/<file>.md`, чтобы решить спорный буклет

## 安装报告必须提示 — Отчёт об установке

- **重启提示（必须醒目，放进「你还需要做的事」第一条）**：本次部署写入了 `.claude/agents/`，但这些 custom agent 只在「会话启动」时才会被 Claude Code 注册成 `subagent_type`。**请新开一个 Claude Code 会话再开始写作**，否则当前会话里 story-review / story-long-write 等想 spawn `story-architect`、`narrative-writer` 等时会拿到「subagent_type 不可用」并降级 solo（单视角，失去多 agent 协作）。判断是否生效：新会话里跑 `/story-review`，报告开头「这次怎么审的」写着几个视角（完整审或精简审）即注册成功；若写着「我一个人审」说明还在旧会话或未注册。
- `/story-long-write` или `/story-short-write` при перезапуске
