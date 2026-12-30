# World Bank Projects, Documents & News API: 4 endpoints with pricing and code examples

Call 4 World Bank Projects, Documents & News endpoints through SandBase with one API key: no separate account, one balance, the same request format for every endpoint. Each page has the input schema, the price and curl / Python / TypeScript / Go examples.

| Endpoint | What it does | Price |
|---|---|---|
| [`worldbank/get-project`](../models/worldbank/get-project.md) | Looking up full commitment, borrower, implementing agency, approval date, and status for a known World Bank project ID. | variable (reference: $0.002) |
| [`worldbank/search-documents`](../models/worldbank/search-documents.md) | Finding World Bank economic research, policy reports, country diagnostics, and downloadable PDF documents. | variable (reference: $0.002) |
| [`worldbank/search-news`](../models/worldbank/search-news.md) | Monitoring World Bank announcements, funding press releases, and policy news. | variable (reference: $0.002) |
| [`worldbank/search-projects`](../models/worldbank/search-projects.md) | Finding World Bank loans, grants, and infrastructure/energy/climate projects by topic, country, or status. | variable (reference: $0.002) |

## Quick start

[Preview `worldbank/get-project` and its catalog price](https://sandbaseai.github.io/cli/catalog/#filters=q=worldbank%2Fget-project) without an API key or a model call.

The curl command below sends a live request and may incur charges.

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "worldbank/get-project", "project_id": "P122028"}'
```

Get a key at [sandbase.ai](https://www.sandbase.ai/console). Back to [all platforms](README.md).
