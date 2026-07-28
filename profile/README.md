# Nimbio Labs

**[Nimbio](https://nimbio.com)** is cellular gate and door access for gated communities, apartment
buildings, and commercial properties. A Nimbio box installs at the gate and connects over its own
cellular link — no site network and no phone line — so residents, staff, guests, and delivery
carriers can open the gate from a phone, a key fob, or an API call. This organization holds the
open-source clients and integrations built on the **[Nimbio community API](https://api.nimbio.com)**,
which lets you read live gate status, open gates, manage members and their keys, send community
messages, and pull access logs programmatically. Everything here is MIT-licensed and maintained by
the Nimbio team.

## Repositories

| Repository | What it is | Install |
|---|---|---|
| **[nimbio-python-community-api](https://github.com/nimbio-labs/nimbio-python-community-api)** | Official Python client — sync + async, fully typed | `pip install nimbio-community-api` |
| **[nimbio-npm-community-api](https://github.com/nimbio-labs/nimbio-npm-community-api)** | Official TypeScript/JavaScript client — Node, browser, Deno, Bun, edge | `npm install @nimbio/community-api` |
| **[nimbio-home-assistant](https://github.com/nimbio-labs/nimbio-home-assistant)** | Official [Home Assistant](https://www.home-assistant.io/) integration — gates, hold opens, live status | via [HACS](https://hacs.xyz/) |

Both SDKs wrap the same REST service and the same data model, so an integration written against one
translates directly to the other. Every API key is either a **test** key — which exercises the full
pipeline without ever moving a gate — or a **live** key, and the clients infer which is which
automatically.

## Learn more

- **[api.nimbio.com](https://api.nimbio.com)** — the public REST API, with interactive
  documentation at [`/docs`](https://api.nimbio.com/docs) and key management at
  [`/manage`](https://api.nimbio.com/manage)
- **[nimbio.com/developers](https://nimbio.com/developers/)** — developer overview, integration
  guides, and code examples
- **[nimbio.com](https://nimbio.com)** — about Nimbio: hardware, coverage, and pricing

Issues and pull requests are welcome on any of the repositories above.
