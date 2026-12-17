# Example Integration Tests

A small learning example: a FastAPI app that sums an exchange account balance in USDT, with tests that do not call the real exchange.

- [exchange_wallet/wallet_calculator.py](exchange_wallet/wallet_calculator.py) depends on the `IExchangeClient` protocol, not on the concrete BingX client; dependencies are wired with [dishka](https://github.com/reagento/dishka).
- [tests/test_wallet_calculator.py](tests/test_wallet_calculator.py) replaces the exchange client with an in-memory stub ([tests/plugins/stub_exchange_client.py](tests/plugins/stub_exchange_client.py)).
- [tests/routers/api/test_ping.py](tests/routers/api/test_ping.py) calls the app through `httpx.ASGITransport`, without a running server.

For a fuller comparison of HTTP testing approaches (DI override, aioresponses, vcrpy, pytest-httpserver, a real aiohttp test server), see [catfact-demo-service](https://github.com/andy-takker/catfact-demo-service).

## Run tests

Requires Python 3.12+ and [uv](https://github.com/astral-sh/uv). The config reads BingX credentials from the environment; tests need the variables to exist, not real keys:

```bash
uv sync
APP_BINGX_API_KEY= APP_BINGX_API_SECRET= uv run pytest
```

## Status

Learning example, not maintained.
