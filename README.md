# Сайт-визитка: аварийное вскрытие замков

Статический сайт на Astro для мастера по аварийному вскрытию замков в Снежинске. Основной сценарий — быстрый звонок с мобильного устройства.

## Документация

- `docs/requirements.md` — требования;
- `docs/devplan.md` — план разработки и деплоя;
- `docs/project-state.md` — текущее состояние реализации;
- `AGENTS.md` — правила для ИИ-агентов.

## Технологии

- Astro static output;
- TypeScript;
- Vanilla CSS;
- Sharp/Astro Image для оптимизации изображений;
- GitHub Actions + GitHub Pages.

## Локальный запуск

```bash
npm ci
npm run dev
```

Сайт будет доступен по адресу `http://localhost:4321/`.

## Проверка и сборка

```bash
npm run check
npm run build
npm run preview
```

## Контент

Телефон, ссылки, цены, зона выезда, отзывы и FAQ редактируются в `src/content/site.ts`.

Сейчас в конфигурации используются временные контакты:

- `+7 (123) 456-78-90`;
- `https://t.me/mock_username`.

Перед публикацией их нужно заменить на реальные. Не публикуйте сайт с mock-контактами.

## Переменные окружения

Для production-сборки используются:

- `SITE_URL` — публичный origin сайта, например `https://owner.github.io`;
- `BASE_PATH` — базовый путь, например `/repository/` для project site или `/` для user/organization site;
- `PUBLIC_YM_ID` — необязательный номер счётчика Яндекс.Метрики.

Пример локальной production-сборки для GitHub Pages project site:

```bash
SITE_URL=https://owner.github.io BASE_PATH=/repository/ npm run build
```

## Деплой

Workflow находится в `.github/workflows/deploy.yml`. При push в `master` или `main` он:

1. устанавливает зависимости через `npm ci`;
2. собирает сайт;
3. публикует `dist` в GitHub Pages.

BASE_PATH вычисляется автоматически:

- для репозитория `owner.github.io` используется `/`;
- для обычного project site используется `/<repo-name>/`.

Перед первым деплоем в настройках репозитория нужно выбрать GitHub Actions как источник GitHub Pages.
