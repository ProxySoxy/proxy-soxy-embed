# Proxy Soxy Embed переехал

[English](README.md) · **[Proxy Soxy Reseller](https://github.com/ProxySoxy/proxy-soxy-store/blob/main/README.ru.md)** · [Скачать Embed](https://github.com/ProxySoxy/proxy-soxy-store/releases/latest/download/embed.zip) · [Инструкция перехода](https://github.com/ProxySoxy/proxy-soxy-store/blob/main/docs/MIGRATION.ru.md)

С версии 2.0.0 [виджет](https://github.com/ProxySoxy/proxy-soxy-store/blob/main/docs/EMBED.ru.md), [REST API и Python SDK](https://github.com/ProxySoxy/proxy-soxy-store/blob/main/docs/API.ru.md) развиваются в одном проекте **proxy-soxy-store**. Все обновления и исправления выходят там. Ваши авторизация, касса, баланс и бот сохраняются. Импорт Python остаётся прежним `soxy_store`.

## Как обновить действующий магазин

1. Прочитайте [инструкцию перехода и отката](https://github.com/ProxySoxy/proxy-soxy-store/blob/main/docs/MIGRATION.ru.md). Приостановите приём платежей, сверьте незавершённые операции. Остановите прежний API и обработчик очереди, сделайте защищённую резервную копию базы SQLite и настроек.
2. Распакуйте новый архив Embed отдельно. Сохраните тот же абсолютный путь `SOXY_DATABASE`, ключи, идентификаторы покупателей и платежей. В новом виртуальном окружении выполните `python -m pip install '.[server]'`. Если пользуетесь ссылками для покупателей, оставьте виджет включённым.
3. Выполните `soxy-store check`. Запустите отдельно `soxy-store worker` и `soxy-store serve`. Перед возобновлением продаж проверьте готовность обработчика и ранее оформленный заказ. Сохраните прежнее окружение для отката.

Для пользователей первой версии здесь остаются [прежняя инструкция](https://github.com/ProxySoxy/proxy-soxy-embed/blob/v1.0.0/README.ru.md), [архивы релизов](https://github.com/ProxySoxy/proxy-soxy-embed/releases) и история исходников.
