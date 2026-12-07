# OpenCode развертывание

`target_cli` содержит `opencode`, этот документ прочитан в полном объеме и выполнен в порядке SKILL.md Фаза 2.Проверка пути, обратный запуск, остаточный клиренс, маркер развертывания, шаблонный заполнитель, консолидация команд проекта и отчетность следуют публичным правилам SKILL.md.

## Предварительное развертывание (прецеденты для любого внедрения OpenCode в таблице ниже)

只适配 OpenCode 2.x：1.x 的插件 loader 读不了 `story-hooks.ts`，只记一行日志后照常运行，写正文守卫整场缺席；1.x 也不认 agents 的 `permissions:` 规则，只读 agent（`consistency-checker`、`story-explorer`）会拿到写文件与 shell 权限。版本门 fail-closed。

1. Запустите `opencode --version`, возьмите первый номер версии `主.次.修`:
   - Главная › 2 › Продолжение
   - Главная версия < 2?? Stop OpenCode Deployment (Другая цель, как обычно) и информировать пользователей об обновлении до 2.x (первый `npm rm -g opencode-ai`, затем `npm i -g @opencode/cli`) и повторном запуске story-setup после установки
   - Также остановите развертывание OpenCode, пожалуйста, запустите `opencode --version` на своем собственном терминале: Пользователь подтверждает отображение 2.x в диалоге; да, 1.x нажмите предыдущий.
   - 停止 OpenCode 部署时：target 只有 opencode 则不写、不更新 `.story-deployed`（已有的原样保留，不抬 `agents_version`），也不写任何 OpenCode 文件；多 target 时其它端照常部署，写入的 `target_cli` 不含 opencode；安装报告「现在可以做什么」只写装上的端，「你还需要做的事」里用白话说 OpenCode 这次没装上及原因（如版本太旧），升级后重新部署时选把它加回来
2. 插件由 OpenCode 自动发现 `.opencode/plugins/*.ts` 加载，不写 `opencode.json`。项目根已有 `opencode.json` / `opencode.jsonc` 时，从其 `plugin`、`plugins` 数组删掉指向 `.opencode/plugins/story-hooks.ts` 的项（旧版部署留下；2.x 丢弃单文件路径并告警），数组删空就删掉该键，其余内容原样保留。

## Список развертывания (механический обнаруживаемый)

| Source path | Target path | Owner class | Merge mode | Validation check |
|-------------|-------------|-------------|------------|------------------|
| `skills/story-setup/references/opencode/AGENTS.md.tmpl` | `AGENTS.md` | user+managed | managed block merge | contains story skill routing sections |
| `skills/story-setup/scripts/generate-opencode-assets.mjs` + `references/templates/agents/` | `.opencode/agents/` & `.opencode/commands/` | story-setup managed | generate then replace | 7 внешних файлов + 14 общих файлов (замените перед нажатием ниже, чтобы «сохранить существующую конфигурацию модели» для кэширования существующих `model:` и избежать подавляющих моделей, поставляемых пользователями) |
| `skills/story-setup/references/opencode/plugin.ts` | `.opencode/plugins/story-hooks.ts` | story-setup managed | replace | TypeScript plugin file exists |
| `skills/story-setup/references/templates/hooks/story_hook_core.js` | `.opencode/plugins/lib/story_hook_core.js` | story-setup managed | replace | Node syntax valid；共享真源；被 story-hooks.ts import |
| repository `skills/story-setup/references/agent-references/` | `skills/story-setup/references/agent-references/` | story-setup managed | replace | every reference resolves |
| `skills/story-setup/references/opencode/pre-commit.sh` | `.git/hooks/pre-commit` | user+managed | append or create | Файл существует и доступен; с блоками маркеров, заменяющими блоки, без которых обнаруживается вставка позиции выхода 0 |

## Шаги развертывания

