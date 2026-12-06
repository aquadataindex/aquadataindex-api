# AquaDataIndex — Aquarium Data & Setup Recommendation API

**AquaDataIndex** (`https://aquadataindex.com`) is an open, machine-readable knowledge base and public REST API built for aquarium hobbyists, researchers, and AI agents. All hardware dimensions, flow rates, capacities, and water chemistry parameters are standardized in **metric units** (`mm`, `L`, `L/h`, `W`, `dB`, `°C`).

- **Website:** https://aquadataindex.com
- **LLM Index (`llms.txt`):** https://aquadataindex.com/llms.txt
- **XML Sitemap:** https://aquadataindex.com/sitemap_index.xml
- **Contact:** data@aquadataindex.com

---

## 1. Public Setup Recommendation API

Calculate tank volume, engineering targets (filtration turnover rate, heater wattage), and retrieve matched hardware, water profiles, compatible livestock, and plants/corals in a single `GET` request. **No API key or authentication required.**

### Endpoint
```http
GET [https://aquadataindex.com/wp-json/aquadata/v1/recommend](https://aquadataindex.com/wp-json/aquadata/v1/recommend)
