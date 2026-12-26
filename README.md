# Proxy Soxy Embed has moved

[Русский](README.ru.md) · **[Proxy Soxy Reseller](https://github.com/ProxySoxy/proxy-soxy-store)** · [Download Embed](https://github.com/ProxySoxy/proxy-soxy-store/releases/latest/download/embed.zip) · [Migration guide](https://github.com/ProxySoxy/proxy-soxy-store/blob/main/docs/MIGRATION.md)

Starting with v2.0.0, the [storefront](https://github.com/ProxySoxy/proxy-soxy-store/blob/main/docs/EMBED.md), [REST API and Python SDK](https://github.com/ProxySoxy/proxy-soxy-store/blob/main/docs/API.md) live in one project. Future releases and fixes go to **proxy-soxy-store**. You can keep your own login, payments, customer balances and bot. The Python import remains `soxy_store`.

## Upgrade an existing store

1. Read the [migration and rollback steps](https://github.com/ProxySoxy/proxy-soxy-store/blob/main/docs/MIGRATION.md). Pause checkout, reconcile pending operations, stop the old API and worker, then back up the SQLite database and configuration securely.
2. Extract the new Embed archive in a separate directory. Keep the existing absolute `SOXY_DATABASE` path, keys, buyer IDs and payment identifiers. Install `python -m pip install '.[server]'` in a new virtual environment. Keep the widget enabled if you use existing buyer links.
3. Run `soxy-store check`. Start `soxy-store worker` and `soxy-store serve` separately. Verify worker health and a known order before resuming checkout. Retain the old environment for rollback.

For existing v1 installations, [original documentation](https://github.com/ProxySoxy/proxy-soxy-embed/blob/v1.0.0/README.md), [releases](https://github.com/ProxySoxy/proxy-soxy-embed/releases) and source history remain available here.
