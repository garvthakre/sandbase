# Reserve Bank of India Document Text API: pricing, parameters and code examples

`rbi-org-in/get-document` · data API · Reserve Bank of India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/reserve-bank-of-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rbi-org-in%2Fget-document#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Reading the full text of a specific RBI circular, notification, or press release returned by list_feed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rbi-org-in%2Fget-document#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rbi-org-in%2Fget-document#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rbi-org-in/get-document", "url": "https://www.rbi.org.in/scripts/NotificationUser.aspx?Id=13785&Mode=0"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rbi-org-in/get-document', {'url': 'https://www.rbi.org.in/scripts/NotificationUser.aspx?Id=13785&Mode=0'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rbi-org-in/get-document", {
  "url": "https://www.rbi.org.in/scripts/NotificationUser.aspx?Id=13785&Mode=0"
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
	result, err := c.Run(ctx, "rbi-org-in/get-document", sandbase.Params{
		"url": "https://www.rbi.org.in/scripts/NotificationUser.aspx?Id=13785&Mode=0",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rbi-org-in/get-document` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | RBI document URL (e.g. 'https://www.rbi.org.in/scripts/NotificationUser.aspx?Id=13785&Mode=0').  |

## Details

The Reserve Bank of India Get Document API extracts text and metadata from official publications hosted on the rbi.org.in website. It requires an exact RBI document URL pointing to a notification, circular, press release, or speech. The response delivers the page title, header details, full extracted document text, and the source URL.

### Use cases

- Retrieving the complete text of regulatory circulars found using the rbi-org-in/list-feed API.
- Monitoring policy and compliance updates by extracting text from newly issued notifications.
- Archiving official RBI speeches and press statements in legal and financial document stores.
- Feeding raw central banking circular text into automated compliance and classification pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rbi-org-in/get-document" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.rbi.org.in/scripts/NotificationUser.aspx?Id=13785&Mode=0"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | RBI document URL (e.g. 'https://www.rbi.org.in/scripts/NotificationUser.aspx?Id=13785&Mode=0'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "heading": "(390 kb)",
  "text": "class=\"tablebg\" width=\"100%\"> (390 kb) Reserve Bank of India (Rural Co-operative Banks – Concentration Risk Management) Repeal Directions, 2026 RBI/2026-27/3...",
  "title": "Notifications | Official Website of Reserve Bank of India",
  "url": "https://www.rbi.org.in/scripts/NotificationUser.aspx?Id=13785&Mode=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `heading` | Document header or inline file indicator extracted from the top of the webpage. |
| `text` | Full extracted body text of the publication, which may include residual HTML table markup. |
| `title` | HTML title tag of the retrieved Reserve Bank of India webpage. |
| `url` | The exact Reserve Bank of India webpage URL provided in the request. |

### Notes

- Accepts individual document URLs from rbi.org.in, such as those obtained from [rbi-org-in/list-feed](list-feed.md).
- The extracted text in the text field may contain minor residual HTML attributes from the underlying page layout.
- This endpoint processes one URL per request and does not use pagination.
- Data comes from Reserve Bank of India and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rbi-org-in/get-document.json`](../../../catalog/models/rbi-org-in/get-document.json) · Store page: https://www.sandbase.ai/model/rbi-org-in/get-document
