# ReclameAQUI Company and Complaint Search API: pricing, parameters and code examples

`reclameaqui/search` · data API · ReclameAQUI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/reclameaqui.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=reclameaqui%2Fsearch#inspect)

**Price:** $0.01 per call · **Modes:** sync

Search ReclameAQUI for Brazilian company profiles and customer complaints using keywords, company names, or identifiers. Retrieve customer service reputation ratings, resolution metrics, and category classifications.

## Pricing

- **$0.01 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=reclameaqui%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=reclameaqui%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "reclameaqui/search", "q": "assistcard"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('reclameaqui/search', {'q': 'assistcard'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("reclameaqui/search", {
  "q": "assistcard"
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
	result, err := c.Run(ctx, "reclameaqui/search", sandbase.Params{
		"q": "assistcard",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/reclameaqui/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Parameter defines the query you want to search: the name, website, or CNPJ of a company on the companies tab (e.g., assistcard), or words of the complaints on the complaints tab (e.g., reembolso). ReclameAQUI's…  |
| `tab` | string |  | Parameter defines the tab of the results, like the tabs of ReclameAQUI's search page. The filters of the other tab are ignored. Available options: companies - Companies (default) complaints - Complaints  |
| `city` | string |  | Parameter defines the city of the companies (e.g., Curitiba). ReclameAQUI ignores its capitals and accents, but doesn't match it exactly: companies of other cities can be returned, so check location. Only for the…  |
| `page` | string |  | Parameter defines the page number of the complaints (e.g., 1 (default) is the first page of results, 2 is the 2nd page of results, etc.). Each page has up to 10 complaints, and ReclameAQUI serves up to 50 pages,…  |
| `state` | string |  | Parameter defines the state of the companies, with its two letters (e.g., SP, RJ). AC - Acre AL - Alagoas AP - Amapá AM - Amazonas BA - Bahia CE - Ceará DF - Distrito Federal ES - Espírito Santo GO - Goiás MA -…  |
| `company` | string |  | Parameter defines the ID of the company that the complaints are about, from the company_id of a company or of a complaint, or from the value of the Companies options of filters (with include_filters set to true) (e.g.,…  |
| `problem` | string |  | Parameter defines the ID of the problem of the complaints, from the value of the Problems options of filters (with include_filters set to true) (e.g., 0000000000000128). Only for the complaints tab.  |
| `product` | string |  | Parameter defines the ID of the product or service of the complaints, from the value of the Products options of filters (with include_filters set to true) (e.g., 0000000000000919). Only for the complaints tab.  |
| `segment` | string |  | Parameter defines the segment of the companies: the shortname of one of ReclameAQUI's segments or sub-segments (e.g., bancos-e-financeiras, bancos-digitais). A company has the shortname of its segment in…  |
| `category` | string |  | Parameter defines the ID of the category of the complaints, from the value of the Categories options of filters (with include_filters set to true) (e.g., 0000000000000175). Only for the complaints tab.  |
| `verified` | string |  | Show only the companies that ReclameAQUI shows as verified (Verificada). Only for the companies tab.  |
| `reputation` | string |  | Parameter defines the reputations of the companies: one or more of the values below, separated by commas (e.g., RA1000,GREAT). Only for the companies tab. RA1000 - RA1000 GREAT - Ótima GOOD - Boa REGULAR - Regular BAD…  |
| `include_filters` | string |  | Parameter defines whether the complaints tab includes company, category, problem, and product options in filters. Set it to true to get the IDs for company, category, problem, and product. By default (false), searches…  |
| `response_status` | string |  | Parameter defines whether the company has answered the complaints, like the *Status de resposta* filter of ReclameAQUI. The status of a complaint is the one that ReclameAQUI's cards show, and a consumer can rate a…  |

## Details

This endpoint queries ReclameAQUI to retrieve profiles of registered businesses and consumer complaints. Users provide search terms such as company names, websites, or complaint keywords along with an optional tab selection. The output includes reputation statuses, resolution percentages, geographic locations, and industry segments.

### Use cases

- Assess consumer trust and response metrics for Brazilian business partners.
- Monitor competitor complaint volumes and resolution rates across market segments.
- Track brand sentiment and recurring service problems reported by customers.
- Verify company registration status and official profile links on ReclameAQUI.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/reclameaqui/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "assistcard", "tab": "companies"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | Yes | Parameter defines the query you want to search: the name, website, or CNPJ of a company on the companies tab (e.g., assistcard), or words of the complaints on the complaints tab (e.g., reembolso). ReclameAQUI's complaints are in Portuguese, and its complaint search doesn't accept /, \, or %. |
| `tab` | string | No | Parameter defines the tab of the results, like the tabs of ReclameAQUI's search page. The filters of the other tab are ignored. Available options: companies - Companies (default) complaints - Complaints |
| `reputation` | string | No | Parameter defines the reputations of the companies: one or more of the values below, separated by commas (e.g., RA1000,GREAT). Only for the companies tab. RA1000 - RA1000 GREAT - Ótima GOOD - Boa REGULAR - Regular BAD - Ruim NOT_RECOMMENDED - Não recomendada SUSPENDED - Suspensa UNDER_REVIEW - Em análise NO_INDEX - Sem reputação |
| `verified` | string | No | Show only the companies that ReclameAQUI shows as verified (Verificada). Only for the companies tab. |
| `state` | string | No | Parameter defines the state of the companies, with its two letters (e.g., SP, RJ). AC - Acre AL - Alagoas AP - Amapá AM - Amazonas BA - Bahia CE - Ceará DF - Distrito Federal ES - Espírito Santo GO - Goiás MA - Maranhão MT - Mato Grosso MS - Mato Grosso do Sul MG - Minas Gerais PA - Pará PB - Paraíba PR - Paraná PE - Pernambuco PI - Piauí RJ - Rio de Janeiro RN - Rio Grande do Norte RS - Rio Grande do Sul RO - Rondônia RR - Roraima SC - Santa Catarina SP - São Paulo SE - Sergipe TO - Tocantins Only for the companies tab. |
| `city` | string | No | Parameter defines the city of the companies (e.g., Curitiba). ReclameAQUI ignores its capitals and accents, but doesn't match it exactly: companies of other cities can be returned, so check location. Only for the companies tab. |
| `segment` | string | No | Parameter defines the segment of the companies: the shortname of one of ReclameAQUI's segments or sub-segments (e.g., bancos-e-financeiras, bancos-digitais). A company has the shortname of its segment in segment_shortname. Head to the [ReclameAQUI segments page](https://serpapi.com/reclameaqui-segments) for a full list of the segments and sub-segments. Only for the companies tab. |
| `company` | string | No | Parameter defines the ID of the company that the complaints are about, from the company_id of a company or of a complaint, or from the value of the Companies options of filters (with include_filters set to true) (e.g., 29260). Only for the complaints tab. |
| `category` | string | No | Parameter defines the ID of the category of the complaints, from the value of the Categories options of filters (with include_filters set to true) (e.g., 0000000000000175). Only for the complaints tab. |
| `problem` | string | No | Parameter defines the ID of the problem of the complaints, from the value of the Problems options of filters (with include_filters set to true) (e.g., 0000000000000128). Only for the complaints tab. |
| `product` | string | No | Parameter defines the ID of the product or service of the complaints, from the value of the Products options of filters (with include_filters set to true) (e.g., 0000000000000919). Only for the complaints tab. |
| `response_status` | string | No | Parameter defines whether the company has answered the complaints, like the *Status de resposta* filter of ReclameAQUI. The status of a complaint is the one that ReclameAQUI's cards show, and a consumer can rate a complaint that the company hasn't answered, so some complaints returned for unanswered have the status Solved or Not solved, and some Answered. Only for the complaints tab. Available options: answered - Answered unanswered - Unanswered |
| `include_filters` | string | No | Parameter defines whether the complaints tab includes company, category, problem, and product options in filters. Set it to true to get the IDs for company, category, problem, and product. By default (false), searches with matches include only the Tab filter. |
| `page` | string | No | Parameter defines the page number of the complaints (e.g., 1 (default) is the first page of results, 2 is the 2nd page of results, etc.). Each page has up to 10 complaints, and ReclameAQUI serves up to 50 pages, whatever total_results says. The companies tab has up to 50 companies and no pages. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "companies": [
    {
      "company_id": "29260",
      "complaints": 233,
      "link": "https://www.reclameaqui.com.br/empresa/assistcard/",
      "location": "São Paulo, SP",
      "logo": "https://raichu-uploads.s3.amazonaws.com/companypageconfiguration_23ad772c-82a6-4c91-898d-437760b08f23.png",
      "member_since": "2011-07-07",
      "name": "ASSIST CARD",
      "reputation": "Ótima",
      "reputation_score": 8.4,
      "reputation_status": "great",
      "segment": "Seguros Viagem",
      "segment_shortname": "seguro-viagem",
      "shortname": "assistcard",
      "solved_rate": 89.0,
      "website": "assistcard.com"
    }
  ],
  "filters": [
    {
      "name": "Tab",
      "options": [
        {
          "name": "Companies",
          "selected": true,
          "serpapi_link": "https://serpapi.com/search.json?engine=reclameaqui&q=assistcard&tab=companies",
          "value": "companies"
        }
      ]
    }
  ],
  "search_information": {
    "total_results": 7
  },
  "search_metadata": {
    "created_at": "2026-12-28 03:50:35 UTC",
    "id": "6b31dc8b98cf6548e57ca65c",
    "json_endpoint": "https://serpapi.com/searches/hwdTnUraoRXTZVEnu0yBq7TujP-0-46FXLCkWrfi--o/6b31dc8b98cf6548e57ca65c.json",
    "markdown_endpoint": "https://serpapi.com/searches/hwdTnUraoRXTZVEnu0yBq7TujP-0-46FXLCkWrfi--o/6b31dc8b98cf6548e57ca65c.md",
    "prettify_html_file": "https://serpapi.com/searches/hwdTnUraoRXTZVEnu0yBq7TujP-0-46FXLCkWrfi--o/6b31dc8b98cf6548e57ca65c.prettify",
    "processed_at": "2026-12-28 03:50:35 UTC",
    "raw_html_file": "https://serpapi.com/searches/hwdTnUraoRXTZVEnu0yBq7TujP-0-46FXLCkWrfi--o/6b31dc8b98cf6548e57ca65c.html",
    "reclameaqui_url": "https://www.reclameaqui.com.br/busca/?q=assistcard",
    "status": "Success",
    "total_time_taken": 0.21
  },
  "search_parameters": {
    "engine": "reclameaqui",
    "q": "assistcard",
    "tab": "companies"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `companies[].company_id` | Unique alphanumeric identifier assigned to the company profile. |
| `companies[].name` | Registered display name of the company. |
| `companies[].reputation` | Text label representing the current reputation tier on ReclameAQUI. |
| `companies[].reputation_score` | Numerical customer satisfaction score on a scale up to 10. |
| `companies[].solved_rate` | Percentage of logged consumer complaints marked as resolved. |
| `companies[].complaints` | Total count of complaints associated with the company profile. |
| `companies[].location` | City and state where the company is registered. |
| `companies[].segment` | Industry classification assigned to the business. |
| `search_information.total_results` | Total number of matching results returned for the query. |

### Notes

- The tab parameter controls whether results target company profiles or individual complaints.
- Company filters such as reputation, state, city, and segment apply exclusively when tab is set to companies.
- Complaint search queries do not accept slash, backslash, or percent characters.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/reclameaqui/search.json`](../../../catalog/models/reclameaqui/search.json) · Store page: https://www.sandbase.ai/model/reclameaqui/search
