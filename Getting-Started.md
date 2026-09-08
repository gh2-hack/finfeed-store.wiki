# Getting Started

This guide walks you through creating an account, generating an API key, and pulling your first quote.

## 1. Create an API key

Go to **Settings → API keys** and click **Generate new key**. Copy the key — it is shown only once.

## 2. Authenticate

Send the key in the `Authorization` header:

    Authorization: Bearer <YOUR_API_KEY>

## 3. Pull a quote

    curl https://api.finfeed.example/v1/quotes/AAPL \
      -H "Authorization: Bearer <YOUR_API_KEY>"

## FAQ

**How many symbols can I subscribe to?**
Up to 50 on the free tier, unlimited on paid bundles.

**Where do I report bugs?**
Open an issue in the repository.

See the [API Reference](API-Reference) for the full endpoint list.
