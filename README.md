# go-agent-coding-rules

Правила для агентов, которые проектируют и ревьюят бэкенд-сервисы на Go. Правила оформлены как [Agent Skills](https://agentskills.io): каталог со `SKILL.md` и справочными файлами. Такой формат понимают Claude Code и opencode.

| Скилл | Что делает |
|---|---|
| [`service-design`](skills/service-design/SKILL.md) | Правила устройства сервиса: модульный монолит, DDD, Clean Architecture, gRPC с HTTP-шлюзом. Модули, слои, домен, хранилище, конкурентность, ошибки, интеграции, безопасность, наблюдаемость. |

Агент получает только `description` скилла. Когда задача совпадает с описанием, он читает `SKILL.md`, а по таблице в нём — только нужные файлы из `references/`. Весь свод в постоянный контекст не попадает.

## Структура

```text
.claude-plugin/
  marketplace.json        каталог плагинов Claude Code
  plugin.json             манифест плагина
skills/
  service-design/
    SKILL.md              порядок работы и таблица файлов
    references/NN-*.md    правила, один файл на раздел
```

## Подключение

Репозиторий приватный. Для доступа нужен SSH-ключ с доступом к нему: ключ загружен в `ssh-agent`, `github.com` есть в `known_hosts`.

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
