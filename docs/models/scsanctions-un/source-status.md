# UN Security Council Consolidated Source Status API: pricing, parameters and code examples

`scsanctions-un/source-status` · data API · UN Security Council Consolidated · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/un-security-council-consolidated.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=scsanctions-un%2Fsource-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Decide whether a new snapshot of the UN list is worth collecting, or get the publication_id to compare with a cursor or a previous collection.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=scsanctions-un%2Fsource-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=scsanctions-un%2Fsource-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "scsanctions-un/source-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('scsanctions-un/source-status', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("scsanctions-un/source-status", {});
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
	result, err := c.Run(ctx, "scsanctions-un/source-status", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/scsanctions-un/source-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Language edition of the list: en (default), fr, ar, ru, sp (Spanish), ch (Chinese). The router's own codes; es and zh are not accepted upstream. Reference numbers and DATAIDs are the same in every edition, the…  |

## Details

This API returns status metadata, publication hashes, and record counts for the UN Security Council Consolidated Sanctions list in a specified language edition. It inspects the remote consolidated XML file to generate canonical identifiers, publication timestamps, and breakdown counts by sanction regime. The only input is an optional language code parameter.

### Use cases

- Determine whether the UN sanctions list has changed before triggering a full dataset ingest.
- Verify the publication state and canonical SHA-256 ID against locally cached sanctions data.
- Monitor individual and entity counts across specific sanctions committees like DRC or CAR.
- Audit file delivery attributes including remote file size, ETag, and MD5 checksums.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/scsanctions-un/source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lang` | string | No | Language edition of the list: en (default), fr, ar, ru, sp (Spanish), ch (Chinese). The router's own codes; es and zh are not accepted upstream. Reference numbers and DATAIDs are the same in every edition, the publication id is not. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "changes_feed": false,
  "content_md5": "SyHmCC57RP7TSYysoqc1mQ==",
  "entities": 275,
  "etag": "0x8DF63ACABC8DD58",
  "file_size": 2186710,
  "file_url": "https://scsanctions.un.org/resources/xml/en/consolidated.xml",
  "individuals": 733,
  "lang": "en",
  "last_modified": "Sun, 27 Dec 2026 00:02:17 GMT",
  "observed_at_ms": 1798473476645,
  "publication_id": "sha256:8cc9ddd24f36509e69840870cb15b6e6aeea407b5ca3eeae42f1e829bff3d606",
  "published_at": "2026-12-27T00:00:07.723Z",
  "record_count": 1008,
  "regimes": [
    {
      "committee": "1533 Sanctions Committee",
      "entities": 11,
      "individuals": 50,
      "name": "DRC",
      "records": 61,
      "slug": "drc"
    }
  ],
  "retrieved_at": "2026-12-28T15:57:56Z"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | Canonical SHA-256 hash computed over the file's records, formatted as a sha256-prefixed hex string that remains stable across empty regenerations. |
| `published_at` | The generation timestamp extracted from the consolidated XML file's dateGenerated attribute, represented as an ISO 8601 UTC string. |
| `last_modified` | HTTP Last-Modified header value returned by the underlying storage blob, formatted as an RFC 7231 date-time string. |
| `record_count` | Total number of sanctions entries in the specified edition, matching the sum of individuals and entities. |
| `individuals` | Total count of individual persons listed in the consolidated edition. |
| `entities` | Total count of entities, groups, and undertakings listed in the consolidated edition. |
| `file_size` | Size of the complete consolidated XML file in bytes. |
| `regimes[].committee` | Official UN Security Council committee designation governing the specific sanctions regime. |
| `regimes[].records` | Total number of listings assigned to the sanctions regime. |
| `changes_feed` | Boolean flag indicating whether delta feeds are available, which is always false for this dataset. |

### Notes

- Accepts the `lang` parameter with values `en` (default), `fr`, `ar`, `ru`, `sp` (Spanish), or `ch` (Chinese); standard codes like `es` and `zh` are not supported.
- The `publication_id` hash varies by language edition, though underlying reference numbers and DATAIDs are identical across editions.
- To retrieve individual entries after verifying the publication state, use [scsanctions-un/records-list](records-list.md) or [scsanctions-un/records-get](records-get.md).
- Data comes from UN Security Council Consolidated and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/scsanctions-un/source-status.json`](../../../catalog/models/scsanctions-un/source-status.json) · Store page: https://www.sandbase.ai/model/scsanctions-un/source-status
