# Justice Laws Website (Canada) Search Legislation API: pricing, parameters and code examples

`laws-lois-justice-gc-ca/search-legislation` · data API · Justice Laws Website (Canada) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/justice-laws-website-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=laws-lois-justice-gc-ca%2Fsearch-legislation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find which federal act or regulation, and which section, deals with a topic ('privacy commissioner delegation', 'abatement of duties').

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=laws-lois-justice-gc-ca%2Fsearch-legislation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=laws-lois-justice-gc-ca%2Fsearch-legislation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "laws-lois-justice-gc-ca/search-legislation", "query": "privacy commissioner"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('laws-lois-justice-gc-ca/search-legislation', {'query': 'privacy commissioner'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("laws-lois-justice-gc-ca/search-legislation", {
  "query": "privacy commissioner"
});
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
	result, err := c.Run(ctx, "laws-lois-justice-gc-ca/search-legislation", sandbase.Params{
		"query": "privacy commissioner",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/laws-lois-justice-gc-ca/search-legislation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based result page (5 hits per page); the continuation cursor is the next page number.  |
| `query` | string | yes | Keywords; the site's own search syntax applies (quotes for phrases).  |
| `scope` | string |  | Acts and regulations (default), acts only, or regulations only.  |
| `title` | string |  | Restrict hits to documents whose title matches, e.g. 'Privacy Act'.  |

## Details

Full-text search of the current consolidated federal Acts and regulations of Canada on the Justice Laws Website. Returns section-level hits (title, citation, provision label, section number, code, URL and the matched text), 5 per page as the site serves them, with the total hit count. Needs the site: the mirror has no search, so while the site answers a bot challenge this fails as upstream_blocked.

### When to use

Find which federal act or regulation, and which section, deals with a topic ('privacy commissioner delegation', 'abatement of duties'). Narrow to one statute with 'title' (its exact title, e.g. 'Privacy Act'). Then read the section with get_provision using the returned code and section.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/laws-lois-justice-gc-ca/search-legislation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "privacy commissioner"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based result page (5 hits per page); the continuation cursor is the next page number. |
| `query` | string | Yes | Keywords; the site's own search syntax applies (quotes for phrases). |
| `scope` | string | No | Acts and regulations (default), acts only, or regulations only. |
| `title` | string | No | Restrict hits to documents whose title matches, e.g. 'Privacy Act'. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1792968775235,
  "page": 1,
  "query": "privacy commissioner",
  "results": [
    {
      "citation": "R.S.C., 1985, c. P-21",
      "code": "P-21",
      "kind": "act",
      "provision": "Section 59",
      "section": "59",
      "snippet": "Delegation by Privacy Commissioner 59 (1) Subject to subsection (2), the Privacy Commissioner may authorize any person to exercise or perform, subject to suc...",
      "title": "Privacy Act",
      "url": "https://laws-lois.justice.gc.ca/eng/acts/P-21/section-59.html"
    }
  ],
  "scope": "acts",
  "source_url": "https://laws-lois.justice.gc.ca/Search/Search.aspx?txtS3archA11=privacy+commissioner&txtT1tl3=Privacy+Act&h1ts0n1y=0&ddC0nt3ntTyp3=Statutes&h1dd3nPag3Num=1",
  "title": "Privacy Act",
  "total": 46
}
```

### Notes

- Data comes from Justice Laws Website (Canada) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/laws-lois-justice-gc-ca/search-legislation.json`](../../../catalog/models/laws-lois-justice-gc-ca/search-legislation.json) · Store page: https://www.sandbase.ai/model/laws-lois-justice-gc-ca/search-legislation
