# USITC Harmonized Tariff Schedule Source Status API: pricing, parameters and code examples

`hts-usitc/source-status` · data API · USITC Harmonized Tariff Schedule · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/usitc-harmonized-tariff-schedule.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hts-usitc%2Fsource-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before or between `records_list` pages to learn the current revision, or to detect that the schedule moved to a new revision.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hts-usitc%2Fsource-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hts-usitc%2Fsource-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hts-usitc/source-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hts-usitc/source-status', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hts-usitc/source-status", {});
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
	result, err := c.Run(ctx, "hts-usitc/source-status", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hts-usitc/source-status` with the body above minus `model`.

## Details

This API returns the current publication metadata and file download links for the USITC Harmonized Tariff Schedule. It identifies the latest active revision alongside publication dates, effective dates, and URLs for full PDF, JSON, and CSV exports. The request takes no parameters.

### Use cases

- Detect when the Harmonized Tariff Schedule updates to a new revision identifier.
- Retrieve direct URLs for full schedule exports in JSON, CSV, or PDF formats.
- Check the effective start date and publication date of the current tariff schedule.
- Verify the active revision before fetching chapter data via the records list endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hts-usitc/source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_hash": null,
  "description": "2026 HTS Revision 24",
  "effective_from": "2026-12-07",
  "files": [
    {
      "format": "pdf",
      "name": "finalCopy",
      "note": "Complete HTS as published (PDF). Archived revisions and change records exist only as PDFs.",
      "url": "https://hts.usitc.gov/reststop/file?release=2026HTSRev24&filename=finalCopy"
    }
  ],
  "previous_effective_to": "2026-12-07",
  "previous_publication_id": "2026HTSRev23",
  "publication_id": "2026HTSRev24",
  "published_date": "2026-12-03",
  "record_count": null,
  "retrieved_at": "2026-12-28T16:18:52Z",
  "revision_count": 187,
  "segment_key": "chapter",
  "source_url": "https://hts.usitc.gov/reststop/releaseList",
  "status": "current",
  "target_date": "2026-12-07",
  "title": "Revision 24 (2026)"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | The unique identifier of the current active HTS revision, such as '2026HTSRev24'. |
| `title` | The display name of the current publication, including revision number and year. |
| `published_date` | The date the current revision was published by the USITC, formatted as YYYY-MM-DD. |
| `effective_from` | The date when the current revision takes legal effect, formatted as YYYY-MM-DD. |
| `previous_publication_id` | The identifier of the publication immediately preceding this revision. |
| `status` | The release status of the publication, which is 'current' for the active schedule. |
| `files[].format` | The file type of the export download, such as 'pdf', 'json', or 'csv'. |
| `files[].url` | The direct USITC download URL for the respective export file. |
| `retrieved_at` | The timestamp when the status information was fetched, formatted as an ISO 8601 UTC string. |

### Notes

- Because the source does not provide content hashes or ETags, `publication_id` serves as the primary key to track updates.
- The request body is empty and requires no parameters or query arguments.
- Run this endpoint before querying [hts-usitc/records-list](records-list.md) to ensure data aligns with the latest revision.
- Data comes from USITC Harmonized Tariff Schedule and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hts-usitc/source-status.json`](../../../catalog/models/hts-usitc/source-status.json) · Store page: https://www.sandbase.ai/model/hts-usitc/source-status
