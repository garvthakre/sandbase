# National Archives (NARA) Catalog Record Details API: pricing, parameters and code examples

`archives/get-record` · data API · National Archives (NARA) Catalog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-archives-nara-catalog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=archives%2Fget-record#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Fetching complete archival metadata and digitized image/file URLs for a specific NARA Catalog NAID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=archives%2Fget-record#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=archives%2Fget-record#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "archives/get-record", "na_id": "1667751"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('archives/get-record', {'na_id': '1667751'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("archives/get-record", {
  "na_id": "1667751"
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
	result, err := c.Run(ctx, "archives/get-record", sandbase.Params{
		"na_id": "1667751",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/archives/get-record` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | NARA Catalog record URL (e.g. https://catalog.archives.gov/id/1667751).  |
| `na_id` | string |  | Numeric National Archives Identifier (NAID).  |

## Details

This API retrieves archival metadata, parent hierarchy, digitized media links, and associated web resources for a single National Archives and Records Administration (NARA) record. Requests require either a numeric National Archives Identifier (na_id) or a complete NARA catalog record URL.

### Use cases

- Fetching direct download URLs for scanned images and document pages of a cataloged item.
- Retrieving the provenance and archival hierarchy, including parent record groups and series.
- Checking access and use restrictions for archival material prior to public reuse.
- Extracting external educational links and reference documentation tied to historic items.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/archives/get-record" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"na_id": "1667751"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `na_id` | string | No | Numeric National Archives Identifier (NAID). |
| `url` | string | No | NARA Catalog record URL (e.g. https://catalog.archives.gov/id/1667751). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "access_restriction": "Unrestricted",
  "ancestors": [
    {
      "level_of_description": "recordGroup",
      "na_id": "340",
      "title": "General Records of the United States Government"
    }
  ],
  "digital_object_count": 9,
  "digital_objects": [
    {
      "description": "Reproduction scan of 8x10 transparency",
      "designator": "Page 1",
      "filename": "00303_2003_001_AC.jpg",
      "object_type": "Image (JPG)",
      "url": "https://catalog.archives.gov/medialz/dc-metro/rg-011/595951/00303_2003_001_AC.jpg"
    }
  ],
  "general_records_types": [
    "Textual Records"
  ],
  "holding_location": "National Archives at Washington, DC - Textual Reference",
  "level_of_description": "item",
  "na_id": "1667751",
  "online_resources": [
    {
      "description": "Teaching with Documents",
      "url": "http://www.archives.gov/education/lessons/constitution-workshop/index.html"
    }
  ],
  "record_group_number": "11",
  "record_type": "description",
  "scope_and_content": null,
  "title": "Constitution of the United States",
  "url": "https://catalog.archives.gov/id/1667751",
  "use_restriction": "Unrestricted"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `access_restriction` | Access classification or restriction status applied to the record, such as "Unrestricted". |
| `ancestors[]` | List of parent catalog entities defining the archival hierarchy above this record. |
| `ancestors[].level_of_description` | Archival classification tier of the parent record, such as "recordGroup" or "series". |
| `digital_object_count` | Total number of digitized media assets attached to this catalog record. |
| `digital_objects[].url` | Direct HTTPS URL to view or download the digitized asset file. |
| `holding_location` | Physical National Archives facility or division that stores the original physical materials. |
| `na_id` | Unique numeric National Archives Identifier assigned to the catalog entry. |
| `online_resources[].url` | URL pointing to related external educational exhibits or official National Archives articles. |
| `title` | Official title or name of the archival item, series, or collection. |

### Notes

- You can identify the record by passing either the numeric na_id or the full catalog url parameter.
- Descriptive fields such as scope_and_content return null if no extended text is recorded in the catalog entry.
- To discover NAIDs across the catalog by keyword or topic, use [archives/search-records](search-records.md).
- Data comes from National Archives (NARA) Catalog and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/archives/get-record.json`](../../../catalog/models/archives/get-record.json) · Store page: https://www.sandbase.ai/model/archives/get-record
