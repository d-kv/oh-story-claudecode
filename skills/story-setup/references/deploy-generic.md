# Настройка проекта для OpenClaude, веб-ИИ и других агентов

<!-- 通用 Web AI / 其他 Agent -->
<!-- `target_cli` 含 `generic` -->
Этот профиль используется на второй фазе `story-setup`, когда `target_cli` содержит `generic`. Общие правила проверки путей, повторного развертывания, очистки, шаблонов и отчёта приведены в основном `SKILL.md`.

## 部署清单 — Файлы для развертывания

| Source path | Target path | Owner class | Merge mode | Validation check |
|-------------|-------------|-------------|------------|------------------|
| `skills/story-setup/references/generic/AGENTS.md.tmpl` | `AGENTS.md` | user+managed | managed block merge | Присутствует таблица выбора навыков |
| repository `skills/{story*}/` | `skills/{story*}/` | story-setup managed | replace known skill dirs only | Доступны все 13 файлов `SKILL.md` |
| repository `skills/story-setup/references/agent-references/` | Копируется вместе с каталогом `story-setup` | story-setup managed | no-op | Все ссылки разрешаются |

## Порядок действий

Профиль устанавливает инструкции проекта и его локальный комплект `skills/`. Проверки выполняются по инструкциям навыка. Для задач специализированных агентов используется предусмотренный режим самостоятельной работы.

1. Скопируйте 13 каталогов `skills/story*` из текущего пакета целиком, включая справочные файлы и скрипты. Для существующих управляемых каталогов используйте обычные проверки путей и замену по `story-setup`. Ссылки проекта используют префикс `skills/`.
2. Объедините `skills/story-setup/references/generic/AGENTS.md.tmpl` с проектным `AGENTS.md` по общим правилам `story-setup` с параметром `--host generic`.
3. Запишите в `.story-deployed` значение `generic` или список хостов в поле `target_cli`. Для `generic` укажите `references_dir: skills/story-setup/references/agent-references`.
4. В отчёте укажите, что проверки выполняются по инструкциям навыков. Для OpenClaude оставьте уже установленный комплект команд в `.openclaude/skills/` и проверяйте его через `openclaude skills list`.

## 验证 — Проверка

- В `AGENTS.md` присутствует таблица выбора навыков.
- В `skills/` проекта доступны все 13 каталогов с читаемыми файлами `SKILL.md`.
- Структура `skills/story-setup/references/agent-references/` совпадает с исходным комплектом.

## 安装报告必须提示 — Отчёт об установке

Укажите, что вместо специализированных агентов и хуков этот профиль использует самостоятельную работу по инструкциям навыков.
