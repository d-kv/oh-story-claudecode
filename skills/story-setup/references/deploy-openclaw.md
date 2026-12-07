# OpenClaw развертывание

`target_cli` содержит `openclaw`, этот документ прочитан в полном объеме и выполнен в порядке SKILL.md Фаза 2.Проверка пути, обратный запуск, остаточный клиренс, маркер развертывания, шаблонный заполнитель, консолидация команд проекта и отчетность следуют публичным правилам SKILL.md.

## Список развертывания (механический обнаруживаемый)

| Source path | Target path | Owner class | Merge mode | Validation check |
|-------------|-------------|-------------|------------|------------------|
| `skills/story-setup/references/openclaw/AGENTS.md.tmpl` | `AGENTS.md` | user+managed | managed block merge | contains OpenClaw story skill routing sections |
| repository `skills/{browser-cdp,story*}/` | `skills/{browser-cdp,story*}/` | story-setup managed for known skill names | replace known skill dirs only | 14 `SKILL.md` files exist; OpenClaw-compatible frontmatter |
| repository `skills/story-setup/references/agent-references/` | Следуйте за всей предыдущей линией Skill Copy Down, этой линией no-op. | story-setup managed | Не копируйте в одиночку | every reference resolves |

## Агент Граница

** Первое издание OpenClaw не включает делегатов**: OpenClaw использует только навыки, навыки, связанные с сотрудничеством, должны быть понижены до solo/direct, а не копировать Claude/OpenCode в переднем плане непосредственно в OpenClaw anent.

## OpenClaw skills-only алгоритм развертывания

Развертывание проектов следующим образом:

1. 读取仓库当前 `skills/` 下所有包含 `SKILL.md` 的 story skill 目录（14 个：`browser-cdp` 与 `story*`）。
2. 写入目标项目 `skills/{skill-name}/`，仅替换这些 story-setup 管理的已知 skill 目录（`status: safe` 时按 SKILL.md 先清理各已知目录内源端已删除的旧文件）；保留用户在 `skills/` 下的其他目录。项目副本是整份 skill 拷贝，agent references 只使用当前规范前缀 `skills/`。
3. 每个 `SKILL.md` 必须满足 OpenClaw frontmatter 约束：`name` / `description` 是单行键值，`metadata` 是单行 JSON 对象且含 `metadata.openclaw`。
4. 用 `skills/story-setup/references/openclaw/AGENTS.md.tmpl` 按 SKILL.md「项目指令合并」写入项目 `AGENTS.md`（`--host openclaw`）。
5. `target_cli` для `.story-deployed` пишет `openclaw` или многоконцевые комбинации; `references_dir` для OpenClaw пишет `skills/story-setup/references/agent-references`.
6. Подсказка к отчету об установке приведена ниже: «Доклад о применении должен быть спровоцирован».

## аутентификация

- Check `AGENTS.md` содержит описание истории OpenClaw
- Проверяйте 14 каталогов навыков магазина под `skills/`, и каждый `SKILL.md` содержит одиночные строки `name`, одну строку `description`, одну строку JSON `metadata.openclaw`
- Проверка `skills/story-setup/references/agent-references/` с помощью каталога источников относительного пути, содержащего подкаталоги

## Отчет об установке должен быть спровоцирован

OpenClaw 首版是 skills-only；未部署 OpenClaw agents/hooks，运行时硬拦截不可用，写正文前大纲守卫、commit 提醒、session/compact 自动注入只作为 skill 内软约束；OpenClaw 在 session 启动时 snapshot eligible skills，部署后如命令/skills 未出现，需新开 OpenClaw session 或等待 skills watcher 刷新。
