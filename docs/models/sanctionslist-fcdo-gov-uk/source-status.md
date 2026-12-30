# UK Sanctions List full list file Source Status API: pricing, parameters and code examples

`sanctionslist-fcdo-gov-uk/source-status` · data API · UK Sanctions List full list file · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uk-sanctions-list-full-list-file.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sanctionslist-fcdo-gov-uk%2Fsource-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before a collection run, to decide whether the list changed since the last publication_id, or to get the file URLs and size for a hand-off.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sanctionslist-fcdo-gov-uk%2Fsource-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sanctionslist-fcdo-gov-uk%2Fsource-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sanctionslist-fcdo-gov-uk/source-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sanctionslist-fcdo-gov-uk/source-status', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sanctionslist-fcdo-gov-uk/source-status", {});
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
	result, err := c.Run(ctx, "sanctionslist-fcdo-gov-uk/source-status", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sanctionslist-fcdo-gov-uk/source-status` with the body above minus `model`.

## Details

Returns publication metadata, version hashes, file links, and the latest gov.uk release notes for the official UK Sanctions List. It inspects the source file header and metadata without downloading the full dataset. The endpoint requires no request parameters.

### Use cases

- Check publication_id against your local database before starting an ingestion pipeline to skip redundant downloads.
- Retrieve direct download URLs for the published XML, CSV, and TXT editions of the UK Sanctions List.
- Audit recent publication changes using the gov.uk change note and public update timestamp.
- Locate the current XML schema XSD file URL to validate incoming XML records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sanctionslist-fcdo-gov-uk/source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_hash": {
    "algorithm": "md5",
    "covers": "UK-Sanctions-List.xml",
    "value": "85fdfa6ad903658679c3b660289ae4d0"
  },
  "date_generated": "23/12/2026",
  "date_generated_iso": "2026-12-23",
  "etag": "85fdfa6ad903658679c3b660289ae4d0",
  "files": [
    {
      "bytes": 22310514,
      "content_type": "text/xml",
      "etag": "85fdfa6ad903658679c3b660289ae4d0",
      "format": "xml",
      "listed_on_govuk": true,
      "url": "https://sanctionslist.fcdo.gov.uk/docs/UK-Sanctions-List.xml"
    }
  ],
  "govuk": {
    "api_url": "https://www.gov.uk/api/content/government/publications/the-uk-sanctions-list",
    "change_history_count": 512,
    "content_id": "0f379d0c-0a9c-4ac4-918c-5248e1facb85",
    "first_published_at": "2020-07-06T00:00:00+01:00",
    "latest_change": {
      "note": "Made 1 variation under the Democratic Republic of the Congo sanctions regime.",
      "public_timestamp": "2026-12-23T16:32:16Z"
    },
    "page_url": "https://www.gov.uk/government/publications/the-uk-sanctions-list",
    "public_updated_at": "2026-12-23T16:32:16+00:00",
    "title": "The UK Sanctions List",
    "updated_at": "2026-12-23T16:32:17+00:00"
  },
  "last_modified": "Wed, 23 Dec 2026 16:38:04 GMT",
  "observed_at_ms": 1798473378910,
  "publication_id": "85fdfa6ad903658679c3b660289ae4d0",
  "published_at": "2026-12-23T16:38:04Z",
  "retrieved_at": "2026-12-28T15:56:18Z",
  "schema": {
    "content_type": "application/xml",
    "file_size": 16418,
    "title": "UK Sanctions List schema",
    "url": "https://assets.publishing.service.gov.uk/media/6916e72cdb01ecfcf96fc96b/SanctionsListSchema-4.33.3.xsd"
  },
  "source_url": "https://sanctionslist.fcdo.gov.uk/docs/UK-Sanctions-List.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | Unique version identifier for the current publication, derived from the XML file ETag. |
| `content_hash.value` | MD5 checksum of the UK-Sanctions-List.xml file as reported by its HTTP header. |
| `date_generated_iso` | Date the sanctions file was generated internally, in ISO 8601 YYYY-MM-DD format. |
| `published_at` | Timestamp indicating when the file was posted to the hosting server, in ISO 8601 UTC format. |
| `files[].url` | Direct HTTPS download URL for a specific list format (XML, CSV, or TXT). |
| `files[].bytes` | Size of the specific download file in bytes, or null if the file header was not queried. |
| `govuk.latest_change.note` | Summary text from the gov.uk Content API describing what was added, varied, or revoked in this release. |
| `schema.url` | Direct URL to the official XSD schema file corresponding to the published XML structure. |

### Notes

- No parameters are accepted; send an empty JSON object in the request body.
- This endpoint does not return the count of sanction targets; use [sanctionslist-fcdo-gov-uk/records-list](records-list.md) to check the total record count.
- File size and ETag are only measured for the XML source file; other format entries in files[] contain null for those attributes.
- To review specific item modifications after a version change, query [sanctionslist-fcdo-gov-uk/records-changes](records-changes.md).
- Data comes from UK Sanctions List full list file and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sanctionslist-fcdo-gov-uk/source-status.json`](../../../catalog/models/sanctionslist-fcdo-gov-uk/source-status.json) · Store page: https://www.sandbase.ai/model/sanctionslist-fcdo-gov-uk/source-status
