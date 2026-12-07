# openhands-skills

Каталог навыков для облачного OpenHands ([app.all-hands.dev](https://app.all-hands.dev)). Три навыка: подключение к общему Chrome на VPS через защищённый вход `127.0.0.1:9226`, публикация карточек сайта чпу-склад.рф в репозитории `robo-sklad/universal-cnc` и передача капчи Александру в VNC.

В репозитории нет секретов, паролей и ссылок на VNC. Ключ Tailscale (`TS_AUTHKEY`) хранится только в Secrets облачного OpenHands и в чат не пишется.

## Состав

```
.plugin/marketplace.json
skills/shared-server-browser/SKILL.md
skills/chpu-sklad-site-github/SKILL.md
skills/captcha-handoff/SKILL.md
README.md
```

Формат каталога — как у официального [OpenHands/extensions](https://github.com/OpenHands/extensions): файл `.plugin/marketplace.json` со списком `plugins`, каждый навык в `skills/<имя>/SKILL.md`.

## Как подключить в OpenHands Cloud

1. Откройте **Settings → Skills**.
2. В блоке **Marketplaces** нажмите **+ Add Repository**.
3. Укажите:
   - **URL:** `https://github.com/robo-sklad/openhands-skills`
   - **Branch:** `main`
   - **Path:** оставьте пустым (каталог лежит в корне репозитория)
4. Сохраните marketplace.
5. Включите переключатель **Auto-Load** у этого marketplace и сохраните ещё раз.
6. Проверяйте в **новом** разговоре: уже открытый чат настройку не подхватит.

Репозиторий публичный. Аккаунт OpenHands должен быть связан с GitHub, чтобы marketplace мог скачивать навыки.

Постоянного поля «всегда загружать этот SKILL.md» в формате навыка нет. Auto-Load добавляет навыки каталога в каждый новый разговор; ключевые слова в `triggers` дополнительно подставляют полный текст, когда в сообщении есть «серверный браузер», Taobao, AliExpress, «капча» и т.п.

## Документация формата

- [Skills Overview](https://docs.openhands.dev/overview/skills)
- [Agent Skills & Context](https://docs.openhands.dev/sdk/guides/skill)
- [Skills and Plugins](https://docs.openhands.dev/enterprise/skills-and-plugins) (регистрация marketplace, Auto-Load, частные репозитории)
