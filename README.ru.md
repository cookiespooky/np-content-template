# np-content

Шаблон контент-репозитория для статического сайта на GitHub Pages.

## Как это работает

1. Вы редактируете Markdown-файлы в этом репозитории (удобно через Obsidian).
2. Делаете commit + push в `main`.
3. Workflow `trigger-np-deploy.yml` отправляет `repository_dispatch` в ваш сайт-репозиторий.
4. В сайт-репозитории запускается сборка, индексация и деплой на GitHub Pages.

## Что хранить в репозитории

- Только контент (`*.md`) в корне репозитория.
- В шаблон уже включен демо-набор страниц (`home.md`, `search.md`, хабы, статьи).
- Frontmatter должен соответствовать `rules.yaml` вашего сайт-репозитория.

Минимальный пример:

```md
---
type: article
slug: my-note
title: Моя заметка
description: Короткое описание
---

Текст заметки.
```

## Первый запуск

1. Создайте новый репозиторий из шаблона (`Use this template`).
2. В созданном репозитории добавьте variable:
   `NP_SITE_REPO` = `owner/repo` вашего сайт-репозитория.
3. Добавьте secret:
   `NP_DEPLOY_TOKEN` — GitHub token с правом вызывать `repository_dispatch` в сайт-репозитории.
4. Сделайте первый push контента в `main`.

## Obsidian

- Открывайте корень этого репозитория как vault.
- Для one-click сценария используйте Obsidian Git (`Commit-and-sync`).
