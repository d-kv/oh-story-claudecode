# Генерический веб-ИИ / Развертывание других агентов

`target_cli` содержит `generic`, этот документ прочитан в полном объеме и выполнен в порядке SKILL.md Фаза 2.Проверка пути, обратный запуск, остаточный клиренс, маркер развертывания, шаблонный заполнитель, консолидация команд проекта и отчетность следуют публичным правилам SKILL.md.

## Список развертывания (механический обнаруживаемый)

| Source path | Target path | Owner class | Merge mode | Validation check |
|-------------|-------------|-------------|------------|------------------|
| `skills/story-setup/references/generic/AGENTS.md.tmpl` | `AGENTS.md` | user+managed | managed block merge | contains generic story skill routing sections |
| repository `skills/{browser-cdp,story*}/` | `skills/{browser-cdp,story*}/` | story-setup managed for known skill names | replace known skill dirs only | 14 `SKILL.md` files exist; OpenClaw-compatible frontmatter |
| repository `skills/story-setup/references/agent-references/` | Следуйте за всей предыдущей линией Skill Copy Down, этой линией no-op. | story-setup managed | Не копируйте в одиночку | every reference resolves |

## Общий веб-алгоритм AI/другой алгоритм развертывания агентов

Общий путь для читаемых файлов проекта NarraFork, Web AI, Custom Agent, только `AGENTS.md` и локальный `skills/` проекта. Original hooks/agents не развернут; проверьте на наличие навыков мягкого исполнения, разделенных между solo/direct запасной вариант.

1. 复制仓库当前 `skills/` 下所有包含 `SKILL.md` 的 story skill 目录（14 个：`browser-cdp` 与 `story*`）到目标项目 `skills/{skill-name}/`；仅替换这些 story-setup 管理的已知 skill 目录（`status: safe` 时按 SKILL.md 先清理各已知目录内源端已删除的旧文件），保留用户其他目录。项目副本是整份 skill 拷贝，agent references 只使用当前规范前缀 `skills/`。
2. 用 `skills/story-setup/references/generic/AGENTS.md.tmpl` 按 SKILL.md「项目指令合并」写入项目 `AGENTS.md`（`--host generic`）。
3. `target_cli` для `.story-deployed` пишет `generic` или многоканальные комбинации; `references_dir` пишет `skills/story-setup/references/agent-references` для дженериков.
4. Подсказка к отчету об установке приведена ниже: «Доклад о применении должен быть спровоцирован».

## аутентификация

- Проверить `AGENTS.md` на универсальное название магазина
- Проверьте 14 каталог памяти хранилища под `skills/` и читаемый на `SKILL.md`
- Проверка `skills/story-setup/references/agent-references/` с помощью каталога источников относительного пути, содержащего подкаталоги

## Отчет об установке должен быть спровоцирован

Дженерик не развертывает платформы, которые зарезервированы для муравьев hooks/custom; контурные охранники, сигнализация, инъекции session/compact и т. Д., Выполняют жесткие перехваты в сотрудничестве с несколькими сторонами, либо по навыкам внутреннего смягчения, либо по solo/direct Fallback.
