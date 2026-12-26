# Integration notes

[Русский](../README.ru.md) · [English](../README.md) · [OpenAPI 3.1](../soxy_store/openapi.yaml)

```mermaid
sequenceDiagram
    participant UI as Buyer
    participant App as Merchant backend
    participant API as Store API
    participant Pay as Merchant wallet / checkout
    participant W as Store worker
    participant PS as Proxy Soxy
    App->>API: Open a buyer session
    App-->>UI: Short-lived URL
    UI->>API: Create order with a unique request key
    API->>PS: Get quote and balance
    API-->>UI: Final amount and expiry
    UI->>App: Request checkout
    App->>API: Read buyer's order
    App->>Pay: Debit once or issue invoice
    Pay-->>App: Verified payment
    App->>API: Record stable receipt
    W->>PS: Confirm with the original idempotency key
    PS-->>W: Completed or awaiting reconciliation
    UI->>API: Poll order and fetch issued credentials
```

## HTTP

All requests use `Authorization: Bearer …`. The merchant secret authorizes the whole store. A buyer session can only read that buyer's data and request quotes. Send JSON objects for POST. Time values are Unix seconds. Money is integer RUB kopecks.

| Path under /v1 | Caller | Purpose |
| --- | --- | --- |
| GET /account | merchant | RUB balance and worker availability |
| POST /sessions | merchant | Create a buyer session |
| GET /session | buyer | Read public store title and session settings |
| GET /catalog | both | Retail unit prices before UDP |
| POST /orders | both | Obtain a live total, with an Idempotency-Key UUID |
| GET /orders | both | Newest first, 50 per page. Use state, buyer_id and after where authorized |
| GET /orders/{id} | both | Order status and issued asset IDs |
| POST /orders/{id}/checkout | merchant | Bind one trusted HTTPS payment link |
| POST /orders/{id}/settle | merchant | Record one verified retail payment and queue fulfilment |
| POST /orders/{id}/recover | merchant | Attempt recovery of the original operation |
| POST /orders/{id}/cancel | merchant | Close an unpaid order after ruling out payment |
| GET /proxies | both | Active credentials scoped to a single buyer |

For merchant calls, pass buyer_id in the POST body or GET query for buyer-specific operations. For buyer calls omit it. The widget and API share an origin. The public schema is served at `/openapi.yaml`.

Before enabling transactions, check expiry and refusal paths with your provider. Keep a single authoritative payment ledger and a durable notification queue. Slash-separated provider names and transaction IDs should be normalized into stable unique references. Never accept browser-supplied payment evidence. Keep one account and one worker environment per store. The API token can request real wholesale purchases. Rotate it on exposure. Do not mix public widget sessions with your merchant token.

## Run tests

Use a fresh virtual environment. Tests use synthetic data and loopback HTTP. They do not require access to a real wallet.

```bash
python -m pip install '.[server,telegram]' playwright openapi-spec-validator
python -m playwright install --with-deps chromium webkit
python -m unittest discover -s tests -p 'test_*.py'
python tests/browser_widget.py
PW_BROWSER=webkit python tests/browser_widget.py
openapi-spec-validator soxy_store/openapi.yaml
```

## Подключение на практике

Покупатель передаёт запрос на оплату. Бэкенд магазина проверяет его авторизацию и заново получает заказ. После подтверждения реальной проводки бэкенд вызывает `settle`. Пользователь не может назначить цену, установить статус оплаты или получить чужие доступы. Все ответы покупателю формируйте без полей продавца. Не возвращайте браузеру содержимое серверного ответа SDK целиком.

При смене версии отключите создание новых счетов в своём приложении, дождитесь результата открытых оплат и сохраните очередь. Не удаляйте локальную базу. При потере ответа до получения номера заказа повторите запрос с тем же UUID. При потере ответа на подтверждение платежа передайте тот же номер проводки. Никогда не используйте возвращённый баланс как доказательство оплаты.
