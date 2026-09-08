# API Reference

Base URL: `https://api.finfeed.example/v1`

All endpoints require the `Authorization: Bearer <key>` header.

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/quotes/{symbol}` | Latest quote for a symbol |
| GET | `/history/{symbol}` | Historical OHLCV bars |
| GET | `/catalog` | List available feeds |
| POST | `/subscriptions` | Create a subscription |
| DELETE | `/subscriptions/{id}` | Cancel a subscription |

## Rate limits

- Free tier: 60 requests/minute
- Paid bundles: 600 requests/minute

## WebSocket streaming

Connect to `wss://stream.finfeed.example/v1` and send a subscribe frame:

    {"action":"subscribe","symbols":["AAPL","MSFT"]}

See the [Getting Started](Getting-Started) guide for authentication.
