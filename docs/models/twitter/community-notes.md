# Twitter Post Community Notes API: pricing, parameters and code examples

`twitter/community-notes` · data API · Twitter · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/twitter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twitter%2Fcommunity-notes#inspect)

**Price:** variable (reference: $0.00049) · **Modes:** sync

Look up the community note attached to any public X (Twitter) post using its URL. Returns whether a note exists, the note text, cited sources, and the post ID.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.00049**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fcommunity-notes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twitter%2Fcommunity-notes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twitter/community-notes", "url": "https://x.com/Polymarket/status/2127786720607265240"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twitter/community-notes', {'url': 'https://x.com/Polymarket/status/2127786720607265240'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twitter/community-notes", {
  "url": "https://x.com/Polymarket/status/2127786720607265240"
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
	result, err := c.Run(ctx, "twitter/community-notes", sandbase.Params{
		"url": "https://x.com/Polymarket/status/2127786720607265240",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twitter/community-notes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full URL of the X (Twitter) post to read the community note of (e.g. https://x.com/Polymarket/status/2127786720607265240).  |

## Details

This endpoint inspects a public X (Twitter) post to retrieve its community note data. It requires the full post URL as input. Responses detail note presence, full note text, and any external reference links cited in the note.

### Use cases

- Verify whether a viral post carries a community fact-check or correction note.
- Extract cited external reference links to analyze sources used in community notes.
- Monitor social content accuracy for research and brand reputation tracking.
- Filter posts in social datasets based on whether they contain disputed claims.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twitter/community-notes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://x.com/Polymarket/status/2127786720607265240"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full URL of the X (Twitter) post to read the community note of (e.g. https://x.com/Polymarket/status/2127786720607265240). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "hasNote": true,
    "links": [
      "https://doi.org/10.7326/ANNALS-26-01509"
    ],
    "postId": "2127786720607265240",
    "text": "元投稿が言及しているのは、おそらく以下の論文です。\ndoi.org/10.7326/ANNALS…\n\n飲酒者の中では、少量飲酒者より中等量飲酒者の全死亡リスクが低いという結果が示されています。ただし、観察研究であり、様々な交絡因子の影響を考慮する必要があります。\n\nまた、同研究では、生涯非飲酒者も少量飲酒者より全..."
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether the requested post was found. |
| `data` | Container for the community note details. |
| `data.hasNote` | Indicates whether an active community note is attached to the post. |
| `data.postId` | The unique numerical identifier of the post. |
| `data.text` | The plain text body of the community note. |
| `data.links[]` | A URL cited as a reference within the community note. |

### Notes

- Input requires the complete post URL containing the status ID.
- If the post exists but has no community note, hasNote returns false.
- The links array returns empty if the community note cites no external URLs.

### Pricing

Billed at the data source's reported cost for the call, at most $0.00049 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twitter/community-notes.json`](../../../catalog/models/twitter/community-notes.json) · Store page: https://www.sandbase.ai/model/twitter/community-notes
