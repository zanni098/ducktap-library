# DuckTap Library

> **The community catalog of agent-native CLIs printed with [DuckTap](https://github.com/zanni098/DuckTap).**

Every entry here is a tiny YAML recipe DuckTap can rebuild on demand into a
Python CLI, an MCP server, and a Claude/Cursor/Codex skill. No bespoke code —
just a pointer at the API spec (or website) plus a few hints.

```bash
# 1. Install DuckTap
pip install ducktap

# 2. Point it at this library
git clone https://github.com/zanni098/ducktap-library
export DUCKTAP_CATALOG=$(pwd)/ducktap-library

# 3. Browse and print
ducktap catalog list
ducktap catalog print stripe
```

## Layout

```
ducktap-library/            32 recipes across 12 categories
├── commerce/            # Shopify
├── communication/       # Discord, Slack, Telegram, Twilio
├── developer/           # DigitalOcean, GitHub, GitLab, Jira,
│                        # LaunchDarkly, Postman, Sentry, Supabase
├── entertainment/       # ElevenLabs, Spotify, Twitch
├── example/             # JSONPlaceholder, Petstore
├── finance/             # Adyen, Mercury
├── marketing/           # Mailchimp
├── payments/            # Plaid, Stripe
├── productivity/        # Asana, Box, HubSpot, Linear, Notion, Trello
├── social/              # Reddit
├── support/             # Zendesk
└── travel/              # OpenRouteService
```

New categories are welcome — create the folder alongside your recipe.

Each `*.yaml` follows
[`ducktap.catalog.registry.CatalogEntry`](https://github.com/zanni098/DuckTap/blob/main/src/ducktap/catalog/registry.py).

## Contributing a CLI

1. Pick a category folder (or create one).
2. Add `<name>.yaml`:

   ```yaml
   name: notion                              # slug — also the CLI name
   display_name: Notion API
   description: Notion REST API — pages, databases, blocks, users.
   category: productivity
   spec_url: https://example.com/openapi.json
   spec_format: json
   tier: community                           # official | community | experimental
   homepage: https://developers.notion.com/
   notes: Requires `NOTION_TOKEN` env var (Bearer integration token).
   ```

3. Test it locally:

   ```bash
   export DUCKTAP_CATALOG=$(pwd)
   ducktap catalog print notion --out /tmp/test
   ducktap shipcheck notion --out-dir /tmp/test
   ```

4. PR with the YAML and a one-line summary.

### Recipe fields

| Field            | Required | What                                                |
|------------------|----------|-----------------------------------------------------|
| `name`           | ✓        | URL-safe slug.                                      |
| `display_name`   |          | Human-readable name.                                |
| `description`    | ✓        | One sentence.                                       |
| `category`       | ✓        | Folder name (`developer`, `payments`, …).           |
| `spec_url`       |          | HTTPS link to the OpenAPI / Swagger spec.           |
| `spec_path`      |          | Local path (relative to recipe file).               |
| `spec_format`    |          | `json` \| `yaml` \| `har` \| `sniff` (default `yaml`). |
| `sniff_url`      |          | If no spec exists, the URL to browser-sniff.        |
| `sniff_actions`  |          | List of Playwright actions to drive the page.       |
| `tier`           | ✓        | `official` (maintainer-vetted) / `community` / `experimental`. |
| `homepage`       |          | Official docs URL.                                  |
| `notes`          |          | Caveats, auth hints, gotchas.                       |

## Tiers

- **official** — Vendor maintains an OpenAPI spec, recipe is verified to print and ship-check cleanly.
- **community** — Works at submission time. May drift if the upstream changes; please PR fixes.
- **experimental** — Sniffed sites or shaky specs. Use at your own risk.

## License

The recipes (YAML files) in this repository are released under
**CC0 1.0 Universal** (public domain dedication) — see [`LICENSE`](LICENSE).
Generated CLIs inherit DuckTap's MIT license.
