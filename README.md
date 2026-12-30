<p align="center"><img src="assets/banner.svg" width="100%" alt="Districts: 73,170 API endpoints for AI agents. agentpopulation.com."></p>

# Districts API endpoints

**73,170 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 7,440 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Districts_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 73,170.

Selection rule: rows whose title contains one of these words: `district, districts, ward, wards, precinct, precincts`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Districts_API_Endpoints_AgentPopulation_part01.csv.gz` | 73,170 |
| `data/Districts_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Districts_API_Services_AgentPopulation.csv` | 7,440 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Esri UK (ArcGIS Online) | services.arcgis.com | 2,252 |
| InstantAtlas at ESRI (UK) Limited (ArcGIS Online) | services1.arcgis.com | 1,087 |
| data.wa.gov | data.wa.gov | 737 |
| tigerweb.geo.census.gov | tigerweb.geo.census.gov | 536 |
| data.kingcounty.gov | data.kingcounty.gov | 522 |
| gisservices.waimakariri.govt.nz | gisservices.waimakariri.govt.nz | 494 |
| maps.ventura.org | maps.ventura.org | 474 |
| maps.venturacounty.gov | maps.venturacounty.gov | 470 |
| data.cityofnewyork.us | data.cityofnewyork.us | 442 |
| gis.cmpdd.org | gis.cmpdd.org | 347 |

## Examples

- [Gas Utility District](https://data.brla.gov/resource/265k-umkd.json?$limit=5) · data.brla.gov · 2026-12-16
- [119th Congressional District Centroids](https://services1.arcgis.com/0MSEUqKaxRlEPj5g/arcgis/rest/services/119th_Congressional_District_Centroids/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization 0MSEUqKaxRlEPj5g · 2026-12-17
- [Street Sweeping District](https://services6.arcgis.com/MKJI1IzdI5RxIY6T/arcgis/rest/services/BaseSupportLayers/FeatureServer/26/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization MKJI1IzdI5RxIY6T · 2026-12-19
- [Wards](https://services1.arcgis.com/bKDOijB8sneN5004/arcgis/rest/services/Basemap_Information_WFL1/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Esri South Africa - Technical Marketing (ArcGIS Online) · 2026-12-20
- [Districts/LibraryDistrictsWebMap / Library Districts](https://geo.skagitcountywa.gov/server/rest/services/Districts/LibraryDistrictsWebMap/MapServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · geo.skagitcountywa.gov · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 70,673, xml 1,238, csv 683, geojson 576.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
