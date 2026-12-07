# Развертывание Reasonix

<!-- `target_cli` 含 `reasonix` -->
`target_cli` содержит `reasonix`, этот документ прочитан в полном объеме и выполнен в порядке SKILL.md Фаза 2.Проверка пути, обратный запуск, остаточный клиренс, маркер развертывания, шаблонный заполнитель, консолидация команд проекта и отчетность следуют публичным правилам SKILL.md.

## 部署清单 — Файлы для развертывания

| Source path | Target path | Owner class | Merge mode | Validation check |
|-------------|-------------|-------------|------------|------------------|
| `skills/story-setup/references/reasonix/AGENTS.md.tmpl` | `AGENTS.md` | user+managed | managed block merge | contains Reasonix story skill routing sections and solo/direct fallback |
| repository `skills/{browser-cdp,story*}/` | `skills/{browser-cdp,story*}/` | story-setup managed for known skill names | replace known skill dirs only | 14 `SKILL.md` files exist; OpenClaw-compatible frontmatter |
| repository `skills/story-setup/references/agent-references/` | Следуйте за всей предыдущей линией Skill Copy Down, этой линией no-op. | story-setup managed | Не копируйте в одиночку | every reference resolves |

## Reasonix skills-only алгоритм развертывания

Развертывание проекта Reasonix (DeepSeek-Reasonix CLI) включает в себя только навыки и `AGENTS.md`, и не развертывает hooks/custom az муравьев (root `reasonix-plugin.json` Manifest v2: `apiVersion: "reasonix.io/plugin/v2"`; крюки и субагенты остаются позади для последующих этапов).

1. 复制仓库当前 `skills/` 下所有含 `SKILL.md` 的 story skill 目录（14 个：`browser-cdp` 与 `story*`）到目标项目 `skills/{skill-name}/`；仅替换这些 story-setup 管理的已知 skill 目录（`status: safe` 时按 SKILL.md 先清理各已知目录内源端已删除的旧文件），保留用户其他目录。项目副本是整份 skill 拷贝，agent references 只使用当前规范前缀 `skills/`。
2. `.agents/skills` 接入：若 `target_cli` 同时含 `antigravity`（或 `.agents/skills` 已是由 Antigravity 维护的真实目录），**跳过创建 symlink**——Antigravity 物化的真实目录会被 Reasonix 原生扫描识别，禁止改回 symlink 破坏 Antigravity。其余 POSIX 场景在项目根创建 `.agents/skills → ../skills` 相对 symlink；若已是指向 `skills/` 的 symlink 则保留，若被其他普通目录占用则不覆盖并在安装报告提示。Windows 未启用 symlink 时跳过，改用安装源仓库根的 `reasonix-plugin.json` 执行 `reasonix plugin install`。
3. 用 `skills/story-setup/references/reasonix/AGENTS.md.tmpl` 按 SKILL.md「项目指令合并」写入项目 `AGENTS.md`（`--host reasonix`）。
4. `target_cli` для `.story-deployed` пишет `reasonix` или многоцелевую комбинацию; `references_dir` против Reasonix пишет `skills/story-setup/references/agent-references`.
5. Подсказка к отчету об установке приведена ниже: «Доклад о применении должен быть спровоцирован».

## 验证 — Проверка

- 检查 `AGENTS.md` 含 Reasonix story skill routing sections 与 solo/direct fallback 说明
- Проверьте 14 каталог памяти хранилища под `skills/` и читаемый на `SKILL.md`
- Проверьте элемент `.agents/skills` как симлинк, указывающий на `skills/`, или (при сосуществовании с Antigravity) как истинный каталог, содержащий 14 действительных навыков; Windows не создает симлинк, чтобы подтвердить, что `reasonix plugin install` может быть выполнен из репозитория источника установки с использованием его корня `reasonix-plugin.json`
- Проверка `skills/story-setup/references/agent-references/` с помощью каталога источников относительного пути, содержащего подкаталоги

## 安装报告必须提示 — Отчёт об установке

Reasonix 当前是 skills-only；未部署 Reasonix hooks/custom agents，写正文前大纲守卫、commit 提醒、session/compact 自动注入只作为 skill 内软约束，涉及专业 Agent 的 Skill 走 solo/direct fallback；可用 `reasonix doctor capabilities` 校验 skill 发现，部署后如未显示新 skills，新开 Reasonix session 或从安装源仓库根的 `reasonix-plugin.json` 走原生 plugin 安装。
