<!-- GEN-REPO-SHOWCASE -->
<p align="center"><img src=".github/gen-cover.svg" alt="Genopoisk Media — project cover" width="100%"></p>

# Genopoisk Media

[Русский](#русский) · [English](#english) · [Releases](https://github.com/Genocide12/genopoisk-media/releases) · [Issues](https://github.com/Genocide12/genopoisk-media/issues) · [GEN Projects](https://genocide12.github.io/)

## Русский

Отдельный Node.js-сервис передачи медиапотоков для Genopoisk. Развёртывается независимо; рабочие инструкции и ограничения приведены ниже.

> Исторический репозиторий семейства: [Filmotiv](https://github.com/Genocide12/Filmotiv). Для новых изменений используйте основной проект. Существующее развёртывание сохранено до проверки миграции.

[Инструкции и запуск](.github/GEN-GUIDE.md)

## English

Standalone Node.js media streaming service for Genopoisk. Independently deployed; see the original deployment instructions and limitations below.

> Historical family repository: [Filmotiv](https://github.com/Genocide12/Filmotiv). Use the canonical project for new work. Existing deployment is retained pending migration checks.

[Setup and release notes](.github/GEN-GUIDE.md)

<!-- /GEN-REPO-SHOWCASE -->

<!-- GEN-CATALOG-OVERVIEW -->
## О проекте / About

**RU.** Отдельный Node.js-сервис передачи медиапотоков для Genopoisk. Развёртывается независимо; рабочие инструкции и ограничения приведены ниже.

**EN.** Standalone Node.js media streaming service for Genopoisk. Independently deployed; see the original deployment instructions and limitations below.

[Каталог / Portfolio](https://genocide12.github.io/) · [GitHub](https://github.com/Genocide12/genopoisk-media)

<!-- /GEN-CATALOG-OVERVIEW -->

# genopoisk-media — видео-прокси Genopoisk для Render

Выносит стриминговый прокси `/api/media` с Vercel (лимит Fast Origin Transfer
10 ГБ/мес, проект ставится на паузу при 100%) на Render free: **100 ГБ/мес
исходящего трафика, без карты, без телефона**.

Внутри — байт-в-байт копия продового хендлера `api/media/[...url].mjs`
(менять ничего не нужно) + тонкая обёртка `node:http` с диагностикой.

## Развернуть (≈2 минуты, с телефона)

1. Зайти на **dashboard.render.com** (вы уже зарегистрированы).
2. Кнопка **New +** (сверху справа) → **Web Service**.
3. Внизу страницы выбрать вкладку **Public Git repository** (не подключать
   GitHub-аккаунт, просто вставить ссылку):
   ```
   https://github.com/Genocide12/genopoisk-media
   ```
4. Заполнить форму:
   - **Name**: `genopoisk-media`
   - **Region**: `Frankfurt (EU Central)` — ближайший к РФ
   - **Branch**: `main` (по умолчанию)
   - **Build Command**: оставить `npm install` (зависимостей нет — мгновенно)
   - **Start Command**: `node media-server.mjs`
   - **Instance Type**: **Free**
   - Переменные окружения НЕ нужны (никаких секретов).
5. Нажать **Deploy Web Service** — сборка ~1 минута.
6. Когда статус станет **Live** — сверху появится адрес вида
   `https://genopoisk-media-xxxx.onrender.com`.
   **Прислать этот адрес** — дальше всё автоматически: решающий тест egress,
   переключение прода, keep-alive и мониторинг.

## Почему решающий тест нужен

ВидеCDN отдаёт сегменты не всем IP (замер 25.09.2026: AWS us-east-1 → 200,
Vercel edge → 410, домашние РФ → 410). Render работает на AWS, но регион
может попасть в блэклист. Тест занимает 1 минуту и делается без вас.

Если тест скажет `BLOCKED`:
- **Settings → Delete service** и создать заново теми же шагами, но с
  регионом **Ohio (US East)**, затем `Oregon`, затем `Singapore`.
- Каждый вариант проверяется за минуту. Если не подошёл ни один — в Render
  нужного региона нет, вернёмся к альтернативам (пакет переносится куда
  угодно, это 2 файла).

## Что уже встроено

| Файл | Назначение |
|---|---|
| `media-handler.mjs` | копия продового прокси (не изменять) |
| `media-server.mjs` | обёртка: `/api/media/…`, `/health`, `/egress/status`, `/egress/test?url=` |
| `.github/workflows/keepalive.yml` | пинг каждые 10 мин (публичный репо = бесплатные минуты Actions) — free-сервис Render не засыпает |

## Эндпоинты после деплоя

- `GET /health` → `{"ok":true,...}` — живость + keep-alive
- `GET /egress/status` — отвечает ли CDN этому egress вообще (410 на корне — норма)
- `GET /egress/test?url=<сегмент>` — вердикт по живому сегменту
  (URL сегмента берётся из devtools плеера; tokens одноразовые)
- `GET /api/media/<enc>` — сам прокси, та же схема URL, что на Vercel

## Лимиты Render free (учтено)

- 100 ГБ/мес трафика — текущее потребление ~0.6 ГБ/сутки (≈18 ГБ/мес), запас 5×
- 512 МБ RAM — прокси стримит без буферизации, хватает
- засыпание через 15 мин простоя — закрыто пингом каждые 10 мин
