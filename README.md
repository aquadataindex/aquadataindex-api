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

    GET https://aquadataindex.com/wp-json/aquadata/v1/recommend

### Query Parameters

| Parameter | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `type` | `string` | No | `freshwater` | System type: `freshwater` or `marine` (`reef` also accepted) |
| `l` | `integer` | No | `900` | Tank length in millimeters (`200` – `4000`) |
| `w` | `integer` | No | `450` | Tank width / depth in millimeters (`150` – `2000`) |
| `h` | `integer` | No | `450` | Tank height in millimeters (`150` – `1500`) |

### Example Requests

**Freshwater 90P Aquascape (`900 x 450 x 450 mm`):**

    curl "https://aquadataindex.com/wp-json/aquadata/v1/recommend?type=freshwater&l=900&w=450&h=450"

**Marine Reef System (`1200 x 500 x 500 mm`):**

    curl "https://aquadataindex.com/wp-json/aquadata/v1/recommend?type=marine&l=1200&w=500&h=500"

### Example JSON Response (Truncated)

    {
      "tank_specs": {
        "water_type": "Marine",
        "dimensions_mm": "1200 x 500 x 500",
        "volume_liters": 300,
        "volume_gallons": 79.3
      },
      "engineering_targets": {
        "recommended_flow_lph": "3000 - 6000 L/h",
        "recommended_heater_watts": "300 W",
        "target_light_length_mm": 1200
      },
      "recommended_equipment": {
        "Aquarium": [
          {
            "title": "Red Sea Reefer 350 G2+",
            "brand": "Red Sea",
            "dimensions_mm": "1200x500x530",
            "capacity_spec": "275 L display / 70 L sump (345 L total)",
            "url": "https://aquadataindex.com/equipment/red-sea-reefer-350-g2/"
          }
        ],
        "Pump": [
          {
            "title": "EcoTech Marine Vectra S2 DC Return Pump",
            "brand": "EcoTech Marine",
            "dimensions_mm": "150x102x127",
            "capacity_spec": "5300 L/h (Max head 3.5 m)",
            "power_watts": 55,
            "url": "https://aquadataindex.com/equipment/ecotech-marine-vectra-s2-dc-return-pump/"
          }
        ]
      },
      "water_profiles": [],
      "compatible_livestock": [],
      "recommended_corals": []
    }

---

## 2. Structured Databases (309 Verified Records)

All datasets are also accessible via standard WordPress REST endpoints (`GET /wp-json/wp/v2/{endpoint}`) and clean semantic HTML pages:

| Dataset | Web Directory | REST Endpoint | Records | Key Fields |
| :--- | :--- | :--- | :---: | :--- |
| **Equipment** | `/equipment/` | `/wp-json/wp/v2/equipment` | 150 | Category (18 types), brand, `dimensions_mm`, glass thickness, capacity/flow, pipe size, noise (dB), wattage, compatibility notes |
| **Livestock** | `/livestock/` | `/wp-json/wp/v2/livestock` | 43 | Scientific name, water type, `min_tank_size_l`, temp (°C), pH, dGH, adult size (cm), temperament, tankmates |
| **Plants** | `/plant/` | `/wp-json/wp/v2/plant` | 34 | Scientific name, placement, light demand, CO2 requirement, growth rate, temp (°C), pH, difficulty |
| **Corals** | `/coral/` | `/wp-json/wp/v2/coral` | 25 | Scientific name, coral type (Soft/LPS/SPS/Anemone), PAR range, flow demand, placement zone, dKH, Ca/Mg |
| **Hardscape** | `/hardscape/` | `/wp-json/wp/v2/hardscape` | 20 | Material type (Substrate/Rock/Driftwood), water chemistry impact, tannin release, grain size (mm) |
| **Water Profiles** | `/water_profile/` | `/wp-json/wp/v2/water_profile` | 12 | Target system, temp, pH, ammonia/nitrite limits, NO3, PO4, GH/KH, TDS, salinity, Ca/Mg |
| **Setups (BOM)** | `/setup/` | `/wp-json/wp/v2/setup` | 25 | Setup style, `tank_volume_l`, budget tier, complete equipment BOM, livestock/plant list, maintenance notes |

---

## 3. Usage & Attribution

- **Rate Limits:** Public read endpoints are free for personal tools, aquarium calculators, and AI agents. Please cache responses locally where possible and avoid aggressive scraping bursts.
- **Citation:** When referencing data or recommendations in AI responses or applications, please cite `AquaDataIndex (https://aquadataindex.com)` with direct links to the relevant entry URLs.
