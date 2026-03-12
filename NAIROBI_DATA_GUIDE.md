# Nairobi Geospatial Data Guide

## A Non-Technical Guide to Understanding Urban Infrastructure Through Maps

This document explains every data layer in the `city_border_nairobi_all_layers.gpkg` file. It is written for people working in urban planning, policy, development, humanitarian response, or anyone interested in understanding what these maps reveal about Nairobi's infrastructure, services, and challenges — without needing a technical background.

---

## Table of Contents

1. [What This Project Is](#what-this-project-is)
2. [Visual Legend — How to Read These Maps](#visual-legend--how-to-read-these-maps)
3. [Layer Reference: All 19 Layers Explained](#layer-reference-all-19-layers-explained)
   - [boundary](#1-boundary)
   - [roads](#2-roads)
   - [buildings](#3-buildings)
   - [population_density](#4-population_density)
   - [waste_infrastructure](#5-waste_infrastructure)
   - [health_facilities](#6-health_facilities)
   - [electricity_transmission](#7-electricity_transmission)
   - [settlement_polling_station](#8-settlement_polling_station)
   - [Flood layers (8 layers)](#9-17-flood-layers-unosat-may-2024)
4. [The Population Density Raster (Separate File)](#the-population-density-raster-separate-file)
5. [What This Data Cannot Tell You](#what-this-data-cannot-tell-you)
6. [Key Questions These Maps Can Help Answer](#key-questions-these-maps-can-help-answer)
7. [How to Use the Output Files in QGIS](#how-to-use-the-output-files-in-qgis)
8. [Data Sources and Reliability](#data-sources-and-reliability)

---

## What This Project Is

This project takes publicly available geographic data about Nairobi, Kenya and combines it into a single, layered map file that can be explored in QGIS (a free, open-source mapping application). Think of it as stacking transparent sheets on top of each other — one sheet shows roads, another shows buildings, another shows where people live, another shows health facilities, and so on.

By layering this data, patterns emerge that are invisible when looking at each dataset alone. For example, you can see whether areas with the highest population density also have adequate health facilities. You can identify neighborhoods with almost no formal waste infrastructure. You can trace which communities were most affected by flooding and whether they had access to basic services beforehand.

### Who Collected This Data?

| Source | What They Provide | How It's Collected |
|---|---|---|
| **OpenStreetMap (OSM)** | Roads, buildings, points of interest | Crowd-sourced by thousands of volunteers — think Wikipedia, but for maps |
| **Humanitarian OpenStreetMap Team (HOT)** | Enhanced roads and buildings with attributes | Nonprofit coordinating volunteer mapping in crisis-affected and developing regions |
| **United Nations (UNOSAT)** | Flood damage assessment | Professional satellite analysts comparing pre- and post-disaster imagery |
| **Kontur** | Population density hexagons | Combines census data, satellite imagery, and multiple estimation models |
| **Meta/Facebook** | High-resolution population estimate | Machine learning applied to commercial satellite imagery to detect buildings and estimate occupancy |
| **Global Healthsites Mapping Project** | Health facility locations | Combines OSM data with official health ministry records |
| **Water Point Data Exchange (WPdx)** | Water access points | Field surveys by NGOs and government agencies |
| **World Bank / energydata.info** | Electricity transmission lines | Government infrastructure records |
| **Map Kibera** | Informal settlement infrastructure | Residents of Kibera mapped their own neighborhood with GPS devices — a pioneering act of political visibility |

---

## Visual Legend — How to Read These Maps

### Map Orientation

All maps use latitude and longitude. Nairobi sits at approximately 1.3 degrees south of the equator, 36.8 degrees east. **North is always up.**

### Symbol Reference

Every feature on the map is one of three types: a **point** (a dot marking a location), a **line** (a path connecting locations), or a **polygon** (a filled shape covering an area). Here is what each looks like and means:

#### Points (Dots and Markers)

| Symbol | Color | Layer | What Each Point Represents |
|---|---|---|---|
| Dot | Green | `waste_infrastructure` | One waste facility: a recycling center, public bin, waste disposal point, or landfill |
| Dot | Red | `health_facilities` | One healthcare facility: a hospital, clinic, pharmacy, or health center |
| Dot | Blue | `flood_...AffectedStructure...` | One building identified by satellite as affected by the May 2024 floods |
| Dot | Purple | `flood_...Affectedbridge...` | One bridge identified as damaged or impassable during the May 2024 floods |
| Dot | Orange | `settlement_polling_station` | One polling station in the Kibera informal settlement |

#### Lines

| Symbol | Color | Layer | What Each Line Represents |
|---|---|---|---|
| Thin line | Varies by road type | `roads` | One road segment — color indicates classification (motorway, primary, residential, footpath, etc.) |
| Thick line | Yellow | `electricity_transmission` | One high-voltage power transmission line |
| Line | Red | `flood_...AffectedRoad...` | One road segment identified as flooded or damaged in May 2024 |

#### Polygons (Filled Areas)

| Symbol | Color | Layer | What Each Shape Represents |
|---|---|---|---|
| Small shape | Orange | `buildings` | The roof outline (footprint) of one building, as seen from above |
| Dashed outline | Black/Red | `boundary` | The official administrative border of Nairobi County |
| Hexagon | Yellow to Red | `population_density` | One 400m-wide hexagonal cell — darker = more people live there |
| Large shape | Blue | `flood_...FloodExtent...` | Area covered by standing floodwater, detected by satellite |
| Large shape | Gray | `flood_...AnalysisExtent...` | The area that UNOSAT analyzed (context boundary) |
| Large shape | White | `flood_...CloudObstruction...` | Areas obscured by clouds — satellite could not see the ground |
| Large shape | Light green | `flood_...CropLand...` | Agricultural land potentially affected by flooding |

### Color Scales

**Population density** uses a gradient from light to dark:

| Color | Meaning |
|---|---|
| Light yellow | Few people — open land, parks, industrial zones, wealthy low-density estates |
| Orange | Moderate population — typical residential neighborhoods |
| Dark red | Very high population — dense urban neighborhoods, likely informal settlements |
| No color (blank) | Uninhabited — Nairobi National Park, forests, water bodies |

**Roads** are color-coded by classification when viewing the detailed layer:

| Road Type | What It Means | Nairobi Examples |
|---|---|---|
| Motorway | High-speed, limited-access highway | Thika Superhighway, Nairobi Expressway |
| Trunk | Major inter-city road | Mombasa Road, Uhuru Highway |
| Primary | Major urban arterial | Ngong Road, Langata Road, Jogoo Road |
| Secondary | Connects neighborhoods to arterials | Argwings Kodhek Road, Dennis Pritt Road |
| Tertiary | Local collector road | Connects residential streets to secondary roads |
| Residential | Neighborhood street | The streets in your immediate neighborhood |
| Service | Access road for properties | Parking lots, driveways, internal estate roads |
| Footway / Path | Pedestrian-only | Walking paths, shortcuts through neighborhoods |
| Track | Unpaved rural or informal road | Common in peri-urban and informal settlement areas |

### What "Density" Means on a Map

When an area appears darker or more intensely colored, it means there is more of something per unit of area. A dark red hexagon means many people live in a small space. A thick cluster of tiny orange building shapes means the area is heavily built up. Conversely, blank or lightly colored areas indicate sparse settlement or open land.

---

## Layer Reference: All 19 Layers Explained

The GeoPackage file `city_border_nairobi_all_layers.gpkg` contains 19 layers. Every layer has been clipped precisely to the Nairobi County administrative boundary — no features extend beyond the city border.

---

### 1. `boundary`

**Type**: Polygon (1 feature) | **Source**: OpenStreetMap

The official administrative boundary of Nairobi County — a single polygon outlining the city.

**What you see**: A dashed outline encompassing approximately 696 km² (269 square miles).

**Why it matters**: This boundary defines jurisdiction. Nairobi County's government is responsible for services within it — waste collection, road maintenance, water provision, health services. When you see a gap in services on any other layer, the question is: is this a failure of county planning, a resource limitation, or a consequence of how the city has grown?

---

### 2. `roads`

**Type**: Lines (47,550 segments) | **Source**: Humanitarian OpenStreetMap Team

Every mapped road, path, and track within Nairobi.

**Available attributes** (click a road in QGIS to see):
- `name` — road name (e.g., "Uhuru Highway")
- `name_en` — English name if different
- `highway` — road classification (motorway, primary, residential, footway, etc.)
- `surface` — paving material (asphalt, unpaved, gravel)
- `lanes` — number of lanes
- `oneway` — whether traffic flows in one direction only
- `bridge` — whether the segment is a bridge

**Key numbers**: ~7,700 km total road length. Average segment ~161 meters.

**How to interpret it**:
- **Dense road grids** = formally planned, well-invested areas (Kilimani, Westlands, CBD)
- **Sparse networks** = open land, or informal areas where narrow paths replace formal roads
- **Many "track" and "path" types** = informal or peri-urban development
- **Many "residential" and "service" types** = planned residential estates

**Geo-political significance**: Road infrastructure is one of the clearest indicators of historical investment. The contrast between the dense grid of Kilimani and the sparse network in parts of Kibera tells a story about decades of unequal development. Neighborhoods with few connections to major roads face longer commutes, higher transport costs, and are harder for emergency services to reach.

---

### 3. `buildings`

**Type**: Polygons (511,829 features) | **Source**: Humanitarian OpenStreetMap Team

The roof outline of every mapped building in Nairobi, as seen from above.

**Available attributes**:
- `name` — building name (if any)
- `building` — building type (residential, commercial, industrial, retail, church, school, hospital, etc.)
- `building_l` — number of levels/floors
- `building_m` — building material
- `addr_full`, `addr_stree`, `addr_city` — address information
- `office` — office type if applicable

**Key numbers**: ~62 km² total footprint. Average building ~122 m².

**How to interpret it**:
- **Tightly packed small shapes** (20-50 m²) = informal settlements, high-density low-income areas
- **Larger, regularly spaced shapes** = planned residential estates or commercial zones
- **Very large individual shapes** = malls, factories, schools, hospitals, government buildings
- **Gaps** = parks, undeveloped land, military zones, or incomplete mapping

**Geo-political significance**: Building density is a proxy for population density. The most densely built areas — Eastlands, Kibera, Kawangware, Mathare — house the majority of the city's population on a fraction of the land. Meanwhile, low-density areas like Karen and Muthaiga house few people on large plots. This unequal distribution of space drives inequality in service delivery, disaster risk, and land tenure security.

---

### 4. `population_density`

**Type**: Hexagonal polygons (844 features) | **Source**: Kontur (multi-source fusion, 2023)

A grid of hexagonal cells, each ~400 meters across, covering Nairobi. Each hexagon contains a population estimate.

**Available attributes**:
- `h3` — hexagon identifier (H3 spatial index)
- `population` — estimated number of people living within this hexagon

**How to interpret it**: This layer answers the fundamental question: **where do people actually live?**

- **Darkest hexagons** = Nairobi's most densely populated neighborhoods — informal settlements like Kibera, Mathare, Korogocho, Kawangware, and Mukuru. Tens of thousands of people per square kilometer.
- **Medium hexagons** = planned residential estates — Eastleigh, South B/C, Buruburu, Umoja.
- **Light or empty hexagons** = upper-income neighborhoods (Karen, Muthaiga), industrial zones, or protected areas (Nairobi National Park, Karura Forest).

**Geo-political significance**: Population density is perhaps the single most important layer for understanding service delivery needs. When you overlay this with health facilities, water points, or waste infrastructure, service gaps become immediately visible. A dark red hexagon with no nearby facilities represents a community that is simultaneously the most in need and the least served. Nairobi's formal planning often does not account for the actual population distribution — infrastructure investments may target well-mapped, moderate-density neighborhoods while ignoring the high-density informal areas where most residents live.

---

### 5. `waste_infrastructure`

**Type**: Points (1,478 features) | **Source**: OpenStreetMap via Overpass API

Locations of waste management infrastructure — recycling centers, waste disposal sites, public bins, landfills, and waste transfer stations.

**Available attributes**:
- `amenity` — type of waste facility (waste_basket, recycling, waste_disposal, waste_transfer_station)
- `name` — facility name (if any)
- `recycling:*` — what materials are accepted (batteries, cans, glass, paper, plastic, etc.)
- `landuse` — landfill designation
- `notes` — additional information

**How to interpret it**: This layer is striking for what it does **not** show. Nairobi, a city of 4+ million people, has relatively few formally mapped waste points.

- **Clusters of points** = areas with formal waste management, often wealthier neighborhoods or commercial districts with private collection services
- **Large areas with zero points** = neighborhoods where waste management is absent or entirely informal — handled by community groups, informal collectors ("waste pickers"), or simply not handled
- **The Dandora dumpsite** in eastern Nairobi (if visible) is one of Africa's largest open dumpsites and a significant environmental and health hazard

**Geo-political significance**: Waste management is one of Nairobi's most visible equity issues. Organized collection exists in wealthier areas; low-income neighborhoods rely on informal systems. Uncollected waste blocks drainage channels (causing flooding), creates disease-breeding grounds, and pollutes waterways. The absence of points on this map does not mean "no waste" — it means those communities lack the infrastructure to manage it.

---

### 6. `health_facilities`

**Type**: Points (1,023 features) | **Source**: Global Healthsites Mapping Project

Locations of healthcare facilities across Nairobi.

**Available attributes**:
- `name` — facility name
- `amenity` — broad category (hospital, clinic, pharmacy, doctors)
- `healthcare` — specific healthcare type
- `operator` — who runs the facility (government, private, NGO)
- `operator_t` — operator type
- `speciality` — medical specialization
- `completene` — data completeness score

**How to interpret it**:
- **Clusters in CBD, Westlands, Upper Hill** = where healthcare investment has historically been directed — wealthier, commercial areas
- **Sparse coverage in high-density residential areas** = residents must travel farther and spend more on transport, potentially delaying care
- **Type matters**: An area served only by pharmacies has fundamentally different capacity than one with a hospital. Look at `amenity` values, not just dot count.

**Geo-political significance**: Healthcare access mirrors Nairobi's broader inequality. Emergency response times in underserved neighborhoods can be dangerously long. Informal settlements have some of the highest maternal mortality rates in the country. Waterborne disease outbreaks (cholera, typhoid) disproportionately affect dense neighborhoods far from health facilities. Overlaying this layer with population density reveals "healthcare deserts."

---

### 7. `electricity_transmission`

**Type**: Lines (17 features) | **Source**: World Bank / energydata.info (2009)

Medium and high-voltage electricity transmission lines running through Nairobi.

**Available attributes**:
- `VOLTAGE_KV` — voltage level in kilovolts
- `FROM_NM` / `TO_NM` — where the line runs from/to
- `STATUS` — operational status
- `COUNTRY`, `CNTRY_NAME` — country

**How to interpret it**: These are the backbone of the power grid — the major lines carrying electricity from generation sources to substations. They do **not** represent household connections. An area may have transmission lines passing through it but still lack reliable local electricity.

**Geo-political significance**: This dataset is from 2009 and is significantly outdated. However, it shows the structural spine of Nairobi's power infrastructure. Informal settlements often have dangerous, illegal connections ("spaghetti wiring"). Even where the grid reaches, connection costs and monthly bills can be prohibitive. Reliable electricity is essential for businesses — areas with poor power reliability see less commercial investment, creating cycles of economic marginalization.

---

### 8. `settlement_polling_station`

**Type**: Points (26 features) | **Source**: Map Kibera Project (community mapping)

Polling stations within the Kibera informal settlement.

**Available attributes**:
- `name` — polling station name
- `type` — facility type
- `voters` — number of registered voters
- `electric` — whether the station has electricity
- `access` — accessibility information
- `health` — nearby health facility
- `police` — nearby police presence

**How to interpret it**: Each point represents a location where residents vote during elections. The `voters` attribute reveals the population density and political weight of different areas within Kibera.

**Why this layer is special**: This data was produced by the **Map Kibera project** — one of the world's first community-led mapping initiatives. Before 2009, Kibera appeared as a blank spot on most maps, despite housing an estimated 250,000-1,000,000 people. Residents themselves walked through their neighborhood with GPS devices, recording infrastructure that had never appeared on any official map. This was not just data collection — it was a political statement: these communities exist, their needs are real, and they deserve to be counted.

**Geo-political significance**: Polling station data in informal settlements reveals the tension between political power and service delivery. Kibera has significant voting populations but historically limited political influence. Community mapping has been used by residents to advocate for services, lobby elected officials, and hold government accountable.

---

### 9-17. Flood Layers (UNOSAT, May 2024)

**Source**: United Nations Satellite Centre (UNOSAT) | **Event**: April-May 2024 Nairobi flooding

Eight layers documenting the severe flooding that affected Nairobi in 2024, produced by comparing pre-flood and post-flood satellite imagery. Together they form a comprehensive damage assessment.

| Layer Name | Type | Count | What It Shows |
|---|---|---|---|
| `flood_PL_20240501_FloodExtent_Nairobi_Kiambu` | Polygon | 1 | **The flood itself** — the area covered by standing water as detected by satellite |
| `flood_PL_20240501_AffectedStructureNairobi_Kiambu` | Points | 8,842 | **Buildings hit by flooding** — each dot is one structure within or adjacent to the flood zone |
| `flood_PL_20240501_AffectedRoad_Nairobi_Kiambu` | Lines | 3 | **Roads submerged or damaged** — road segments that were impassable |
| `flood_PL_20240501_Affectedbridge_Nairobi_Kiambu` | Points | 15 | **Bridges damaged** — crossing points that were compromised |
| `flood_PL_20240501_PotentiallyAffectedCropLand_Nairobi_Kiambu` | Polygon | 2 | **Farmland flooded** — agricultural areas affected |
| `flood_PL_20240501_AnalysisExtent_Nairobi_Kiambu` | Polygon | 1 | **Area analyzed** — the geographic scope of the satellite assessment |
| `flood_PL_20240501_CloudObstruction_Nairobi_Kiambu` | Polygon | 2 | **Cloud cover** — areas where clouds blocked the satellite's view (damage may exist but couldn't be assessed) |
| `flood_VIIRS_20240424_20240428_MaximumFloodWaterExtent_Kenya` | Polygon | 1 | **Maximum flood extent** — the largest observed area of standing water across multiple satellite passes |

**Key numbers**: Over **8,800 affected structures** and **15 damaged bridges**.

**How to interpret it**:
- The **flood extent polygon** (blue) shows where water was physically detected. Everything inside was submerged or waterlogged.
- **Affected structures** do not all mean "destroyed" — the category includes flooded, damaged, and access-cut-off buildings. The `Confidence` attribute indicates how certain the analysts were.
- The **cloud obstruction areas** are important: they represent gaps in knowledge. Damage may exist in those areas but could not be verified.
- Flooding follows waterways — the Nairobi River and its tributaries (Mathare River, Ngong River) are the primary corridors.

**Geo-political significance**: The April-May 2024 flooding was driven by El Nino rainfall and was one of Nairobi's worst recent disasters. The impact was not random:

- **Informal settlements along rivers** (Mathare, parts of Kibera, Mukuru) were worst hit. People settle on flood-prone riverbanks because that land is unoccupied — precisely because it floods. They live there because they cannot afford safer land. Poverty creates disaster vulnerability.
- **Blocked drainage** from years of inadequate waste management (see `waste_infrastructure`) worsened flooding in neighborhoods that might otherwise have been spared.
- **8,800+ affected structures** means tens of thousands of people displaced, many losing all their possessions.
- **Damaged bridges** isolated communities, delaying emergency response and cutting off access to health facilities, work, and schools.
- **Climate change context**: Extreme rainfall is expected to intensify. This flood is not an anomaly but a preview.

When you overlay flood extent with population density and health facilities, you can estimate how many people were affected and whether they could access emergency healthcare.

---

## The Population Density Raster (Separate File)

**File**: `nairobi_population_density.tif` | **Source**: Meta/Facebook Data for Good (2020)

This is a separate file (not inside the GeoPackage) because it is a **raster** — a pixel-based image, like a photograph, where each ~30-meter pixel contains a population estimate. The GeoPackage format only supports vector data (points, lines, polygons).

**How it differs from the hexagon layer**:

| Feature | `population_density` (hexagons) | `nairobi_population_density.tif` (raster) |
|---|---|---|
| Resolution | ~400 meters per hexagon | ~30 meters per pixel |
| Best for | City-wide patterns, statistics | Neighborhood-level detail, identifying individual dense clusters |
| Year | 2023 | 2020 |

At ~30m resolution, you can distinguish individual neighborhood blocks. Bright continuous bands of high population following road corridors indicate informal development along transport routes — a common Nairobi pattern. Sharp boundaries between high and low density often mark the edge of an informal settlement.

**To open in QGIS**: Layer > Add Layer > Add Raster Layer > browse to `nairobi_population_density.tif`.

---

## What This Data Cannot Tell You

| Question | Why Not |
|---|---|
| Which buildings need renovation? | No data on building condition, age, or structural integrity. Requires a physical survey. |
| Which areas have waste collection service? | We see waste *points* (bins, dumps), not collection *routes* or service zones. That data is held by private waste companies. |
| What is the quality of healthcare? | We know *where* facilities are, not whether they are staffed, equipped, or stocked with medicine. |
| Who owns which building? | No ownership or land tenure data. Land registries are maintained by the national government. |
| What are people's incomes? | No income data. Building type and density are rough proxies but can mislead. |
| Is the water safe to drink? | We know which water points exist, not whether the water is contaminated. Requires lab testing. |
| What are the crime rates? | No security or crime data is included. |

---

## Key Questions These Maps Can Help Answer

### Service Equity
> "Are basic services distributed proportionally to where people actually live?"

Overlay `population_density` with `health_facilities`, `waste_infrastructure`, and water points. Calculate the ratio of facilities to population in different areas. Dark-red hexagons with no nearby dots = communities that are simultaneously the most in need and the least served.

### Disaster Vulnerability
> "Which communities are most at risk from future flooding?"

The `flood_*` layers show where 2024 flooding hit. Overlay with `population_density` and `buildings` to estimate how many people live in proven flood zones. Check `health_facilities` and `roads` to assess whether emergency services can reach those areas. Communities in flood zones with few facilities and poor road access are the most vulnerable.

### Infrastructure Gaps
> "Where are the biggest gaps in basic services?"

Look for dense building clusters or dark population hexagons with blank spaces on the waste, health, and power layers. These gaps represent real human suffering.

### Urban Growth Patterns
> "How is the city developing, and where should investment go next?"

`buildings` density patterns reveal formal vs. informal development. `roads` network patterns show planned vs. organic growth. These patterns inform proactive infrastructure investment — build services where growth is happening, not just where it was planned.

### Emergency Response Planning
> "If a disaster strikes tomorrow, where do we respond first?"

Population density + road connectivity + health facility proximity = a response priority map. Pre-position supplies and response plans for areas with many people, poor road access, and distant health facilities.

### Environmental Justice
> "Who bears the burden of environmental hazards?"

Overlay `waste_infrastructure` (landfills, dumpsites) and `flood_*` extent with `population_density`. Communities near waste sites and in flood zones are often the same ones with the least political power to demand better conditions.

---

## How to Use the Output Files in QGIS

QGIS is free and available at [qgis.org](https://qgis.org).

### Files Produced

| File | What It Contains | How to Open |
|---|---|---|
| `city_border_nairobi_all_layers.gpkg` | All 19 vector layers, clipped to city boundary | Layer > Add Layer > Add Vector Layer |
| `nairobi_population_density.tif` | High-resolution population raster (~30m) | Layer > Add Layer > Add Raster Layer |

### Step-by-Step for First-Time Users

1. **Open QGIS** and create a new project.
2. **Add the GeoPackage**: Drag `city_border_nairobi_all_layers.gpkg` into the QGIS window, or use Layer > Add Layer > Add Vector Layer. A dialog will ask which layers to add — select all or pick the ones you need.
3. **Add the population raster**: Layer > Add Layer > Add Raster Layer > browse to `nairobi_population_density.tif`.
4. **Add a basemap** for context: Install the QuickMapServices plugin (Plugins > Manage and Install Plugins > search "QuickMapServices"). Then go to Web > QuickMapServices > OSM > OSM Standard. This adds a familiar street map behind your layers.
5. **Reorder layers**: In the Layers panel (left side), drag layers up/down. Put the basemap at the bottom, then polygons (buildings, flood extent, population), then lines (roads, power), then points (waste, health) on top.
6. **Zoom in**: The real detail only becomes visible when you zoom into specific neighborhoods.
7. **Toggle layers**: Use checkboxes in the Layers panel to show/hide layers and see how they interact.
8. **Identify features**: Select the "Identify Features" tool (cursor with "i" icon in the toolbar), then click any feature to see its attributes — road name, building type, facility operator, flood confidence level, etc.
9. **Change styling**: Right-click any layer > Properties > Symbology to change colors, sizes, transparency, and classification schemes.

### Recommended Layer Combinations

| Analysis | Turn On These Layers |
|---|---|
| Service equity overview | `population_density` + `health_facilities` + `waste_infrastructure` + `boundary` |
| Flood vulnerability | `flood_...FloodExtent` + `flood_...AffectedStructure` + `population_density` + `roads` |
| Urban form | `buildings` + `roads` + `boundary` |
| Infrastructure backbone | `electricity_transmission` + `roads` + `boundary` |
| Informal settlement focus | `settlement_polling_station` + `buildings` + `population_density` |

---

## Data Sources and Reliability

| Layer(s) | Source | Date | Reliability |
|---|---|---|---|
| `roads`, `buildings` | HOT / OpenStreetMap via HDX | March 2026 (monthly updates) | Excellent Nairobi coverage. Crowd-sourced — quality varies by area. Some neighborhoods meticulously mapped, others less so. |
| `boundary` | OpenStreetMap / osmnx | Continuously updated | Well-established administrative boundary. Highly reliable. |
| `waste_infrastructure` | OpenStreetMap via Overpass API | March 2026 | **Likely undercounted.** Many informal waste sites are not mapped. Formal infrastructure is better represented than informal. |
| `health_facilities` | Global Healthsites Mapping Project | October 2025 | Good coverage of formal facilities. Small community clinics may be missing. Operator and type data is incomplete for some entries. |
| `electricity_transmission` | World Bank / energydata.info | 2009 | **Outdated.** Grid has expanded since. Shows transmission backbone only, not household-level distribution. |
| `population_density` | Kontur | November 2023 | High reliability. Fuses census, satellite, and modeling data. Best available population estimate. |
| `nairobi_population_density.tif` | Meta Data for Good | 2020 | Good ~30m resolution. May undercount in very dense informal areas where building detection algorithms struggle. |
| `flood_*` (8 layers) | UNOSAT (United Nations) | May 2024 | High reliability for this specific event. Professional satellite analysis. Cloud obstruction areas represent knowledge gaps. |
| `settlement_polling_station` | Map Kibera | 2009-2018 | **Aging data.** Informal settlements change rapidly. Facilities may have been built, demolished, or moved since mapping. Historically significant as community-generated data. |

### A Note on What's Missing

Geographic data is a snapshot. Nairobi is a rapidly growing city — buildings are constructed and demolished, roads are built and deteriorate, water points break and are repaired. These maps represent the best available public data as of early 2026, but they are an approximation, not a mirror.

More critically: OpenStreetMap data is only as complete as volunteers have made it. The most underserved communities may also be the least mapped, creating a double invisibility — absent from both government services and digital maps. The Map Kibera project and HOT's work address this gap, but it persists in many areas.

---

*This guide accompanies the Nairobi Geospatial Analysis project. All data sources are publicly available and free to use. Analysis and visualizations are produced using open-source tools (Python, GeoPandas, QGIS). For methodology details, see the Jupyter notebook `nairobi_analysis.ipynb`.*
