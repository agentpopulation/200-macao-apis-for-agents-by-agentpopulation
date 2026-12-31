<p align="center"><img src="assets/banner.svg" width="100%" alt="Macao: 208 API endpoints for AI agents. agentpopulation.com."></p>

# Macao API endpoints

**208 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 2 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Macao_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 208 rows; the `part` files hold all 208.

Selection rule: rows where `country` is `MO` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-19 and 2026-12-20 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Macao_API_Endpoints_AgentPopulation_part01.csv.gz` | 208 |
| `data/Macao_API_Endpoints_AgentPopulation_Sample.csv` | 208 |
| `data/Macao_API_Services_AgentPopulation.csv` | 2 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| D&C (ArcGIS Online) | services7.arcgis.com | 202 |
| Hawa Mayotte (ArcGIS Online) | services8.arcgis.com | 6 |

## Examples

- [Concentrations moyennes journalières de polluants dans l'air ambiant issues du r](https://services8.arcgis.com/SC5SJYhZx03St0Ep/arcgis/rest/services/Concentrations_moyennes_journali%C3%A8res_de_polluants/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Hawa Mayotte (ArcGIS Online) · 2026-12-19
- [Low Voltage Circuit breaker](https://services7.arcgis.com/65ESUMAk1ODkyDvr/arcgis/rest/services/Map_ref_scale_WFL1/FeatureServer/228/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · D&C (ArcGIS Online) · 2026-12-20
- [ElectricDistributionJunction](https://services7.arcgis.com/65ESUMAk1ODkyDvr/arcgis/rest/services/Test_No_Reff_WFL1/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · D&C (ArcGIS Online) · 2026-12-20
- [testing](https://services7.arcgis.com/65ESUMAk1ODkyDvr/arcgis/rest/services/Map_ref_scale_WFL1/FeatureServer/155/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · D&C (ArcGIS Online) · 2026-12-20
- [testing](https://services7.arcgis.com/65ESUMAk1ODkyDvr/arcgis/rest/services/Map_ref_scale_WFL1/FeatureServer/96/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · D&C (ArcGIS Online) · 2026-12-20

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 208.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
