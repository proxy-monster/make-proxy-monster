# proxy.monster for Make

Source of the [proxy.monster](https://proxy.monster) custom app for [Make](https://www.make.com), in Make's IML format (one file per block of the app editor).

| Module | Type | What it does |
|---|---|---|
| Watch Services | Trigger (polling) | A new proxy service appears on the account |
| Generate Proxies | Action | Proxy lines with country / state / city targeting, rotating or sticky sessions |
| Create Order | Action | Buys proxies from the balance (idempotent) |
| Create Quote | Action | Exact price of a configuration, never buys |
| Get Balance | Action | Balance available for orders |
| List Services | Search | Services, filtered by product, status or external reference |

Connection: a proxy.monster API token (dashboard.proxy.monster → Developers → API tokens).

Layout: `base.imljson`, `connection/`, `rpcs/` (service picker), `modules/<name>/{communication,mappable,interface}.imljson`.

API docs: https://github.com/proxy-monster/docs

## License

MIT
