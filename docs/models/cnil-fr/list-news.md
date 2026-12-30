# CNIL France Data Protection Authority List News API: pricing, parameters and code examples

`cnil-fr/list-news` · data API · CNIL France Data Protection Authority · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cnil-france-data-protection-authority.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cnil-fr%2Flist-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring the latest French Data Protection Authority (CNIL) announcements and GDPR guidance.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cnil-fr%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cnil-fr%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cnil-fr/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cnil-fr/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cnil-fr/list-news", {});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../sdk/go) and save as `main.go`. Run with `go run .`.

```go
package main

import (
	"context"
	"encoding/json"
	"log"
	"os"
	"time"

	sandbase "github.com/sandbaseai/sandbase/sdk/go"
)

func main() {
	c, err := sandbase.NewClient("")
	if err != nil {
		log.Fatal(err)
	}
	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Minute)
	defer cancel()
	result, err := c.Run(ctx, "cnil-fr/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cnil-fr/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Feed language: fr (default) or en.  |
| `limit` | number |  | Maximum items to return (default 20, max 50).  |
| `query` | string |  | Optional case-insensitive keyword filter across title and summary.  |

## Details

This API retrieves recent news articles, enforcement notices, plenary agendas, and GDPR guidance published by the French Data Protection Authority (CNIL). It accepts optional parameters to filter by language, limit the number of returned records, and search for keywords across article titles and summaries. Results include article metadata alongside direct links to the full publications on the CNIL website.

### Use cases

- Tracking new GDPR compliance frameworks and certification standards issued by CNIL.
- Alerting legal and privacy teams to newly published enforcement notices and regulatory actions.
- Filtering regulatory updates by specific topics such as cookies, AI, or data transfer mechanisms.
- Aggregating official French data protection announcements into an internal compliance dashboard.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cnil-fr/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lang` | string | No | Feed language: fr (default) or en. |
| `limit` | number | No | Maximum items to return (default 20, max 50). |
| `query` | string | No | Optional case-insensitive keyword filter across title and summary. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "feed_url": "https://www.cnil.fr/fr/rss.xml",
  "items": [
    {
      "published_date": "Mon, 21 Dec 2026 13:00:00 +0100",
      "summary": "Le Comité européen de la protection des données (CEPD) vient d’approuver une certification destinée aux sous-traitants établis en Europe. Cette certification...",
      "title": "Certification « Sous-traitant RGPD » : le futur label européen de confiance",
      "url": "https://www.cnil.fr/fr/approbation-certification-sous-traitant-rgpd"
    }
  ],
  "lang": "fr"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of news items returned in the current response. |
| `feed_url` | The URL of the source RSS feed queried for the results. |
| `lang` | The language code of the feed content, either 'fr' or 'en'. |
| `items` | A list of news articles and announcements matching the request parameters. |
| `items[].title` | The headline of the news article or announcement. |
| `items[].summary` | A short excerpt or synopsis of the article content. |
| `items[].published_date` | The publication date and time formatted according to RFC 822/2822 specifications. |
| `items[].url` | The canonical URL to the complete article on the CNIL website. |

### Notes

- The 'limit' parameter defaults to 20 and can be set up to a maximum of 50 items.
- The 'lang' parameter accepts either 'fr' (default) or 'en' to switch between French and English feeds.
- The optional 'query' parameter performs a case-insensitive search across both the 'title' and 'summary' fields.
- To review specific regulatory decisions and fines rather than general news, use [cnil-fr/list-sanctions](list-sanctions.md).
- Data comes from CNIL France Data Protection Authority and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cnil-fr/list-news.json`](../../../catalog/models/cnil-fr/list-news.json) · Store page: https://www.sandbase.ai/model/cnil-fr/list-news
