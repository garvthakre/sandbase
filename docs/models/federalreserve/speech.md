# Federal Reserve Board Speech API: pricing, parameters and code examples

`federalreserve/speech` · data API · Federal Reserve Board · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-reserve-board.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=federalreserve%2Fspeech#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read the full text of a speech or testimony whose slug came from `speeches`, `calendar` or a pasted URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=federalreserve%2Fspeech#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=federalreserve%2Fspeech#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "federalreserve/speech", "slug": "bowman20261218a"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('federalreserve/speech', {'slug': 'bowman20261218a'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("federalreserve/speech", {
  "slug": "bowman20261218a"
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
	result, err := c.Run(ctx, "federalreserve/speech", sandbase.Params{
		"slug": "bowman20261218a",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/federalreserve/speech` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string |  | `speech` or `testimony`; optional, inferred from a URL or by trying both.  |
| `slug` | string | yes | Slug such as jefferson20260922a or warsh20260714a, or a pasted detail URL under /newsevents/speech/ or /newsevents/testimony/.  |

## Details

This API returns the full transcript and metadata for a single Federal Reserve Board speech or testimony page. It requires a document slug or full Federal Reserve page URL, with an optional kind parameter. The response contains the speech title, speaker, event location, full text with footnotes, and links to PDF versions and live streams.

### Use cases

- Extracting full speech transcripts for sentiment and monetary policy keyword analysis.
- Retrieving the official PDF link and event venue for archival and compliance documentation.
- Parsing congressional testimony texts for references and regulatory remarks.
- Displaying detailed speech contents selected from a summary feed.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/federalreserve/speech" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "bowman20261218a"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | No | `speech` or `testimony`; optional, inferred from a URL or by trying both. |
| `slug` | string | Yes | Slug such as jefferson20260922a or warsh20260714a, or a pasted detail URL under /newsevents/speech/ or /newsevents/testimony/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date": "December 18, 2026",
  "kind": "speech",
  "last_update": "December 18, 2026",
  "links": [],
  "live_url": null,
  "location": "At the Policy Roundtable: A Discussion with Federal and State Financial Regulators and Industry Leaders, Little Rock, Arkansas",
  "observed_at_ms": 1798477760494,
  "pdf_url": "https://www.federalreserve.gov/newsevents/speech/files/bowman20261218a.pdf",
  "slug": "bowman20261218a",
  "speaker": "Vice Chair for Supervision Michelle W. Bowman",
  "text": "Thank you, Chairman Hill, for the invitation to participate in this event in Little Rock today.1 It is pleasure to be here and to be able to hear directly fr...",
  "title": "Opening Remarks",
  "url": "https://www.federalreserve.gov/newsevents/speech/bowman20261218a.htm"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The headline or title of the speech or testimony. |
| `speaker` | The name and official title of the Federal Reserve Board member who delivered the remarks. |
| `date` | The date the speech or testimony was delivered, formatted as Month Day, Year. |
| `location` | The event name, venue, or host city where the presentation took place. |
| `kind` | The document classification, such as 'speech' or 'testimony'. |
| `text` | The full text transcript of the address, formatted with one paragraph per line and footnote markers. |
| `pdf_url` | Direct URL to the official downloadable PDF copy of the remarks. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the content was captured. |
| `url` | The canonical URL of the speech or testimony on federalreserve.gov. |

### Notes

- The slug parameter accepts either an identifier like 'bowman20261218a' or a complete URL path under '/newsevents/speech/' or '/newsevents/testimony/'.
- If 'kind' is omitted, the API checks the speech directory first and falls back to testimony; non-existent slugs return a 'not_found' error.
- Slugs can be retrieved from list endpoints like [federalreserve/speeches](speeches.md) or [federalreserve/calendar](calendar.md).
- Data comes from Federal Reserve Board and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/federalreserve/speech.json`](../../../catalog/models/federalreserve/speech.json) · Store page: https://www.sandbase.ai/model/federalreserve/speech