1. **Кэшировать существующую конфигурацию модели**: Сохранить существующие конфигурации модели в разделе «Содержать агент» перед заменой шага 2.
2. Выполните `node "{story-setup skill目录}/scripts/generate-opencode-assets.mjs" --opencode-dir "{项目}/.opencode"`, генерируя 7 `.opencode/agents/*.md` и 14 `.opencode/commands/*.md` из `references/templates/agents/`.
3. Копируйте `references/opencode/plugin.ts` в `.opencode/plugins/story-hooks.ts`, `references/templates/hooks/story_hook_core.js` в `.opencode/plugins/lib/story_hook_core.js`, `references/opencode/pre-commit.sh` для объединения `.git/hooks/pre-commit` по строкам списка.
4. 按 SKILL.md 先清理 `skills/story-setup/references/agent-references/` 内源端已退役的旧文件（`status: safe` 时），再复制当前 agent references。OpenCode 只使用当前规范前缀 `skills/`，不在运行时遍历历史备选路径。
5. 将 `references/opencode/AGENTS.md.tmpl` 按 SKILL.md「项目指令合并」写入根 `AGENTS.md`（`--host opencode`）。
6. Выполните оставшиеся шаги по настройке модели агента.
7. `references_dir` для `.story-deployed`, пишущий `skills/story-setup/references/agent-references` (взаимно пишется с другими запятыми).

## Настройка модели агента

> Субагенты наследуют основную модель, когда `model:` не указан, а недорогие помощники также исчерпывают основной размер модели; нажмите 4 步保留/配置各档模型 ниже.

1. **先缓存已有模型配置（必须在 `.opencode/agents/` replace 前）**：扫描现有 `.opencode/agents/*.md`，记录每个 agent 当前顶层 `model:`。后续拉取失败、超时或用户选「保留现有模型」时用此缓存回填；若 replace 已先发生致缓存为空，按全新部署处理并在报告注明「未能保留上次模型配置」。
2. **获取并分级可用模型（60s 超时，超时重试一次）**：优先在项目根执行 `opencode api model.list -H "x-opencode-directory:<项目根绝对路径>"`（取 `data[]` 的 `providerID/id`、`cost[]`、`limit.context`），不可用时回退 `opencode models`（每行 `provider/model`）。仍失败则用第 1 步缓存回填 `model:`、跳过交互并在报告给手动指引。
   - ** Приоритет по стоимости**: в качестве кандидата не фигурирует `cost[]` 时按单价从低到高分低/中/高三档 (бесплатная модель `cost=0` на низком уровне без учета маркетинговых терминов, таких как `ultra-free`) и не включена статья расходов.
   - ** Возврат к ключевому слову ** (репортер `分级依据：关键词（heuristic）`): точное соответствие `-`, `.`, `_` после получения ID `/` (без чувствительного к делу, многократного снимка верхнего уровня, приоритет одного файла anthropic/openai/google/deepseek, непревзойденный элемент в качестве дополнительной рекомендации):
     - 低端（`haiku`/`flash`/`mini`/`nano`/`lite`）→ `chapter-extractor`、`consistency-checker`、`story-explorer`
     - Центр (`sonnet`/`plus`) `story-researcher`, `character-designer`
     - Высокое качество (`opus`/`pro`/`ultra`/`max`) `story-architect`, `narrative-writer`
3. ** Класс за классом (low-end ?? Centre ?? High-end)**: каждый уровень подтверждается интерактивно доступным методом вопроса хоста, независимо от того, является ли кандидат 0 (не более 5 кандидатов, не более предельной точки дается для пользовательского ввода; в вопросе используются только символы, понятные человеку, имя внутреннего агента не допускается):
   - Низкий конец: «Ассистент по бросковой обработке, искатель данных и корректор делают проверку и проверку, и какую модель они выбирают? Дешевая достаточно». (0) Кандидаты будут использовать основную модель, которая является дорогостоящей.
   - 中端：「人物设计师和资料研究员整理设定与资料，给它们选哪个模型？」（0 候选提示可用主模型或自定义/从未分级项选）
   - 高端：「写正文的写手和排大纲、统筹全书的总指挥直接决定正文质量，给它们选哪个模型？」（写手缓存落在低/中档时提醒换高端；0 候选提示将用主模型）
   - Каждый уровень опций: Кандидаты `provider/model-id`, `自定义输入` (одна строка неконтролируемых символов, соответствующих `^[A-Za-z0-9._-]+/[A-Za-z0-9._:+-]+$`; высококлассные советы не используют низкоклассные модели), `保留现有模型` (только отображает непустую кэш-память, записывает исходное значение), `跳过，用主模型` (безлицевой клиренс, не пишет `model:`).
