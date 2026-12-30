# Google Local Services Ads API: pricing, parameters and code examples

`google/local-services` · data API · Google · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/google.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=google%2Flocal-services#inspect)

**Price:** $0.01 per call · **Modes:** sync

Search local service advertisements, business ratings, contact phone numbers, and operating hours by trade query and location identifier.

## Pricing

- **$0.01 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=google%2Flocal-services#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=google%2Flocal-services#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "google/local-services", "q": "plumber", "data_cid": "11015544587839736290"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('google/local-services', {'q': 'plumber', 'data_cid': '11015544587839736290'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("google/local-services", {
  "q": "plumber",
  "data_cid": "11015544587839736290"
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
	result, err := c.Run(ctx, "google/local-services", sandbase.Params{
		"q": "plumber",
		"data_cid": "11015544587839736290",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/google/local-services` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Parameter defines the service you want to search for. Head to the [Google local services queries page](https://serpapi.com/google-local-services-queries) for a full list of supported Google local services queries.  |
| `gl` | string |  | Parameter defines the country of the place in data_cid. It's a two-letter country code. (e.g., us for the United States (default), uk for United Kingdom, or ca for Canada). Supported countries: us, uk, ie, ca, de, at,…  |
| `hl` | string |  | Parameter defines the language to use for the Google Local Services search. It's a two or three-letter language code (e.g., en for English, es for Spanish, or fr for French), optionally followed by a two-letter or…  |
| `bid` | string |  | Parameter defines a unique ID of a place. The ID is available in our [Google Local Services API](https://serpapi.com/google-local-services-api) JSON response. **Parameter is required when accessing a specific business…  |
| `cid` | string |  | Parameter defines a unique ID of a place. The ID is available in our [Google Local Services API](https://serpapi.com/google-local-services-api) JSON response. **Parameter is required when accessing a specific business…  |
| `pid` | string |  | Parameter defines a unique ID of a place. The ID is available in our [Google Local Services API](https://serpapi.com/google-local-services-api) JSON response. **Parameter is required when accessing a specific business…  |
| `data_cid` | string | yes | Parameter defines the Google CID (customer identifier) of a place. This parameter can be found in [Google Maps API](https://serpapi.com/google-maps-api) local results, as well as in [Google Search…  |
| `job_type` | string |  | Parameter defines the type of a job, or a subcategory of a service you have searched for. For example, if you search for "electrician", you can be more specific by adding a job_type (e.g. job_type=restore_power). Head…  |

## Details

This endpoint returns local service provider advertisements for specific geographic locations. Queries require a service type and a location customer identifier (CID). You can also look up individual business profiles using business identifiers.

### Use cases

- Analyze competitor advertising coverage for home service providers across specific cities.
- Monitor local service ratings and review counts for trade professionals in defined zip codes.
- Extract business phone numbers and active hours for service dispatch directories.
- Track ad availability for specific job subcategories like electrical repair or pipe clearing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/google/local-services" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "plumber", "data_cid": "11015544587839736290"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | Yes | Parameter defines the service you want to search for. Head to the [Google local services queries page](https://serpapi.com/google-local-services-queries) for a full list of supported Google local services queries. |
| `data_cid` | string | Yes | Parameter defines the Google CID (customer identifier) of a place. This parameter can be found in [Google Maps API](https://serpapi.com/google-maps-api) local results, as well as in [Google Search API](https://serpapi.com/search-api) and [Google Local API](https://serpapi.com/google-local-api) local results under the name of place_id. You can also acquire it using [Google's CID converter](https://pleper.com/index.php?do=tools&sdo=cid_converter). Example CID for "New York, NY, USA": 14414772292044717666 **Using data_cid for specific business locations or streets may produce inconsistent results due to limitations on Google's side; we recommend using the city or district level instead.** **For places outside of the USA, set gl to the country of the place.** **Parameter should not be confused with cid as they are different parameters.** |
| `gl` | string | No | Parameter defines the country of the place in data_cid. It's a two-letter country code. (e.g., us for the United States (default), uk for United Kingdom, or ca for Canada). Supported countries: us, uk, ie, ca, de, at, ch, fr, be, es, and it. **Google returns empty results when gl doesn't match the country of the place.** |
| `hl` | string | No | Parameter defines the language to use for the Google Local Services search. It's a two or three-letter language code (e.g., en for English, es for Spanish, or fr for French), optionally followed by a two-letter or three-digit region code (e.g., en-gb for British English, or es-419 for Latin American Spanish). Head to the [Google languages page](https://serpapi.com/google-languages) for a full list of supported Google languages. **In Switzerland and Belgium, some businesses only advertise in one of the country's languages, so the language also selects the ads. For places in Switzerland (gl=ch), hl=fr returns ads in French, hl=it returns ads in Italian, and all other hl values return ads in German. For places in Belgium (gl=be), hl=fr returns ads in French, and all other hl values return ads in Dutch.** **When using place parameters, cid, bid and pid, the value of hl needs to be the same as in the search that returned the place.** |
| `job_type` | string | No | Parameter defines the type of a job, or a subcategory of a service you have searched for. For example, if you search for "electrician", you can be more specific by adding a job_type (e.g. job_type=restore_power). Head to the [Google local services job types page](https://serpapi.com/google-local-services-job-types) for a full list of supported Google local services job types. |
| `cid` | string | No | Parameter defines a unique ID of a place. The ID is available in our [Google Local Services API](https://serpapi.com/google-local-services-api) JSON response. **Parameter is required when accessing a specific business and should be used with bid and pid parameters.** **Parameter should not be confused with data_cid which corresponds to Google CID (customer identifier) of a place.** |
| `bid` | string | No | Parameter defines a unique ID of a place. The ID is available in our [Google Local Services API](https://serpapi.com/google-local-services-api) JSON response. **Parameter is required when accessing a specific business and should be used with cid and pid parameters.** |
| `pid` | string | No | Parameter defines a unique ID of a place. The ID is available in our [Google Local Services API](https://serpapi.com/google-local-services-api) JSON response. **Parameter is required when accessing a specific business and should be used with cid and bid parameters.** |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "error": "Google Local Services hasn't returned any results for this query. Check that the `gl` is the country of the place in `data_cid` (it defaults to `us`).",
  "search_information": {
    "local_ads_state": "Fully empty"
  },
  "search_metadata": {
    "created_at": "2026-12-28 03:50:31 UTC",
    "google_local_services_url": "https://www.google.com/_/AdsHomeservicesConsumerUi/data/batchexecute?hl=en",
    "id": "6b31dc87477874a2976ba5d5",
    "json_endpoint": "https://serpapi.com/searches/UQcU1g0RljtT_f9LXVo9euWAlbe-w5TEbGRhImJqKYE/6b31dc87477874a2976ba5d5.json",
    "markdown_endpoint": "https://serpapi.com/searches/UQcU1g0RljtT_f9LXVo9euWAlbe-w5TEbGRhImJqKYE/6b31dc87477874a2976ba5d5.md",
    "prettify_html_file": "https://serpapi.com/searches/UQcU1g0RljtT_f9LXVo9euWAlbe-w5TEbGRhImJqKYE/6b31dc87477874a2976ba5d5.prettify",
    "processed_at": "2026-12-28 03:50:31 UTC",
    "raw_html_file": "https://serpapi.com/searches/UQcU1g0RljtT_f9LXVo9euWAlbe-w5TEbGRhImJqKYE/6b31dc87477874a2976ba5d5.html",
    "status": "Success",
    "total_time_taken": 1.9
  },
  "search_parameters": {
    "data_cid": "11015544587839736290",
    "engine": "google_local_services",
    "hl": "en",
    "q": "plumber"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `error` | Error message explaining why results were not returned for the request. |
| `search_information.local_ads_state` | Indicator describing the availability state of local ads for the query. |
| `search_metadata.id` | Unique search query identifier. |
| `search_metadata.status` | Execution status of the query. |
| `search_metadata.total_time_taken` | Total duration of the search request in seconds. |
| `search_parameters.data_cid` | Customer identifier of the location queried. |
| `search_parameters.q` | Service trade or query term submitted in the search. |
| `search_parameters.hl` | Language code applied to the search results. |

### Notes

- The country parameter (gl) must match the country of the data_cid location, or the response returns empty results.
- Using data_cid at the city or district level yields more consistent results than targeting specific street addresses.
- To access a specific business profile, supply cid, bid, and pid together with matching language (hl) settings.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/google/local-services.json`](../../../catalog/models/google/local-services.json) · Store page: https://www.sandbase.ai/model/google/local-services
