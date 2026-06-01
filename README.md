# South Africa Administrative Divisions / South Africa



## Overview

| Item | Details |
|------|---------|
| Province | 9 |
| District | 52 |
| Municipality | 213 |
| Ward | 4,392 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-06-01 |
| Website | [openadmindata.org/za](https://openadmindata.org/za/) |
| API | [openadmindata.org/api/za](https://openadmindata.org/api/za/) |

## Browse by Province

| # | Province | Districts | Municipalitys | Wards | Link |
|---|----|----|----|----|------|
| 1 | EC (Eastern Cape) | 8 | 33 | 705 | [Browse](divisions/eastern-cape-za2/) |
| 2 | FS (Free State) | 5 | 19 | 309 | [Browse](divisions/free-state-za4/) |
| 3 | GT (Gauteng) | 5 | 9 | 529 | [Browse](divisions/gauteng-za7/) |
| 4 | KZN (KwaZulu-Natal) | 11 | 44 | 870 | [Browse](divisions/kwazulu-natal-za5/) |
| 5 | LIM (Limpopo) | 5 | 22 | 566 | [Browse](divisions/limpopo-za9/) |
| 6 | MP (Mpumalanga) | 3 | 17 | 400 | [Browse](divisions/mpumalanga-za8/) |
| 7 | NW (North West) | 4 | 18 | 407 | [Browse](divisions/north-west-za6/) |
| 8 | NC (Nothern Cape) | 5 | 26 | 204 | [Browse](divisions/nothern-cape-za3/) |
| 9 | WC (Western Cape) | 6 | 25 | 402 | [Browse](divisions/western-cape-za1/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-province.json](data/all-province.json) | JSON | All 9 province records |
| [all-district.json](data/all-district.json) | JSON | All 52 district records |
| [all-municipality.json](data/all-municipality.json) | JSON | All 213 municipality records |
| [all-ward.json](data/all-ward.json) | JSON | All 4,392 ward records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-3 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-province.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['district']} districts")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-province.json", "utf-8"));
console.log(`Total: ${data.length} provinces`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=province, 2=district, 3=municipality, 4=ward |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{province-slug}/
divisions/{province-slug}/{district-slug}/
divisions/{province-slug}/{district-slug}/{municipality-slug}/
```

Wards are listed inline in each municipality's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-province links
- [Per-province data](docs/llms-full/) — Full data by province

## Citation

```
South Africa Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/south-africa-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
