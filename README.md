# Proxy Soxy Embed

**English** · [Русский](README.ru.md) · [OpenAPI](soxy_store/openapi.yaml) · [Releases](https://github.com/ProxySoxy/proxy-soxy-embed/releases)

Add proxy sales to an existing bot or website. Keep your login, payments, customer balances and support. Embed the bilingual storefront or build your own UI with the REST API and Python SDK.

<img align="right" src="docs/widget.png" width="285" alt="Mobile storefront showing country, duration, quantity and UDP controls">

| Integration | Starting point |
| --- | --- |
| Website | [Widget and Flask checkout](examples/website.py) |
| Telegram bot | [aiogram 3 router](examples/telegram_bot.py) |
| Customer balance | [Atomic SQLite debit and outbox](examples/wallet.py) |
| Your payment gateway | [Hosted checkout and payment verification](examples/checkout.py) |
| Any language | [OpenAPI 3.1](soxy_store/openapi.yaml) |

Sell static HTTP and SOCKS5 proxies, include UDP at checkout, renew proxies, add or extend UDP, and deliver credentials to the right customer. The live catalog controls availability. Rotating plans require access beyond the standard client key and are excluded.

The MIT-licensed store runs on your server. [Proxy Soxy](https://api.soxydata.com/ru/) provides the inventory. Customers pay your business. Once your server confirms payment, the worker buys the service from your RUB account.

<br clear="all">

## Quick start

1. Use a Russian [Proxy Soxy](https://t.me/ProxySoxyBot) account with a RUB balance. Open **Управление прокси → Помощь → API-ключ → Выпустить ключ**. Save the API key in a secret manager. Enable **Разрешить расходы API…** separately to allow purchases and fund your account. Your bot token stays with your bot.
2. Install on Linux with Python 3.11+ under an unprivileged user. Use one deployment, database, domain and merchant token per store.

```bash
git clone --branch v1.0.0 --depth 1 https://github.com/ProxySoxy/proxy-soxy-embed.git
cd proxy-soxy-embed
python3 -m venv .venv
. .venv/bin/activate
python -m pip install '.[server]'
```

3. Configure both processes using your service manager. Keep secrets out of shell arguments, git and logs.

| Environment variable | Value |
| --- | --- |
| `SOXY_API_KEY` | Owner's Proxy Soxy API key, used by the store service and worker |
| `SOXY_STORE_TOKEN` | Independent random merchant secret shared only with your backend, e.g. generated with `secrets.token_urlsafe(32)` |
| `SOXY_PUBLIC_URL` | HTTPS origin serving the API and widget, e.g. `https://proxy.example.org` |
| `SOXY_DATABASE` | Absolute persistent SQLite path, e.g. `/var/lib/myshop/store.sqlite3` |
| `SOXY_TITLE` | Your store's name |
| `SOXY_EMBED_ORIGINS` | Comma-separated allowed parent origins, e.g. `https://shop.example.org`. Optional for Telegram |
| `SOXY_CHECKOUT_ORIGINS` | Comma-separated HTTPS origins of hosted payment pages. Empty by default |

4. Run `soxy-store check` to validate read access to the profile, catalog and balance. It cannot prove spending permission. Start the following as **two separate supervised processes** with the same configuration.

```bash
soxy-store worker
```
```bash
soxy-store serve --port 8765
```

Reverse proxy your HTTPS origin to `127.0.0.1:8765`. Forward Authorization and Idempotency-Key. Disable caching and logging of headers, query strings and bodies. Restrict merchant routes to your backend where possible. Monitor `shop.account()["worker_ready"]`. Orders stop opening 30 seconds after the last worker heartbeat. Verified payments can still be recorded.

## Connect your application

Install the dependency-free SDK in your application's virtual environment.

```bash
python -m pip install 'git+https://github.com/ProxySoxy/proxy-soxy-embed.git@v1.0.0'
```

```python
import os
from soxy_store import Client

shop = Client(os.environ["SOXY_PUBLIC_URL"], os.environ["SOXY_STORE_TOKEN"], timeout=60)
offers = shop.catalog()["items"]
```

**Website.** Call [attach](examples/website.py) with your Flask application, client, wallet, website origin and store origin. It adds `/store` and `/store/pay`. Use a stable buyer identifier from your authenticated server session. Call `shop.session(buyer_id, origin=website_origin, language="en")` on your backend. Send only the temporary URL to that buyer. Anyone with the URL can view their orders and credentials for 15 minutes. Exclude it from analytics and logs.

```html
<div id="shop"></div>
<script src="https://proxy.example.org/widget/embed.js"></script>
```
```js
const widget = ProxySoxy.mount({
  target: '#shop',
  url: session.url,
  onCheckout({ order_id, amount_minor, currency }) {
    showPaymentDialog(order_id, amount_minor, currency)
  }
})
```

Supply `session` from your server and implement `showPaymentDialog` to request customer consent. Recheck the order and amount on your backend. The widget event only signals checkout intent. Call `widget.destroy()` to remove it.

**Telegram.** Install aiogram 3 and register the [router](examples/telegram_bot.py) with `dp.include_router(router(shop, billing))` before your catch-all handler. Use `/proxy` and `/proxy_pay` in private chats. Keep your existing polling or webhook process. Select payment methods permitted for your product, channel and provider.

**Custom UI.** Persist a UUID before the first order attempt and reuse it on network failure.

```python
order = shop.create_order(buyer_id, idempotency_key=request_uuid, country="RU",
                          days=30, count=1, udp=True)
```

Display the final `amount_minor` in kopecks, `currency` and Unix `expires_at` before payment. For renewal use `kind="renew", proxy_ids=ids, days=30`. For UDP use `kind="udp", proxy_ids=ids` and optionally `udp_mode="extend"` to cover the remaining period. Use IDs from `shop.proxies(buyer_id)`.

## Payments

Lock each order to one payment method in your own database before initiating a debit or invoice. Preserve the customer, order, provider and receipt mapping. Do not switch providers while payment is uncertain.

- **Existing balance.** Check expiry and funds, debit once and persist the payment and outbox entry in one transaction. See [Wallet](examples/wallet.py). Schedule `wallet.flush(shop)` every few seconds and after restarts, and monitor failures. Your system owns users and balance funding.
- **Your gateway.** Implement `Gateway.issue` and `fetch` with your provider's API, and `save_once` and `lookup` with durable invoice bindings. See [hosted checkout](examples/checkout.py). Use a gateway supporting idempotency and invoice expiry. Authenticate each callback, fetch the captured payment server-side and verify the merchant account, invoice, order, amount and currency. A browser redirect cannot prove payment.

Only your trusted backend may submit a verified transaction. This call can spend real money.

```python
result = shop.settle(order_id, buyer_id, reference=receipt_id,
                     amount_minor=paid_minor, currency="RUB")
```

Keep the original reference across retries. The worker performs the purchase. Deliver only after `issued`, matching the order's `proxy_ids` to `shop.proxies(buyer_id)["items"]`. Protect all returned credentials.

- `processing` means the receipt was recorded. Read `shop.order(order_id, buyer_id)`. The worker reuses the same quote and idempotency key or reconciles a known operation.
- `review` needs investigation. A quote expires and does not reserve upstream inventory. Late receipts remain recorded. For `issue="unresolved"`, call `shop.recover(order_id, buyer_id)` after connectivity returns.
- For `declined`, verify the outcome before performing any required refund through your gateway. No order status proves a retail refund. Never charge again or create a replacement purchase while the result is uncertain.
- Monitor `shop.orders(state="review")`, declined orders, long-running operations and delivery failures. Paginate with `next` and `after`. The merchant can inspect `operation_id`, `issue` and `wholesale_minor`.

## Pricing and operations

Set `SOXY_MARKUP_PURCHASE`, `SOXY_MARKUP_RENEW` and `SOXY_MARKUP_UDP` in basis points. Each defaults to 2000 (20%). The purchase rate covers the entire initial bundle including optional UDP. Standalone UDP purchases and extensions use the UDP rate. The total rounds up to the nearest kopeck.

Local wholesale limits default to 100000 kopecks per order (`SOXY_ORDER_LIMIT`), 300000 per buyer per UTC day (`SOXY_BUYER_LIMIT`) and 1000000 per store per UTC day (`SOXY_DAILY_LIMIT`). They account for open invoices, pending commitments and issued orders. Coordinate other uses of the same upstream balance separately.

Use a persistent local volume with service-only permissions. Encrypt backups made through the SQLite backup API. Preserve the database and owner when reissuing a key. Drain payments and back up before updating both processes. Keep the current ledger across rollback and reconcile with both providers before starting from older backups.

[Testing and integration](docs/INTEGRATION.md) · [Proxy Soxy API](https://api.soxydata.com/ru/) · [Standalone Telegram shop](https://github.com/ProxySoxy/proxy-soxy-store)
