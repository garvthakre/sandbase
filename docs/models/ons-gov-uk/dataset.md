# ONS Dataset API: pricing, parameters and code examples

`ons-gov-uk/dataset` · data API · ONS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ons.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ons-gov-uk%2Fdataset#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before `dimension_options` and `observations`: to learn the edition, version and dimension names of a dataset such as cpih01.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ons-gov-uk%2Fdataset#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ons-gov-uk%2Fdataset#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ons-gov-uk/dataset", "dataset_id": "cpih01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ons-gov-uk/dataset', {'dataset_id': 'cpih01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ons-gov-uk/dataset", {
  "dataset_id": "cpih01"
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
	result, err := c.Run(ctx, "ons-gov-uk/dataset", sandbase.Params{
		"dataset_id": "cpih01",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ons-gov-uk/dataset` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A https://api.beta.ons.gov.uk/v1/datasets/<id>[/editions/<e>/versions/<v>] URL.  |
| `edition` | string |  | Edition id (time-series, 2021 ...); defaults to the latest version's edition. Pattern: ^[A-Za-z0-9_-]{1,80}$.  |
| `version` | number |  | Version number; defaults to the latest.  |
| `dataset_id` | string |  | Dataset id from `datasets`, e.g. cpih01, TS001. Required unless `url` is given. Pattern: ^[A-Za-z0-9_-]{2,80}$.  |

## Details

This API retrieves metadata for a specific dataset from the Office for National Statistics (ONS), including its description, contacts, methodologies, and release schedule. It also provides version-level details such as available dimensions, code list identifiers, and direct bulk download links. Requests require either a `dataset_id` (optionally paired with an `edition` and `version`) or a full API `url`.

### Use cases

- Identify available dimension names and code lists before querying observation values.
- Retrieve direct download URLs for full dataset releases in CSV or Excel formats.
- Inspect methodological papers and publication notices linked to a specific statistical series.
- Check for recent dataset alerts, updates, or deprecation notices.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ons-gov-uk/dataset" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "cpih01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset_id` | string | No | Dataset id from `datasets`, e.g. cpih01, TS001. Required unless `url` is given. Pattern: ^[A-Za-z0-9_-]{2,80}$. |
| `edition` | string | No | Edition id (time-series, 2021 ...); defaults to the latest version's edition. Pattern: ^[A-Za-z0-9_-]{1,80}$. |
| `url` | string | No | A https://api.beta.ons.gov.uk/v1/datasets/<id>[/editions/<e>/versions/<v>] URL. |
| `version` | number | No | Version number; defaults to the latest. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://api.beta.ons.gov.uk/v1/datasets/cpih01",
  "contacts": [
    {
      "email": "cpi@ons.gov.uk",
      "name": "Consumer Price Inflation team",
      "telephone": "+44 (0)1633 456900"
    }
  ],
  "description": "CPIH is the most comprehensive measure of inflation. It extends CPI to include a measure of the costs associated with owning, maintaining and living in one's...",
  "id": "cpih01",
  "keywords": [
    "Inflation"
  ],
  "last_updated": "2026-02-18T10:25:05.825Z",
  "latest_version": {
    "edition": "time-series",
    "href": "https://api.beta.ons.gov.uk/v1/datasets/cpih01/editions/time-series/versions/67",
    "version": 67
  },
  "license": "Open Government Licence v3.0",
  "methodologies": [
    {
      "description": null,
      "href": "https://www.ons.gov.uk/economy/inflationandpriceindices/methodologies/consumerpricesindicestechnicalmanual2019",
      "title": "Consumer Price Indices Technical Manual 2019 Edition"
    }
  ],
  "national_statistic": true,
  "next_release": "To be announced",
  "observed_at_ms": 1798477820622,
  "publications": [
    {
      "description": null,
      "href": "https://www.ons.gov.uk/economy/inflationandpriceindices/bulletins/consumerpriceinflation/latest",
      "title": "UK consumer price inflation"
    }
  ],
  "qmi_url": "https://www.ons.gov.uk/economy/inflationandpriceindices/methodologies/consumerpriceinflationincludesall3indicescpihcpiandrpiqmi",
  "related_datasets": [
    {
      "description": null,
      "href": "https://www.ons.gov.uk/economy/inflationandpriceindices/datasets/consumerpriceinflation",
      "title": "Consumer price inflation"
    }
  ],
  "release_frequency": "Monthly",
  "source_url": "https://api.beta.ons.gov.uk/v1/datasets/cpih01/editions/time-series/versions/67",
  "state": "published",
  "title": "Consumer Prices Index including owner occupiers' housing costs (CPIH)",
  "unit_of_measure": "Index: 2015=100",
  "version": {
    "alerts": [
      {
        "date": "2026-07-07T12:00:00.000Z",
        "description": "This page is no longer being updated. Data are available up to January 2026 on this page. For more recent Consumer Price Index (CPI) data, please use our pub...",
        "type": "alert"
      }
    ],
    "api_url": "https://api.beta.ons.gov.uk/v1/datasets/cpih01/editions/time-series/versions/67",
    "dimensions": [
      {
        "code_list_id": "mmm-yy",
        "label": "Time",
        "name": "time"
      }
    ],
    "downloads": [
      {
        "format": "csv",
        "href": "https://download.ons.gov.uk/downloads/datasets/cpih01/editions/time-series/versions/67.csv",
        "size_bytes": 4702653
      }
    ],
    "edition": "time-series",
    "last_updated": "2026-02-18T10:25:16.839Z",
    "latest_changes": [],
    "release_date": "2026-02-18T00:00:00.000Z",
    "state": "published",
    "version": 67
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique alphanumeric identifier for the dataset, such as cpih01. |
| `title` | Official title describing the statistical dataset. |
| `unit_of_measure` | Unit or index baseline used for the dataset's numerical values, such as 'Index: 2015=100'. |
| `latest_version.version` | Integer indicating the latest published version number of the dataset. |
| `version.dimensions[].name` | System name of a dataset dimension used for filtering observations, such as 'time' or 'geography'. |
| `version.dimensions[].code_list_id` | Identifier for the code list defining the acceptable values for this dimension. |
| `version.downloads[].href` | URL to download the complete version file directly in the specified format. |
| `version.downloads[].size_bytes` | File size of the downloadable dataset in bytes. |
| `version.alerts[].description` | Text explaining an alert, status change, or discontinuation related to this dataset version. |
| `methodologies[].href` | Web link to supporting documentation explaining the statistical methodology. |

### Notes

- You must provide either `dataset_id` (matching `^[A-Za-z0-9_-]{2,80}$`) or a full `url`; if `edition` or `version` are omitted, the API defaults to the latest release.
- Use dimension names and `code_list_id` values found in `version.dimensions[]` to query valid parameter values in [ons-gov-uk/dimension-options](dimension-options.md).
- Once the dimension structure, edition, and version are known, extract individual data points via [ons-gov-uk/observation](observation.md).
- Data comes from ONS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ons-gov-uk/dataset.json`](../../../catalog/models/ons-gov-uk/dataset.json) · Store page: https://www.sandbase.ai/model/ons-gov-uk/dataset
