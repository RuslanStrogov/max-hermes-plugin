# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Версии сверены с git-тегами и релизами на GitHub.

## [Unreleased]

### Added
- Standalone-доставка cron-уведомлений: `deliver=max:<chat>` работает из процесса вне Gateway (`standalone_sender_fn` + `MAX_HOME_CHANNEL`, 2026-10-29)
- Нативные стикеры MAX (`send_sticker`: код или URL стикера, один стикер на сообщение, 2026-10-29)
- Безопасный чанкинг длинных сообщений по границам строк вместо молчаливой потери текста (2026-10-29)
- Отправка документов (`send_document`) и изображений по `MEDIA:`-пути
- Social preview карточка репозитория (`banner.png`, 2026-11-26)

## [2.1.2] - 2026-10-27

### Fixed
- CI: разрешение `contents: write` для workflow релизов

## [2.1.1] - 2026-10-27

### Added
- Публикация Docker-образа в `ghcr.io` и Python-пакета (CI)

### Fixed
- Устаревшая копия `max_shared` в `site-packages` ломала меню команд и правку сообщений

## [2.1.0] - 2026-09-21

### Added
- Инлайн-кнопки, меню команд и статусы активности в MAX
- Кликабельные команды-кнопки в ответах агента, вопросы кнопками (`send_clarify`)
- Реакция-отклик на сообщения пользователя и перевод служебных строк gateway на русский

### Fixed
- Слэш-команды не исполнялись, падал «прогресс-пузырь»
- Определение типа чата (`group`/`dialog`) по `chat_type` и `chat_id` — ответ группы больше не уходит в личку

## [2.0.0] - 2026-09-21

### Added
- Переход на Hermes gateway API v2 (`Platform.RELAY`)
- Bot Commands Menu: `/start`, `/help`, `/about` через `PATCH /me/commands`
- Общая библиотека `max_shared` (модели, клиент, конвертер, markdown)
- Документация: API reference, development guide, deployment guide, FAQ, architecture
- CODE_OF_CONDUCT, SECURITY, issue/PR шаблоны, Git Workflow

### Fixed
- `attachments` стал Optional — MAX может не прислать поле
- Смягчён `ROLE_INSTRUCTION`
- `reply_to` в ответах на команды для корректного цитирования

## [1.0.0] - 2026-06-20

### Added
- Первый релиз нативного плагина MAX для Hermes Agent
- Текстовые сообщения, инлайн-клавиатуры, индикатор «Печатает...», отправка изображений
- Белый список пользователей, webhook-приём апдейтов
- CI, требования, базовые тесты
- Пресс-релизы для Telegram, Habr, Reddit/HN
- Баннер, бейджи, подробная инструкция по созданию бота в MAX