# Visor Listings Search API: pricing, parameters and code examples

`visor/listings-search` · data API · Visor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/visor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=visor%2Flistings-search#inspect)

**Price:** variable (reference: $0.2) · **Modes:** sync

Search one page of US dealer listings (base fields).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.2)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=visor%2Flistings-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=visor%2Flistings-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "visor/listings-search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('visor/listings-search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("visor/listings-search", {});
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
	result, err := c.Run(ctx, "visor/listings-search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/visor/listings-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `vin` | string |  | Exact VINs, comma-separated or repeated, up to 100. Returns the listings for those VINs in one request; use it instead of one vin_pattern search or VIN lookup per VIN.  |
| `bbox` | string |  | Map viewport as west,south,east,north. Cannot be combined with radius. Maximum diagonal is 1000 miles.  |
| `make` | string |  | Comma-separated make names or slugs, for example toyota,honda. OpenSpec-backed listings also match ignoring case, spacing, punctuation, and ®/™ (TRD Off Road matches TRD Off-Road); never by prefix or spelling. A value…  |
| `sort` | string |  | Sort order. Use field names with optional - for descending, for example price or -price. Defaults to days_on_market (newest listings first) for active listings and to most recently sold first for sold listings.…  |
| `trim` | string |  | Comma-separated trim names. OpenSpec-backed listings also match ignoring case, spacing, punctuation, and ®/™ (TRD Off Road matches TRD Off-Road); never by prefix or spelling. A value that matches nothing returns…  |
| `year` | string |  | Comma-separated model years, for example 2023,2024.  |
| `doors` | string |  | Comma-separated door count integers.  |
| `limit` | number |  | Page size. Defaults to 50; maximum 100.  |
| `state` | string |  | Comma-separated two-letter dealer states, for example CA,TX. Values: GET /v1/facets?facets=state.  |
| `engine` | string |  | Comma-separated engine descriptions. Values: GET /v1/facets?facets=engine.  |
| `fields` | string |  | Comma-separated public listing summary fields to return. This controls response projection only; filter-only parameters do not belong in fields. id and vin are always returned. Use default to include the default…  |
| `offset` | number |  | Zero-based page offset. Defaults to 0.  |
| `radius` | number |  | Maximum distance from the search origin, in miles. Requires postal_code or latitude and longitude. Maximum 500.  |
| `version` | string |  | Comma-separated vehicle version values. OpenSpec-backed listings also match ignoring case, spacing, punctuation, and ®/™ (TRD Off Road matches TRD Off-Road); never by prefix or spelling. A value that matches nothing…  |
| `features` | string |  | Comma-separated feature tokens. Values: GET /v1/facets?facets=features.  |
| `latitude` | number |  | Search origin latitude for sort=distance, distance_miles, and radius filtering.  |
| `max_msrp` | number |  | Maximum combined MSRP in whole dollars.  |
| `min_msrp` | number |  | Minimum combined MSRP in whole dollars.  |
| `spec_ref` | string |  | Comma-separated OpenSpec refs, for example us/ford/f_150/2026/lariat. Matches listings whose spec_ref is a ref or sits below it, at any depth from us to a full configuration; a ref never matches across a segment, so…  |
| `upfitter` | string |  | Comma-separated post-production upfitter ids; matches listings carrying any of them. Factory editions such as the Shelby GT500, the Mustang RTR package, or the AT4X AEV Edition are trims or options, not upfitters.…  |
| `body_type` | string |  | Comma-separated body types. Values: GET /v1/facets?facets=body_type.  |
| `cylinders` | string |  | Comma-separated cylinder count integers.  |
| `dealer_id` | string |  | Comma-separated dealer UUIDs. Accepts up to 50 dealer IDs and uses dealer-filtered listing metering. Values: GET /v1/facets?facets=dealer_id.  |
| `fuel_type` | string |  | Comma-separated fuel type values, case-insensitive: Gas only, Hybrid, Diesel, Full Electric, Plug-in Hybrid, Flex-fuel, Biodiesel, Fuel Cell Electric, Natural Gas (CNG), LPG, Other.  |
| `longitude` | number |  | Search origin longitude for sort=distance, distance_miles, and radius filtering.  |
| `max_price` | number |  | Maximum listed price in whole dollars.  |
| `min_price` | number |  | Minimum listed price in whole dollars.  |
| `drivetrain` | string |  | Comma-separated drivetrain values, case-insensitive: AWD, FWD, 4WD, RWD.  |
| `model_code` | string |  | Comma-separated manufacturer model codes. Values: GET /v1/facets?facets=model_code.  |
| `dealer_type` | string |  | Comma-separated dealer types: franchise, independent, or online.  |
| `max_mileage` | number |  | Maximum odometer mileage.  |
| `min_mileage` | number |  | Minimum odometer mileage.  |
| `model_param` | string |  | Comma-separated model names or slugs. Combine with make when possible for narrower results. OpenSpec-backed listings also match ignoring case, spacing, punctuation, and ®/™ (TRD Off Road matches TRD Off-Road); never by…  |
| `option_slug` | string |  | Comma-separated source-stable option slugs. Additive to options_packages; package-code semantics are unchanged.  |
| `postal_code` | string |  | US ZIP/postal search origin for sort=distance, distance_miles, and radius filtering.  |
| `price_basis` | string |  | Price that min_price, max_price, and price sorts use: advertised (default, price) or selected (selected_price).  |
| `vin_pattern` | string |  | Comma-separated VIN masks, up to 10 distinct patterns. VIN characters match themselves, ? matches one VIN position, and * is allowed only at the end. Short masks are treated as prefixes, for example 1HG or 1HGCM826*.  |
| `exclude_make` | string |  | Comma-separated makes to exclude. Values: GET /v1/facets?facets=make.  |
| `exclude_trim` | string |  | Comma-separated trims to exclude. Values: GET /v1/facets?facets=trim.  |
| `exclude_year` | string |  | Comma-separated model years to exclude.  |
| `include_fees` | string |  | Whether selected_price counts dealer fees; default true.  |
| `listed_after` | string |  | Return listings first observed by Visor on or after this ISO 8601 timestamp with timezone, for example 2026-06-28T15:30:00Z, or YYYY-MM-DD date (the start of that day in UTC).  |
| `previous_use` | string |  | Comma-separated previous uses: personal, lease, rental, fleet, commercial, loaner, demo, unknown. loaner and demo are a dealer's service loaner or demonstrator; unknown means neither the listing nor the vehicle history…  |
| `title_status` | string |  | Comma-separated title statuses: clean, unknown, lemon, salvage, rebuilt, flood_fire_hail, odometer, branded. unknown means neither the vehicle history report nor the listing states a title. Without title_status,…  |
| `transmission` | string |  | Comma-separated transmission values, case-insensitive: Automatic, CVT, Manual.  |
| `exclude_model` | string |  | Comma-separated models to exclude. Values: GET /v1/facets?facets=model.  |
| `exclude_state` | string |  | Comma-separated dealer states to exclude. Values: GET /v1/facets?facets=state.  |
| `paint_program` | string |  | Comma-separated custom-paint programs of the served exterior paint, such as BMW Individual, Mercedes designo or Porsche Paint to Sample, case-insensitive: bmw_individual, porsche_paint_to_sample,…  |
| `snapshot_date` | string |  | Historical active-inventory snapshot date in YYYY-MM-DD format. Cannot be combined with sold inventory filters.  |
| `certifier_type` | string |  | Comma-separated certifier types: manufacturer, dealer, unknown. Matches certified listings certified by any of them; with certification_program too, a listing matching either matches. Other selected inventory_type…  |
| `exclude_engine` | string |  | Comma-separated engine descriptions to exclude. Values: GET /v1/facets?facets=engine.  |
| `exterior_color` | string |  | Comma-separated exterior color values. Values: GET /v1/facets?facets=exterior_color.  |
| `interior_color` | string |  | Comma-separated interior color values. Values: GET /v1/facets?facets=interior_color.  |
| `inventory_type` | string |  | Comma-separated inventory classes: new, used, certified. cpo is accepted as an alias for certified.  |
| `dealer_group_id` | string |  | Comma-separated dealer-group IDs. Matches listings at any current member location, accepts up to 50 group IDs, and uses dealer-filtered listing metering.  |
| `exclude_version` | string |  | Comma-separated vehicle versions to exclude. Values: GET /v1/facets?facets=version.  |
| `include_add_ons` | string |  | Whether selected_price counts dealer add-ons; default true.  |
| `original_market` | string |  | Comma-separated original markets read from the window sticker, case-insensitive: us, canada.  |
| `powertrain_type` | string |  | Comma-separated powertrain type values, case-insensitive: Combustion, HEV, MHEV, BEV, PHEV, FCEV, EREV.  |
| `assembly_country` | string |  | Comma-separated assembly country values. Values: GET /v1/facets?facets=assembly_country.  |
| `exclude_features` | string |  | Comma-separated feature tokens to exclude. Values: GET /v1/facets?facets=features.  |
| `exclude_upfitter` | string |  | Comma-separated upfitter ids to exclude: aev, airstream, american_luxury_coach, ams_vans, armored, brabus, braunability, callaway, dinan, driverge, explorer_van, fox_factory, fr_conversions, freedom_motors,…  |
| `inventory_status` | string |  | Inventory mode. active is the default; sold searches historical sold inventory (note: sold can include cars on hold at retailers such as CarMax).  |
| `options_packages` | string |  | Comma-separated manufacturer option/package codes. Values: GET /v1/facets?facets=options_packages.  |
| `seating_capacity` | string |  | Comma-separated seating capacity integers.  |
| `sold_within_days` | number |  | Positive integer day window for sold inventory, for example 30. Cannot be combined with snapshot_date.  |
| `assembly_location` | string |  | Pipe-separated assembly locations. Uses \| because locations often contain commas. Values: GET /v1/facets?facets=assembly_location.  |
| `exclude_body_type` | string |  | Comma-separated body types to exclude. Values: GET /v1/facets?facets=body_type.  |
| `exclude_dealer_id` | string |  | Comma-separated dealer UUIDs to exclude. Accepts up to 50 dealer IDs; exclusion-only searches use market-wide listing metering. Values: GET /v1/facets?facets=dealer_id.  |
| `exclude_fuel_type` | string |  | Comma-separated fuel types to exclude, case-insensitive: Gas only, Hybrid, Diesel, Full Electric, Plug-in Hybrid, Flex-fuel, Biodiesel, Fuel Cell Electric, Natural Gas (CNG), LPG, Other.  |
| `exclude_drivetrain` | string |  | Comma-separated drivetrain values to exclude, case-insensitive: AWD, FWD, 4WD, RWD.  |
| `include_incentives` | string |  | Whether selected_price counts incentives every buyer gets; default true.  |
| `max_days_on_market` | number |  | Maximum days on market.  |
| `min_days_on_market` | number |  | Minimum days on market.  |
| `availability_status` | string |  | Comma-separated availability statuses: stock, transit, build.  |
| `base_exterior_color` | string |  | Comma-separated normalized exterior color values (Tan also matches Beige, Burgundy also matches Red), case-insensitive: Black, White, Silver, Gray, Red, Blue, Green, Yellow, Orange, Brown, Tan, Beige, Gold, Purple,…  |
| `base_interior_color` | string |  | Comma-separated normalized interior color values (Tan also matches Beige, Burgundy also matches Red), case-insensitive: Black, White, Silver, Gray, Red, Blue, Green, Yellow, Orange, Brown, Tan, Beige, Gold, Purple,…  |
| `exclude_dealer_type` | string |  | Comma-separated dealer types to exclude: franchise, independent, or online. Listings with no dealer type are kept.  |
| `exclude_option_slug` | string |  | Comma-separated source-stable option slugs to exclude.  |
| `exclude_previous_use` | string |  | Comma-separated previous uses to exclude: personal, lease, rental, fleet, commercial, loaner, demo, unknown. For example, rental,fleet leaves out former rental and fleet vehicles; listings with no stated use are kept.…  |
| `exclude_transmission` | string |  | Comma-separated transmission values to exclude, case-insensitive: Automatic, CVT, Manual.  |
| `certification_program` | string |  | Comma-separated certified pre-owned program ids such as toyota_tcuv_gold_certified. Matches certified listings in any of them; with certifier_type too, a listing matching either matches. Other selected inventory_type…  |
| `exclude_paint_program` | string |  | Comma-separated custom-paint programs to exclude (listings whose paint belongs to no program are kept), case-insensitive: bmw_individual, porsche_paint_to_sample, porsche_paint_to_sample_plus, audi_exclusive,…  |
| `exclude_exterior_color` | string |  | Comma-separated exterior colors to exclude. Values: GET /v1/facets?facets=exterior_color.  |
| `exclude_interior_color` | string |  | Comma-separated interior colors to exclude. Values: GET /v1/facets?facets=interior_color.  |
| `exclude_inventory_type` | string |  | Comma-separated inventory classes to exclude: new, used, certified. cpo is accepted as an alias for certified.  |
| `exclude_dealer_group_id` | string |  | Comma-separated dealer-group IDs whose current member locations should be excluded. Accepts up to 50 group IDs; exclusion-only searches use market-wide listing metering.  |
| `exclude_original_market` | string |  | Comma-separated original markets to exclude (listings with no known original market are kept), case-insensitive: us, canada.  |
| `exclude_powertrain_type` | string |  | Comma-separated powertrain types to exclude, case-insensitive: Combustion, HEV, MHEV, BEV, PHEV, FCEV, EREV.  |
| `exclude_assembly_country` | string |  | Comma-separated assembly countries to exclude. Values: GET /v1/facets?facets=assembly_country.  |
| `exclude_options_packages` | string |  | Comma-separated manufacturer option/package codes to exclude. Values: GET /v1/facets?facets=options_packages.  |
| `exclude_assembly_location` | string |  | Pipe-separated assembly locations to exclude. Uses \| because locations often contain commas. Values: GET /v1/facets?facets=assembly_location.  |
| `exclude_base_exterior_color` | string |  | Comma-separated normalized exterior colors to exclude (Tan also matches Beige, Burgundy also matches Red), case-insensitive: Black, White, Silver, Gray, Red, Blue, Green, Yellow, Orange, Brown, Tan, Beige, Gold,…  |
| `exclude_base_interior_color` | string |  | Comma-separated normalized interior colors to exclude (Tan also matches Beige, Burgundy also matches Red), case-insensitive: Black, White, Silver, Gray, Red, Blue, Green, Yellow, Orange, Brown, Tan, Beige, Gold,…  |

## Details

Returns paginated summary records of US dealer vehicle listings, where each unique VIN appears once. It accepts filtering parameters such as vehicle make, model, trim, year, state, and OpenSpec references, as well as pagination and sorting controls. By default, it excludes branded titles unless specifically requested.

### Use cases

- Search active dealer inventory across specific US states, makes, and models.
- Sort vehicle listings by days on market or discount from MSRP.
- Retrieve historical sold inventory records to analyze used car transaction patterns.
- Monitor dealer-level vehicle pricing and fee disclosure breakdowns.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/visor/listings-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Page size. Defaults to 50; maximum 100. |
| `offset` | number | No | Zero-based page offset. Defaults to 0. |
| `sort` | string | No | Sort order. Use field names with optional - for descending, for example price or -price. Defaults to days_on_market (newest listings first) for active listings and to most recently sold first for sold listings. listed_at sorts by the first time Visor observed the listing. discount (or discount_from_msrp) returns best discount from MSRP first. distance (or distance_miles) requires postal_code or latitude and longitude. sold_date requires sold inventory. |
| `fields` | string | No | Comma-separated public listing summary fields to return. This controls response projection only; filter-only parameters do not belong in fields. id and vin are always returned. Use default to include the default listing summary fieldset plus selected extras. Unknown fields are rejected. Supported fields: default, id, vin, year, make, model, trim, version, body_type, drivetrain, fuel_type, powertrain_type, transmission, engine, cylinders, doors, seating_capacity, exterior_color, interior_color, base_exterior_color, base_interior_color, spec_source, spec_ref, original_market, paint_program, model_code, assembly_location, window_sticker_verified, base_msrp, msrp, discount_from_msrp, price, price_with_fees, selected_price, fee_disclosure, estimated_dealer_fees, miles, days_on_market, listed_at, last_checked_at, status, inventory_status, availability_status, inventory_type, title_status, certification, previous_use, stock_number, vdp_url, sold_date, dealer_id, dealer_name, dealer_type, dealer_phone, dealer_website, city, state, postal_code, latitude, longitude, distance_miles, photo_urls, features, upfitters, options_packages. |
| `make` | string | No | Comma-separated make names or slugs, for example toyota,honda. OpenSpec-backed listings also match ignoring case, spacing, punctuation, and ®/™ (TRD Off Road matches TRD Off-Road); never by prefix or spelling. A value that matches nothing returns meta.warnings with suggested spec_refs. Values: GET /v1/facets?facets=make. |
| `model_param` | string | No | Comma-separated model names or slugs. Combine with make when possible for narrower results. OpenSpec-backed listings also match ignoring case, spacing, punctuation, and ®/™ (TRD Off Road matches TRD Off-Road); never by prefix or spelling. A value that matches nothing returns meta.warnings with suggested spec_refs. Values: GET /v1/facets?facets=model. |
| `model_code` | string | No | Comma-separated manufacturer model codes. Values: GET /v1/facets?facets=model_code. |
| `trim` | string | No | Comma-separated trim names. OpenSpec-backed listings also match ignoring case, spacing, punctuation, and ®/™ (TRD Off Road matches TRD Off-Road); never by prefix or spelling. A value that matches nothing returns meta.warnings with suggested spec_refs. Values: GET /v1/facets?facets=trim. |
| `year` | string | No | Comma-separated model years, for example 2023,2024. |
| `spec_ref` | string | No | Comma-separated OpenSpec refs, for example us/ford/f_150/2026/lariat. Matches listings whose spec_ref is a ref or sits below it, at any depth from us to a full configuration; a ref never matches across a segment, so us/ford/f_150 does not match f_150_lightning. Take refs from spec_ref response fields or facets=spec_ref buckets rather than building them from names. Malformed refs return 400; legacy-source listings never match. Not available with snapshot_date. Values: GET /v1/facets?facets=spec_ref. |
| `state` | string | No | Comma-separated two-letter dealer states, for example CA,TX. Values: GET /v1/facets?facets=state. |
| `dealer_id` | string | No | Comma-separated dealer UUIDs. Accepts up to 50 dealer IDs and uses dealer-filtered listing metering. Values: GET /v1/facets?facets=dealer_id. |
| `dealer_group_id` | string | No | Comma-separated dealer-group IDs. Matches listings at any current member location, accepts up to 50 group IDs, and uses dealer-filtered listing metering. |
| `dealer_type` | string | No | Comma-separated dealer types: franchise, independent, or online. |
| `availability_status` | string | No | Comma-separated availability statuses: stock, transit, build. |
| `inventory_type` | string | No | Comma-separated inventory classes: new, used, certified. cpo is accepted as an alias for certified. |
| `body_type` | string | No | Comma-separated body types. Values: GET /v1/facets?facets=body_type. |
| `transmission` | string | No | Comma-separated transmission values, case-insensitive: Automatic, CVT, Manual. |
| `drivetrain` | string | No | Comma-separated drivetrain values, case-insensitive: AWD, FWD, 4WD, RWD. |
| `assembly_location` | string | No | Pipe-separated assembly locations. Uses / because locations often contain commas. Values: GET /v1/facets?facets=assembly_location. |
| `assembly_country` | string | No | Comma-separated assembly country values. Values: GET /v1/facets?facets=assembly_country. |
| `original_market` | string | No | Comma-separated original markets read from the window sticker, case-insensitive: us, canada. |
| `fuel_type` | string | No | Comma-separated fuel type values, case-insensitive: Gas only, Hybrid, Diesel, Full Electric, Plug-in Hybrid, Flex-fuel, Biodiesel, Fuel Cell Electric, Natural Gas (CNG), LPG, Other. |
| `powertrain_type` | string | No | Comma-separated powertrain type values, case-insensitive: Combustion, HEV, MHEV, BEV, PHEV, FCEV, EREV. |
| `engine` | string | No | Comma-separated engine descriptions. Values: GET /v1/facets?facets=engine. |
| `version` | string | No | Comma-separated vehicle version values. OpenSpec-backed listings also match ignoring case, spacing, punctuation, and ®/™ (TRD Off Road matches TRD Off-Road); never by prefix or spelling. A value that matches nothing returns meta.warnings with suggested spec_refs. Values: GET /v1/facets?facets=version. |
| `exterior_color` | string | No | Comma-separated exterior color values. Values: GET /v1/facets?facets=exterior_color. |
| `interior_color` | string | No | Comma-separated interior color values. Values: GET /v1/facets?facets=interior_color. |
| `base_exterior_color` | string | No | Comma-separated normalized exterior color values (Tan also matches Beige, Burgundy also matches Red), case-insensitive: Black, White, Silver, Gray, Red, Blue, Green, Yellow, Orange, Brown, Tan, Beige, Gold, Purple, Burgundy. |
| `base_interior_color` | string | No | Comma-separated normalized interior color values (Tan also matches Beige, Burgundy also matches Red), case-insensitive: Black, White, Silver, Gray, Red, Blue, Green, Yellow, Orange, Brown, Tan, Beige, Gold, Purple, Burgundy. |
| `paint_program` | string | No | Comma-separated custom-paint programs of the served exterior paint, such as BMW Individual, Mercedes designo or Porsche Paint to Sample, case-insensitive: bmw_individual, porsche_paint_to_sample, porsche_paint_to_sample_plus, audi_exclusive, mercedes_designo, lexus_takumi, range_rover_sv_bespoke, lincoln_black_label, bentley_mulliner, lamborghini_ad_personam, mclaren_mso. |
| `seating_capacity` | string | No | Comma-separated seating capacity integers. |
| `cylinders` | string | No | Comma-separated cylinder count integers. |
| `doors` | string | No | Comma-separated door count integers. |
| `options_packages` | string | No | Comma-separated manufacturer option/package codes. Values: GET /v1/facets?facets=options_packages. |
| `option_slug` | string | No | Comma-separated source-stable option slugs. Additive to options_packages; package-code semantics are unchanged. |
| `exclude_option_slug` | string | No | Comma-separated source-stable option slugs to exclude. |
| `features` | string | No | Comma-separated feature tokens. Values: GET /v1/facets?facets=features. |
| `upfitter` | string | No | Comma-separated post-production upfitter ids; matches listings carrying any of them. Factory editions such as the Shelby GT500, the Mustang RTR package, or the AT4X AEV Edition are trims or options, not upfitters. Values: aev (AEV), airstream (Airstream), american_luxury_coach (American Luxury Coach), ams_vans (AMS Vans), armored (Armored (B4-B7)), brabus (Brabus), braunability (BraunAbility), callaway (Callaway), dinan (Dinan), driverge (Driverge), explorer_van (Explorer Van), fox_factory (Fox Factory), fr_conversions (FR Conversions), freedom_motors (Freedom Motors), harley_davidson (Harley-Davidson Edition), hennessey (Hennessey), lingenfelter (Lingenfelter), mansory (Mansory), midwest_automotive (Midwest Automotive Designs), ogv (OGV Luxury Coach), overfinch (Overfinch), revability (RevAbility), rocky_ridge (Rocky Ridge), rollx (Rollx Vans), roush (Roush), rtr (RTR), saleen (Saleen), sca_black_widow (Black Widow (SCA Performance)), shelby_american (Shelby American), sherrod (Sherrod), singer (Singer), storyteller (Storyteller Overland), tempest (Tempest), tuscany (Tuscany), urban_automotive (Urban Automotive), vmi (VMI), waldoch (Waldoch), winnebago (Winnebago). |
| `title_status` | string | No | Comma-separated title statuses: clean, unknown, lemon, salvage, rebuilt, flood_fire_hail, odometer, branded. unknown means neither the vehicle history report nor the listing states a title. Without title_status, branded titles (every value except clean and unknown) are excluded; name branded values to include them. |
| `previous_use` | string | No | Comma-separated previous uses: personal, lease, rental, fleet, commercial, loaner, demo, unknown. loaner and demo are a dealer's service loaner or demonstrator; unknown means neither the listing nor the vehicle history report states a use. Matches listings with any of them. Not available with snapshot_date. |
| `certifier_type` | string | No | Comma-separated certifier types: manufacturer, dealer, unknown. Matches certified listings certified by any of them; with certification_program too, a listing matching either matches. Other selected inventory_type values are kept; without inventory_type only certified listings match. Not available with snapshot_date. |
| `certification_program` | string | No | Comma-separated certified pre-owned program ids such as toyota_tcuv_gold_certified. Matches certified listings in any of them; with certifier_type too, a listing matching either matches. Other selected inventory_type values are kept; without inventory_type only certified listings match. Not available with snapshot_date. Values: GET /v1/facets?facets=certification_program. |
| `vin` | string | No | Exact VINs, comma-separated or repeated, up to 100. Returns the listings for those VINs in one request; use it instead of one vin_pattern search or VIN lookup per VIN. |
| `vin_pattern` | string | No | Comma-separated VIN masks, up to 10 distinct patterns. VIN characters match themselves, ? matches one VIN position, and * is allowed only at the end. Short masks are treated as prefixes, for example 1HG or 1HGCM826*. |
| `exclude_make` | string | No | Comma-separated makes to exclude. Values: GET /v1/facets?facets=make. |
| `exclude_model` | string | No | Comma-separated models to exclude. Values: GET /v1/facets?facets=model. |
| `exclude_trim` | string | No | Comma-separated trims to exclude. Values: GET /v1/facets?facets=trim. |
| `exclude_year` | string | No | Comma-separated model years to exclude. |
| `exclude_state` | string | No | Comma-separated dealer states to exclude. Values: GET /v1/facets?facets=state. |
| `exclude_dealer_id` | string | No | Comma-separated dealer UUIDs to exclude. Accepts up to 50 dealer IDs; exclusion-only searches use market-wide listing metering. Values: GET /v1/facets?facets=dealer_id. |
| `exclude_dealer_group_id` | string | No | Comma-separated dealer-group IDs whose current member locations should be excluded. Accepts up to 50 group IDs; exclusion-only searches use market-wide listing metering. |
| `exclude_dealer_type` | string | No | Comma-separated dealer types to exclude: franchise, independent, or online. Listings with no dealer type are kept. |
| `exclude_inventory_type` | string | No | Comma-separated inventory classes to exclude: new, used, certified. cpo is accepted as an alias for certified. |
| `exclude_body_type` | string | No | Comma-separated body types to exclude. Values: GET /v1/facets?facets=body_type. |
| `exclude_transmission` | string | No | Comma-separated transmission values to exclude, case-insensitive: Automatic, CVT, Manual. |
| `exclude_drivetrain` | string | No | Comma-separated drivetrain values to exclude, case-insensitive: AWD, FWD, 4WD, RWD. |
| `exclude_version` | string | No | Comma-separated vehicle versions to exclude. Values: GET /v1/facets?facets=version. |
| `exclude_engine` | string | No | Comma-separated engine descriptions to exclude. Values: GET /v1/facets?facets=engine. |
| `exclude_assembly_location` | string | No | Pipe-separated assembly locations to exclude. Uses / because locations often contain commas. Values: GET /v1/facets?facets=assembly_location. |
| `exclude_assembly_country` | string | No | Comma-separated assembly countries to exclude. Values: GET /v1/facets?facets=assembly_country. |
| `exclude_original_market` | string | No | Comma-separated original markets to exclude (listings with no known original market are kept), case-insensitive: us, canada. |
| `exclude_exterior_color` | string | No | Comma-separated exterior colors to exclude. Values: GET /v1/facets?facets=exterior_color. |
| `exclude_interior_color` | string | No | Comma-separated interior colors to exclude. Values: GET /v1/facets?facets=interior_color. |
| `exclude_base_exterior_color` | string | No | Comma-separated normalized exterior colors to exclude (Tan also matches Beige, Burgundy also matches Red), case-insensitive: Black, White, Silver, Gray, Red, Blue, Green, Yellow, Orange, Brown, Tan, Beige, Gold, Purple, Burgundy. |
| `exclude_base_interior_color` | string | No | Comma-separated normalized interior colors to exclude (Tan also matches Beige, Burgundy also matches Red), case-insensitive: Black, White, Silver, Gray, Red, Blue, Green, Yellow, Orange, Brown, Tan, Beige, Gold, Purple, Burgundy. |
| `exclude_paint_program` | string | No | Comma-separated custom-paint programs to exclude (listings whose paint belongs to no program are kept), case-insensitive: bmw_individual, porsche_paint_to_sample, porsche_paint_to_sample_plus, audi_exclusive, mercedes_designo, lexus_takumi, range_rover_sv_bespoke, lincoln_black_label, bentley_mulliner, lamborghini_ad_personam, mclaren_mso. |
| `exclude_options_packages` | string | No | Comma-separated manufacturer option/package codes to exclude. Values: GET /v1/facets?facets=options_packages. |
| `exclude_features` | string | No | Comma-separated feature tokens to exclude. Values: GET /v1/facets?facets=features. |
| `exclude_previous_use` | string | No | Comma-separated previous uses to exclude: personal, lease, rental, fleet, commercial, loaner, demo, unknown. For example, rental,fleet leaves out former rental and fleet vehicles; listings with no stated use are kept. Not available with snapshot_date. |
| `exclude_upfitter` | string | No | Comma-separated upfitter ids to exclude: aev, airstream, american_luxury_coach, ams_vans, armored, brabus, braunability, callaway, dinan, driverge, explorer_van, fox_factory, fr_conversions, freedom_motors, harley_davidson, hennessey, lingenfelter, mansory, midwest_automotive, ogv, overfinch, revability, rocky_ridge, rollx, roush, rtr, saleen, sca_black_widow, shelby_american, sherrod, singer, storyteller, tempest, tuscany, urban_automotive, vmi, waldoch, winnebago. |
| `exclude_fuel_type` | string | No | Comma-separated fuel types to exclude, case-insensitive: Gas only, Hybrid, Diesel, Full Electric, Plug-in Hybrid, Flex-fuel, Biodiesel, Fuel Cell Electric, Natural Gas (CNG), LPG, Other. |
| `exclude_powertrain_type` | string | No | Comma-separated powertrain types to exclude, case-insensitive: Combustion, HEV, MHEV, BEV, PHEV, FCEV, EREV. |
| `inventory_status` | string | No | Inventory mode. active is the default; sold searches historical sold inventory (note: sold can include cars on hold at retailers such as CarMax). |
| `listed_after` | string | No | Return listings first observed by Visor on or after this ISO 8601 timestamp with timezone, for example 2026-06-28T15:30:00Z, or YYYY-MM-DD date (the start of that day in UTC). |
| `sold_within_days` | number | No | Positive integer day window for sold inventory, for example 30. Cannot be combined with snapshot_date. |
| `snapshot_date` | string | No | Historical active-inventory snapshot date in YYYY-MM-DD format. Cannot be combined with sold inventory filters. |
| `min_price` | number | No | Minimum listed price in whole dollars. |
| `max_price` | number | No | Maximum listed price in whole dollars. |
| `include_fees` | string | No | Whether selected_price counts dealer fees; default true. |
| `include_add_ons` | string | No | Whether selected_price counts dealer add-ons; default true. |
| `include_incentives` | string | No | Whether selected_price counts incentives every buyer gets; default true. |
| `price_basis` | string | No | Price that min_price, max_price, and price sorts use: advertised (default, price) or selected (selected_price). |
| `min_mileage` | number | No | Minimum odometer mileage. |
| `max_mileage` | number | No | Maximum odometer mileage. |
| `min_msrp` | number | No | Minimum combined MSRP in whole dollars. |
| `max_msrp` | number | No | Maximum combined MSRP in whole dollars. |
| `min_days_on_market` | number | No | Minimum days on market. |
| `max_days_on_market` | number | No | Maximum days on market. |
| `latitude` | number | No | Search origin latitude for sort=distance, distance_miles, and radius filtering. |
| `longitude` | number | No | Search origin longitude for sort=distance, distance_miles, and radius filtering. |
| `postal_code` | string | No | US ZIP/postal search origin for sort=distance, distance_miles, and radius filtering. |
| `radius` | number | No | Maximum distance from the search origin, in miles. Requires postal_code or latitude and longitude. Maximum 500. |
| `bbox` | string | No | Map viewport as west,south,east,north. Cannot be combined with radius. Maximum diagonal is 1000 miles. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": [
    {
      "city": "Lynnwood",
      "days_on_market": 0,
      "dealer_id": "2eae5043-3186-487d-89b8-bcdbdcb7f2ea",
      "dealer_name": "CarMax Lynnwood",
      "distance_miles": null,
      "estimated_dealer_fees": null,
      "fee_disclosure": "no_dealer_fees",
      "id": "00019bc41bd4f7b9f4e3bfa325f496dd",
      "inventory_status": "active",
      "inventory_type": "used",
      "latitude": 47.80542,
      "listed_at": "2026-12-28 00:15:01.000000",
      "longitude": -122.32618,
      "make": "Audi",
      "miles": 10449,
      "model": "Q5",
      "photo_urls": [
        "https://img2.carmax.com/assets/70288249/image/1.jpg?width=1600&height=1200"
      ],
      "postal_code": "98036",
      "price": 25998,
      "price_with_fees": 25998,
      "pricing": {
        "add_ons": 0,
        "advertised": 25998,
        "estimated_fees": null,
        "fee_disclosure": "no_dealer_fees",
        "fees": 0,
        "incentives": 0,
        "total": 25998,
        "total_before_incentives": 25998,
        "vehicle": 25998
      },
      "sale_pending": true,
      "selected_price": 25998,
      "state": "WA",
      "status": "active",
      "stock_number": "70288249",
      "trim": "Premium Plus",
      "vdp_url": "https://www.carmax.com/car/70288249",
      "vin": "WA1BNAFY9K2023601",
      "year": 2019
    }
  ],
  "meta": {},
  "pagination": {
    "limit": 50,
    "next_offset": 50,
    "offset": 0,
    "total": 6138788
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data[].id` | Unique hex string identifier for the listing. |
| `data[].vin` | Standard 17-character vehicle identification number. |
| `data[].price` | Advertised listing price in whole US dollars. |
| `data[].pricing.fees` | Itemized dealer fees included in the total price, in whole US dollars. |
| `data[].miles` | Vehicle odometer reading in miles. |
| `data[].days_on_market` | Number of days the vehicle has been active on the market. |
| `data[].listed_at` | Timestamp indicating when the listing was first observed, in UTC formatted as YYYY-MM-DD HH:MM:SS.SSSSSS. |
| `data[].photo_urls[]` | Direct URLs to hosted photographs of the listed vehicle. |
| `pagination.next_offset` | Zero-based offset index for the next page of results, or null when reaching the final page. |
| `pagination.total` | Total count of listings matching the query criteria across all pages. |

### Notes

- Pagination is zero-based using `offset` and `limit`, with `limit` capped at a maximum of 100 listings per page.
- Null field values indicate unknown or unrecorded attributes rather than zero.
- Filters such as `make`, `model_param`, and `trim` accept comma-separated strings that match values regardless of case, spacing, or punctuation.
- To look up historical ownership, title changes, and listing events for a specific vehicle, use [visor/vins-timeline](vins-timeline.md).
- Data comes from Visor and is returned as the source publishes it.

### Pricing

$0.2 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/visor/listings-search.json`](../../../catalog/models/visor/listings-search.json) · Store page: https://www.sandbase.ai/model/visor/listings-search
