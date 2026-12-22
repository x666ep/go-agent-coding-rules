# go-agent-coding-rules

Правила для агентов, которые проектируют и ревьюят бэкенд-сервисы на Go. Правила оформлены как [Agent Skills](https://agentskills.io): каталог со `SKILL.md` и справочными файлами. Такой формат понимают Claude Code, Codex и opencode.

| Скилл | Что делает |
|---|---|
| [`service-design`](skills/service-design/SKILL.md) | Правила устройства сервиса: модульный монолит, DDD, Clean Architecture, gRPC с HTTP-шлюзом. Модули, слои, домен, хранилище, конкурентность, ошибки, интеграции, безопасность, наблюдаемость. |

Когда агент выбирает скилл, он читает `SKILL.md` и по таблице открывает нужные файлы из `references/`. Весь свод в постоянный контекст не попадает.

## Структура

```text
.claude-plugin/
  marketplace.json        каталог плагинов для Claude Code и Codex CLI
  plugin.json             манифест плагина
skills/
  service-design/
    SKILL.md              порядок работы и таблица файлов
    references/NN-*.md    правила, один файл на раздел
```

## Подключение

Репозиторий публичный. Для установки по HTTPS в Codex CLI авторизация в GitHub не нужна. Для клонирования по SSH настрой ключ GitHub.

### Codex CLI

Codex CLI читает [каталог плагинов](https://developers.openai.com/plugins/build/plugins#how-local-marketplaces-work) из `.claude-plugin/`. Установка проверена на версии `0.179.0`.

```sh
codex plugin marketplace add https://github.com/x666ep/go-agent-coding-rules.git
codex plugin add go-agent-coding-rules@go-agent-coding-rules
codex plugin list --marketplace go-agent-coding-rules
```

В новой сессии открой `/skills` и выбери `go-agent-coding-rules:service-design`. Можно сразу упомянуть скилл в запросе.

```text
$go-agent-coding-rules:service-design Проверь контракт нового метода gRPC.
```

В [Codex CLI с версии 0.176.0](https://learn.chatgpt.com/docs/build-skills#skill-descriptions-in-codex-cli) модель по умолчанию видит имя и путь скилла без описания. Если правила нужно применять при каждом ревью Go-сервиса, укажи это в `AGENTS.md` проекта вместе с полным именем скилла.

Чтобы обновить каталог и установить свежую копию плагина, выполни обе команды.

```sh
codex plugin marketplace upgrade go-agent-coding-rules
codex plugin add go-agent-coding-rules@go-agent-coding-rules
```

Если уже есть клон в `~/src/go-agent-coding-rules`, можно подключить скилл через симлинк. Выбери один способ подключения в Codex, чтобы избежать дублей.

```sh
mkdir -p ~/.agents/skills
ln -s ~/src/go-agent-coding-rules/skills/service-design ~/.agents/skills/service-design
```

Для одного проекта создай ссылку в `.agents/skills/` проекта. Обновляй клон командой `git -C ~/src/go-agent-coding-rules pull --ff-only`.

### Claude Code: плагин

```text
/plugin marketplace add x666ep/go-agent-coding-rules
/plugin install go-agent-coding-rules@go-agent-coding-rules
```

Скилл вызывается сам по описанию или вручную: `/go-agent-coding-rules:service-design`.

Версия в манифесте не задана, поэтому плагин следует за коммитами. Автообновление по умолчанию выключено: включи его в `/plugin` → **Marketplaces** → **Enable auto-update** или обновляй вручную командой `/plugin marketplace update go-agent-coding-rules`.

Без SSH-ключа нужен HTTPS: сохранённый credential (`gh auth login`, затем `gh auth setup-git`) и переменная `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1`. Без переменной установка из `/plugin` и обновления по HTTPS не проходят.

### Claude Code и opencode: один клон

```sh
git clone git@github.com:x666ep/go-agent-coding-rules.git ~/src/go-agent-coding-rules
mkdir -p ~/.claude/skills
ln -s ~/src/go-agent-coding-rules/skills/service-design ~/.claude/skills/service-design
```

Claude Code читает личные скиллы из `~/.claude/skills` (или `$CLAUDE_CONFIG_DIR/skills`, если каталог конфигурации переопределён). opencode тоже читает `~/.claude/skills`, если не задана `OPENCODE_DISABLE_CLAUDE_CODE=1` или `OPENCODE_DISABLE_CLAUDE_CODE_SKILLS=1`. Для одного проекта ссылку кладут в `.claude/skills/` проекта — её тоже видят оба агента. Обновление — `git -C ~/src/go-agent-coding-rules pull`.

В Claude Code выбери один способ: плагин или ссылку. Оба сразу дадут два одинаковых скилла.

### Только opencode

Добавь каталог скиллов в `~/.config/opencode/opencode.json` (путь абсолютный):

```json
{
  "skills": ["/Users/<you>/src/go-agent-coding-rules/skills"]
}
```

Или сделай ссылку в `~/.config/opencode/skills/service-design`.

### Агенты без поддержки скиллов

Добавь строку в `AGENTS.md` проекта:

```markdown
Проектируешь или ревьюишь устройство сервиса — прочитай `<путь к клону>/skills/service-design/SKILL.md` и следуй ему.
```

## Изменение правил

- Правило — императив, после «—» причина. Один смысл — одно место: вместо повтора ставь ссылку на файл раздела, например `[раздел 8.4](08-concurrency.md)`.
- Новый раздел — новый файл в `references/` и строка в таблице `SKILL.md` с колонкой «Когда читать».
- Новый набор правил — новый каталог `skills/<имя>/` со своим `SKILL.md` и строка в таблице выше.
