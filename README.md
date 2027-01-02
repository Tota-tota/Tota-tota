# Привет, я Tota

Разрабатываю приложения на Python. Больше всего интересуюсь бэкендом, интеграциями с API и автоматизацией тестов.

**Стек** — Python, Django, Django REST Framework, PostgreSQL, Redis, SQLite, JavaScript, Docker Compose и GitHub Actions.

## Главный проект · KnewIT

Учебная платформа на Django. Реализовал роли и доступ к группам, курсы, уроки и сдачу заданий. Интегрировал онлайн-аудиторию на LiveKit с записью занятий и синхронизацией заметок.

**Демо «урок → сдача → проверка».** Ученик открывает материал урока и сдаёт работу. Преподаватель принимает её с комментарием, а ученик видит результат в кабинете. Сценарий можно повторить на демобазе.

[Репозиторий KnewIT](https://github.com/Tota-tota/knewit-project) · [Релиз v0.1.0 и запуск демо](https://github.com/Tota-tota/knewit-project/releases/tag/v0.1.0)

## RelayDesk · повторная доставка вебхуков

Сервис на FastAPI и PostgreSQL хранит события и отслеживает попытки отдельно для каждого получателя. В демо склад отвечает `HTTP 503`, а CRM получает свою копию события. После восстановления склада сервис автоматически повторяет отправку, и в таймлайне той же доставки появляется `HTTP 200`.

[Видео демо (.webm)](https://github.com/Tota-tota/relaydesk/releases/download/v0.3.1/relaydesk-demo.webm) · [Репозиторий и локальный запуск](https://github.com/Tota-tota/relaydesk)

## BuildScope · почему цель пересобралась

CLI для инкрементальных сборок. В примере ниже я сначала собрал `bundle`, затем изменил `examples/prices.txt`. Команда `explain` показывает, что `catalog` остался в кэше, `prices` нужно пересобрать из-за изменения входного файла, а `bundle` зависит от `prices`.

```text
> python -m buildscope -f examples/buildscope.toml explain bundle
[HIT] catalog
[RUN] prices: input changed: prices.txt
[RUN] bundle: dependency scheduled: prices

> python -m buildscope -f examples/buildscope.toml run bundle -j 2
[HIT] catalog
[RUN] prices: input changed: prices.txt
[RUN] bundle: input changed: out/prices.txt; dependency changed: prices
2 executed, 1 cached, 0 restored, 0 failed, 0 blocked
```

[Репозиторий BuildScope](https://github.com/Tota-tota/buildscope) · [Конфигурация примера](https://github.com/Tota-tota/buildscope/blob/d99146a/examples/buildscope.toml)

## Ещё проекты

- [DevChat](https://github.com/Tota-tota/DevChat) — локальный ИИ-чат для Windows с выбором модели, историей в SQLite и управлением отправкой контекста.
  В [v1.3.3](https://github.com/Tota-tota/DevChat/releases/tag/v1.3.3) DevChat повторно проверяет разрешения перед веб-запросами и читает явно вставленную HTTPS-ссылку в вопросе о свежих данных даже при выключенном автопоиске.
- [CodeSentinel](https://github.com/Tota-tota/CodeSentinel) — CLI для статического анализа и ревью изменений Git.