4. **写入 `model:` 字段**：在对应 `.opencode/agents/*.md` frontmatter 闭合 `---` 前以**零缩进顶层字段**插入或替换 `model: provider/model-id`（禁插进 `permissions:` 缩进块内；含 YAML 特殊字符加引号）。未走到交互的失败等级用缓存回填；若回填的写手模型属低/中档，在「你还需要做的事」提醒换高端模型。

## аутентификация

- Проверяет наличие 7 файлов определения по `.opencode/agents/` и frontmatter содержит список правил `mode: subagent` и `permissions`
- Проверить наличие `.opencode/plugins/story-hooks.ts`
- 检查 `.opencode/plugins/lib/story_hook_core.js` 存在且 `node --check` 通过（story-hooks.ts import 之，来自唯一共享真源 `templates/hooks/story_hook_core.js`；置于 `lib/` 子目录以避开 OpenCode 对 `.opencode/plugins/*.js` 的插件自动发现，`lib/` 里不得放 `index.*` / `server.*`）
- Проверка наличия 14 файлов в `.opencode/commands/`
- Проверка `skills/story-setup/references/agent-references/` с помощью каталога источников относительного пути, содержащего подкаталоги
- `opencode.json` / `opencode.jsonc` (если есть) `plugin`, `plugins` больше не содержит элементов, указывающих на story-hooks.ts
- `opencode` 可用时在项目根执行 `opencode api plugin.list -H "x-opencode-directory:<项目根绝对路径>"`，确认 `id` 为 `oh-story.story-hooks` 的条目 `state.status` 为 `active`（首次请求可能返回空列表，隔几秒重试）
- Проверка `.git/hooks/pre-commit` на наличие и право исполнения (проверка разрешений на исполнение Windows Skip)
- Проверьте `.opencode/agents/` для регентского файлового интерфейса, который будет разбираться YAML, `model:` (если настроен) является действительной массой топ-масштаба вместо простой подстроки GREEP для `model:`

## Отчет об установке должен быть спровоцирован

- Сеанс OpenCode начинается после развертывания, чтобы дать эффект агентам, командам и плагинам.
- Когда была реализована модель Configure Agen, конфигурационное резюме модели было выпущено в формате «Short-in Detail» (с префиксом в виде названия роли, внутреннего имени в скобках):
  ```
  Agent 模型配置：
    总指挥（story-architect）         → <高端模型>（provider/model-id）
    写手（narrative-writer）          → <高端模型>（provider/model-id）
    人物设计师（character-designer）  → <中端模型>（provider/model-id）
    资料研究员（story-researcher）    → <中端模型>（provider/model-id）
    拆书助手（chapter-extractor）     → <低端模型>（provider/model-id）
    校对员（consistency-checker）     → <低端模型>（provider/model-id）
    资料检索员（story-explorer）      → <低端模型>（provider/model-id）
  ```
- Когда автообнаружение не удалось (не читая модельный список), он был написан белым цветом в «Что вам все еще нужно сделать»:
  <!-- author-report -->
  ```md
  这次没能读到可用模型列表。已配过的助手沿用原模型，未配过的先用主模型，花费可能偏高。想省钱就告诉我一个便宜的模型名，我帮它们换上；写手和总指挥建议用你最好的模型。
  ```
  「部署明细」只留一行：模型写在 `.opencode/agents/{agent名}.md` frontmatter 的 `model:`，可用模型见 `opencode models`，定价见 https://models.dev/。
