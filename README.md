# Скиллы Михаила

В коллекции 18 скиллов из статьи «Как я использую скиллы в дизайне» и «Голос Аксинтеха». Здесь хранятся мои рабочие версии. У сторонних скиллов свои авторы и лицензии. Установка не подключает внешние сервисы и подписки.

## Установка

Для доступа нужен аккаунт GitHub с правом чтения этого приватного репозитория. Проверьте вход командой `gh auth status`. Откройте терминал в папке проекта и выберите нужный скилл.

```sh
npx skills@latest add mishakaryuk-eng/my-skills --skill axintech-voice
```

Команда ниже показывает весь список без установки.

```sh
npx skills@latest add mishakaryuk-eng/my-skills --list
```

Для установки всех 19 скиллов в текущий проект для Codex используйте команду ниже. Перед установкой проверьте, нет ли в проекте одноимённых скиллов со своими правками.

```sh
npx skills@latest add mishakaryuk-eng/my-skills --skill '*' --agent codex
```

## Команды по отдельности

- [ui-design](skills/ui-design/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill ui-design`
- [design-taste-frontend](skills/design-taste-frontend/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill design-taste-frontend`
- [appllama-app-design-skill](skills/appllama-app-design-skill/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill appllama-app-design-skill`
- [thinkui](skills/thinkui/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill thinkui`
- [ui-radar](skills/ui-radar/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill ui-radar`
- [web-design-guidelines](skills/web-design-guidelines/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill web-design-guidelines`
- [anti-ui-slop](skills/anti-ui-slop/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill anti-ui-slop`
- [image-to-ui](skills/image-to-ui/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill image-to-ui`
- [uizze-ui](skills/uizze-ui/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill uizze-ui`
- [animate-expo](skills/animate-expo/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill animate-expo`
- [emil-design-eng](skills/emil-design-eng/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill emil-design-eng`
- [better-accessibility](skills/better-accessibility/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill better-accessibility`
- [product-research](skills/product-research/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill product-research`
- [simple-research](skills/simple-research/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill simple-research`
- [design-consistency](skills/design-consistency/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill design-consistency`
- [design-restraint](skills/design-restraint/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill design-restraint`
- [spacing-hierarchy](skills/spacing-hierarchy/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill spacing-hierarchy`
- [visual-acceptance](skills/visual-acceptance/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill visual-acceptance`
- [axintech-voice](skills/axintech-voice/SKILL.md) · `npx skills@latest add mishakaryuk-eng/my-skills --skill axintech-voice`

## Что входит в копию

У axintech-voice есть правила, примеры и описание для Codex. В product-research исключены заметки конкретного проекта. В appllama-app-design-skill описание в YAML взято в кавычки для совместимости с установщиком. Остальные файлы взяты из локальных папок скиллов. Изменения в них не синхронизируются с репозиторием автоматически.
