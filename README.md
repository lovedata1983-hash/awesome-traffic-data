# Traffic data sources: AADT, road speeds, incidents, crashes and origin-destination flows

Where to get road traffic data for data science in the US: AADT (annual average daily traffic) and traffic counts by road segment, historical road speeds by segment and hour, incidents, crash data, origin-destination and commuting flows, floating car and probe data and road networks with attributes.

Public sources come first in every section. Commercial sources follow only where the provider's own page shows a free sample, a trial or an open dataset. I checked every link and every fact in this list against the source page on December 13, 2026. The same list is in [`sources.csv`](sources.csv), one row per source.

**Access** means:

- **open download**: files or an API anyone can use without an account;
- **free account**: free, but you register first;
- **free sample**: a free extract of a commercial product, under the provider's terms;
- **restricted**: limited to named groups;
- **partner program**: you apply to the provider.

**License** gives what the source page states. "Not stated on page" means the page names no license, so read the source's own terms before you reuse the data.

## Who is this for?

Data scientists, data engineers and analysts who need road traffic data for the US. Use it to:

- Find a public source before you buy data
- See which paid sources have a free sample or a trial
- Check the access terms and the license of a source

## Contents

- [Where can I get traffic volume data by road segment?](#where-can-i-get-traffic-volume-data-by-road-segment)
- [Where can I find historical road speed data by segment and hour?](#where-can-i-find-historical-road-speed-data-by-segment-and-hour)
- [Is there a free sample of floating car or probe data?](#is-there-a-free-sample-of-floating-car-or-probe-data)
- [Where can I get historical traffic incident data?](#where-can-i-get-historical-traffic-incident-data)
- [Where can I get origin-destination and commuting flow data?](#where-can-i-get-origin-destination-and-commuting-flow-data)
- [Where can I get US crash data?](#where-can-i-get-us-crash-data)
- [Where can I get a road network with attributes?](#where-can-i-get-a-road-network-with-attributes)
- [Free samples on data marketplaces](#free-samples-on-data-marketplaces)
- [Worked examples](#worked-examples)
- [Other lists](#other-lists)

## Where can I get traffic volume data by road segment?

The Federal Highway Administration's (FHWA) Highway Performance Monitoring System (HPMS) has AADT for road sections on the federal-aid system in every state. State departments of transportation (DOTs) publish their own AADT and count station data. For hourly volumes, use the FHWA TMAS continuous count station files or a city's automated counts.

| Source | What it covers | Access | License | Link |
|---|---|---|---|---|
| FHWA HPMS | All states, federal-aid system roads; road sections with AADT, truck AADT, functional class, through lanes, speed limit and pavement roughness; annual, program since 1978 | open download | Not stated on page | [highways.dot.gov](https://highways.dot.gov/policy/policy-information/data-programs/hpms) |
| FHWA Travel Monitoring Analysis System (TMAS) | All states, continuous count stations; hourly volumes and vehicle class per station; 2010 to 2025 | open download | Not stated on page | [highways.dot.gov](https://highways.dot.gov/policy/policy-information/data-programs/tmas) |
| Caltrans Traffic Census Program | California State Highway System; AADT and truck AADT per count location; 2013 to 2024 (XLSX) | open download | Not stated on page | [dot.ca.gov](https://dot.ca.gov/programs/traffic-operations/census) |
| TxDOT traffic count maps and STARS II | Texas state, local and county roads; daily, hourly, directional and vehicle class counts per station (over 75,000 short-term counts a year, over 350 continuous stations) | open download | Not stated on page | [txdot.gov](https://www.txdot.gov/data-maps/traffic-count-maps.html) |
| FDOT Traffic Information and Florida Traffic Online | Florida State Highway System and other roads; daily counts, vehicle class and AADT shapefiles (around 300 continuous sites); annual, 2025 data posted | open download | Not stated on page | [fdot.gov](https://www.fdot.gov/statistics/trafficinfo/default.shtm) |
| NYC DOT Automated Traffic Volume Counts | New York City bridges and roadways; 15-minute volumes by street segment and direction (sample counts, not full years); 2000 to 2026 | open download | Not stated on page | [data.cityofnewyork.us](https://data.cityofnewyork.us/Transportation/Automated-Traffic-Volume-Counts/7ym2-wayt) |
| LADOT Traffic Counts Summary | Los Angeles intersections; counts by approach direction; through December 2016, not updated since | open download | CC0 1.0 | [data.lacity.org](https://data.lacity.org/Transportation/LADOT-Traffic-Counts-Summary/94wu-3ps3) |
| Caltrans PeMS | California freeway detector stations; 5-minute flow per station (see speeds below) | open download | Not stated on page | [pems.dot.ca.gov](https://pems.dot.ca.gov/) |
| TomTom Traffic Volumes sample | London area, Austin, Los Angeles and Melbourne; modeled AADT estimates per directional road segment (one value for each direction of travel), built using machine learning from TomTom map data, probe data and historical automatic traffic counter data, with a profile for every hour of every day of the week; years: see listing | free sample | TomTom terms and conditions | [Databricks Marketplace](https://marketplace.databricks.com/details/402bfd69-8015-4d8b-8420-a1856792f9a1/TomTom_Traffic-Volumes) |

## Where can I find historical road speed data by segment and hour?

Caltrans PeMS publishes 5-minute speeds from freeway detectors in California. NPMRDS has 5-minute probe speeds on the National Highway System, but only for FHWA, state DOTs and metropolitan planning organizations (MPOs). New York and Chicago publish open speed archives. Commercial segment speeds are available as free samples.

| Source | What it covers | Access | License | Link |
|---|---|---|---|---|
| Caltrans Performance Measurement System (PeMS) | California freeway stations in 9 districts; 5-minute flow, occupancy and speed; only recent files while PeMS is being upgraded | open download | Not stated on page | [pems.dot.ca.gov](https://pems.dot.ca.gov/) |
| National Performance Management Research Data Set (NPMRDS) | National Highway System in all 50 states, DC and Puerto Rico; 5-minute speeds and travel times on over 400,000 segments for passenger vehicles and trucks; 2011 to present | restricted: acquired by FHWA and provided to state DOTs and MPOs, sign-in with a RITIS account | Not stated on page | [npmrds.ritis.org](https://npmrds.ritis.org/) |
| NYC DOT Traffic Speeds | New York City monitored links; archive of real-time link speeds and travel times; on the portal since 2017 | open download | Not stated on page | [data.cityofnewyork.us](https://data.cityofnewyork.us/Transportation/DOT-Traffic-Speeds/i4gi-tjb9) |
| Chicago Traffic Tracker historical congestion estimates | Over 1,000 Chicago arterial segments; speeds estimated from CTA bus GPS; February 2018 to September 2023 (a separate file runs from 2024 into 2026 and is no longer updated) | open download | City of Chicago terms of use | [data.cityofchicago.org](https://data.cityofchicago.org/Transportation/Chicago-Traffic-Tracker-Historical-Congestion-Esti/sxs8-h27x) |
| TomTom Traffic Stats sample | London area, Austin, Los Angeles and Melbourne; historical traffic speeds for directional road segments, measured from probe vehicles; years: see listing | free sample | TomTom terms and conditions | [Databricks Marketplace](https://marketplace.databricks.com/details/2fef5730-7ec7-498f-bd46-e53d5eb61e53/TomTom_Traffic-Stats) |

## Is there a free sample of floating car or probe data?

Yes, but the free probe-based data I found is aggregated to road segments: NPMRDS for agencies, the Chicago Traffic Tracker's bus GPS speeds and free commercial samples on Databricks Marketplace. For individual vehicle tracks, NGSIM and I-24 MOTION publish trajectories taken from video, which are not probe data.

| Source | What it covers | Access | License | Link |
|---|---|---|---|---|
| Precisely StreetPro Traffic USA Sample | San Francisco area; typical traffic density per road segment for every hour and day of the week, from floating car data (a sampled count of vehicles, not total traffic); updated quarterly | free sample | Precisely trial evaluation terms | [Databricks Marketplace](https://marketplace.databricks.com/details/db56e25e-7d26-45a8-892c-3d13bfa17b62/Precisely_StreetPro-Traffic-USA-Sample) |
| NPMRDS | Probe-based speeds and travel times on the National Highway System (see speeds above) | restricted | Not stated on page | [npmrds.ritis.org](https://npmrds.ritis.org/) |
| Chicago Traffic Tracker | Arterial segment speeds from CTA bus GPS (see speeds above) | open download | City of Chicago terms of use | [data.cityofchicago.org](https://data.cityofchicago.org/Transportation/Chicago-Traffic-Tracker-Historical-Congestion-Esti/sxs8-h27x) |
| Next Generation Simulation (NGSIM) vehicle trajectories | Southbound US 101 and Lankershim Boulevard in Los Angeles, eastbound I-80 in Emeryville, Peachtree Street in Atlanta; vehicle positions, speed and lane from synchronized video cameras | open download | CC BY-SA 3.0 | [data.transportation.gov](https://data.transportation.gov/Automobiles/Next-Generation-Simulation-NGSIM-Vehicle-Trajector/8ect-6jqj) |
| I-24 MOTION "INCEPTION" v1.0.0 | Four miles of I-24 in the Nashville area, Tennessee; vehicle trajectories from 294 cameras | free account (approval within one business day) | Not stated on page | [i24motion.org](https://i24motion.org/data) |

## Where can I get historical traffic incident data?

US Accidents on Kaggle covers 49 states from February 2016 to March 2023 in one file. Some cities archive their live incident feeds, for example Austin since 2017. Closures and work zones come from state feeds such as Caltrans LCS and the USDOT WZDx format.

| Source | What it covers | Access | License | Link |
|---|---|---|---|---|
| US Accidents | 49 states; about 7.7 million incident records collected from streaming traffic incident APIs; February 2016 to March 2023 | open download | CC BY-NC-SA 4.0 | [kaggle.com](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents) |
| Austin Real-Time Traffic Incident Reports | Austin and Travis County, Texas; incident type, location and status, updated every 5 minutes; September 2017 to 2026 | open download | Not stated on page | [data.austintexas.gov](https://data.austintexas.gov/Transportation-and-Mobility/Real-Time-Traffic-Incident-Reports/dx9v-zd7x) |
| Caltrans Lane Closure System (LCS) | California State Highway System; current lane, ramp and road closures plus approved closures for the next 7 days, every five minutes (CSV, JSON, TXT, XML); current feed, not an archive | open download | Caltrans conditions of use; no charge | [cwwp2.dot.ca.gov](https://cwwp2.dot.ca.gov/documentation/lcs/lcs.htm) |
| USDOT Work Zone Data Exchange (WZDx) | Specification for work zone feeds published by road agencies; v4.2 from February 2023; coverage depends on each agency | open specification | Not stated on page | [transportation.gov](https://www.transportation.gov/av/data/wzdx) |
| Waze for Cities | Driver reports of incidents, closures and congestion; live data feeds and historical data in Google Cloud for partners | partner program | Not stated on page | [waze.com](https://www.waze.com/partners/wazeforcities) |

## Where can I get origin-destination and commuting flow data?

Census LODES gives home-to-work job counts between census blocks for every state, from 2002 to 2024 (years vary by state). ACS commuting flows give county-to-county flows. CTPP gives flows down to census tracts with travel mode. For trips of all purposes, use NHTS. For city trips by taxi and for-hire vehicle, use the NYC TLC trip records. For trip matrices between zones you draw yourself, TomTom O/D Analysis has a 30-day free trial.

| Source | What it covers | Access | License | Link |
|---|---|---|---|---|
| LEHD Origin-Destination Employment Statistics (LODES) | All states, DC and Puerto Rico; job counts between home and work census blocks; 2002 to 2024 for California in LODES8, years vary by state | open download | Not stated on page | [lehd.ces.census.gov](https://lehd.ces.census.gov/data/) |
| ACS commuting flows | US and Puerto Rico; residence county to workplace county flows; 5-year tables, latest 2016 to 2020, archive back to 1990 | open download | Not stated on page | [census.gov](https://www.census.gov/topics/employment/commuting/guidance/flows.html) |
| Census Transportation Planning Products (CTPP) | Counties, places, census tracts and traffic analysis zones (TAZs); worker flows between home and work with travel mode; 2000, 2006 to 2010 and 2012 to 2016 datasets. The AASHTO data site it links to showed a blank server page when checked | open download | Not stated on page | [fhwa.dot.gov](https://www.fhwa.dot.gov/planning/census_issues/ctpp/) |
| National Household Travel Survey (NHTS) | National sample of households; every trip over 24 hours with purpose, mode, travel time and time of day; 1983, 1990, 1995, 2001, 2009, 2017 and 2022. The download site (nhts.ornl.gov) did not respond when checked | public data | Not stated on page | [highways.dot.gov](https://highways.dot.gov/policy/policy-information/data-programs/national-household-travel-survey-nhts) |
| NYC TLC Trip Record Data | New York City taxis and for-hire vehicles; pickup and drop-off times and locations per trip; 2009 to 2026 (Parquet) | open download | Not stated on page | [nyc.gov](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) |
| BTS Daily Mobility Statistics | National, state and county; daily trip counts by distance band from mobile device data; January 2019 to April 2024 | open download | Public domain (US government) | [data.bts.gov](https://data.bts.gov/Research-and-Statistics/Daily-Mobility-Statistics/w96p-f2qv) |
| TomTom O/D Analysis | Regions you define in GeoJSON; origin-destination trip matrices between each pair of regions, including trips that pass through a "via" region, from anonymized floating car data; 30-day free trial through the TomTom MOVE Portal | free trial | TomTom terms and conditions | [docs.tomtom.com](https://docs.tomtom.com/od-analysis/documentation/v1/product-information/introduction?utm_source=github&utm_medium=referral&utm_content=awesome-traffic-data) |

## Where can I get US crash data?

For fatal crashes nationwide use NHTSA FARS (1975 to 2024). For a national sample of police-reported crashes of all severities use NHTSA CRSS (2016 to 2024). City portals and state systems add crash locations for every severity.

| Source | What it covers | Access | License | Link |
|---|---|---|---|---|
| NHTSA Fatality Analysis Reporting System (FARS) | All states; census of fatal motor vehicle traffic crashes; 1975 to 2024 | open download | Not stated on page | [nhtsa.gov](https://www.nhtsa.gov/research-data/fatality-analysis-reporting-system-fars) |
| NHTSA Crash Report Sampling System (CRSS) | National probability sample of police-reported crashes, from property damage only to fatal; about 120 coded data elements; 2016 to 2024 | open download | Not stated on page | [nhtsa.gov](https://www.nhtsa.gov/crash-data-systems/crash-report-sampling-system) |
| NYC Motor Vehicle Collisions: Crashes | New York City; police-reported crashes with location, injuries, deaths and contributing factors; July 2012 to 2026 | open download | Not stated on page | [data.cityofnewyork.us](https://data.cityofnewyork.us/Public-Safety/Motor-Vehicle-Collisions-Crashes/h9gi-nx95) |
| Chicago Traffic Crashes: Crashes | Chicago streets under CPD jurisdiction; crash records with posted speed limit, weather, lighting and road conditions; citywide from September 2017 to 2026 | open download | City of Chicago terms of use | [data.cityofchicago.org](https://data.cityofchicago.org/Transportation/Traffic-Crashes-Crashes/85ca-t3if) |
| LAPD Traffic Collision Data from 2010 to Present | Los Angeles; collision records with location and victim details; January 2010 to March 2025, no longer updated after LAPD changed records systems | open download | CC0 1.0 | [data.lacity.org](https://data.lacity.org/Public-Safety/Traffic-Collision-Data-from-2010-to-Present/d5tf-ez2w) |
| Transportation Injury Mapping System (TIMS) | California; SWITRS crash records with maps and query tools; 2024 final, 2025 and 2026 provisional | free account | Not stated on page | [tims.berkeley.edu](https://tims.berkeley.edu/) |
| TxDOT Crash Records Information System (CRIS) | Texas; crash records from police crash reports; previous 10 years | open query tool; free registration for bulk CSV extracts | Not stated on page | [txdot.gov](https://www.txdot.gov/data-maps/crash-reports-records/crash-data-analysis-statistics.html) |
| Dataflix Safety & Behavior Dataset | United States and Canada per the listing; built from NHTSA, NCSA and BEA data; daily, from 2019 | free listing | Dataflix dataset license | [Databricks Marketplace](https://marketplace.databricks.com/details/58d90d21-ce41-4ab4-a1b4-cd236115a210/Dataflix-Inc_Safety-Behavior-Dataset) |

## Where can I get a road network with attributes?

OpenStreetMap has an open road network for the whole US. Overture Maps publishes a global transportation network as GeoParquet with speed limits and access rules. HPMS (above) adds federal attributes such as AADT, lanes and speed limit on federal-aid roads.

| Source | What it covers | Access | License | Link |
|---|---|---|---|---|
| OpenStreetMap, Geofabrik US extract | US roads and other mapped features with tags; one PBF file (OpenStreetMap's compressed binary format) for the whole country (11.5 GB when checked), refreshed within a day | open download | ODbL 1.0 ([OSM copyright](https://www.openstreetmap.org/copyright)) | [download.geofabrik.de](https://download.geofabrik.de/north-america/us/index.html) |
| Census TIGER/Line Shapefiles | All states; road lines in the ROADS, PRIMARYROADS and PRISECROADS layers; shapefiles from 2007 to 2026 | open download | Not stated on page | [census.gov](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html) |
| Overture Maps transportation theme | Global segments and connectors with speed limits, access and turn restrictions; monthly releases as GeoParquet (also on the [AWS Open Data Registry](https://registry.opendata.aws/overture/)) | open download | CDLA Permissive v2; ODbL for data derived from OpenStreetMap | [docs.overturemaps.org](https://docs.overturemaps.org/guides/transportation/) |
| FHWA HPMS | Federal-aid system road sections with AADT, lanes, speed limit and functional class (see volumes above) | open download | Not stated on page | [highways.dot.gov](https://highways.dot.gov/policy/policy-information/data-programs/hpms) |
| TomTom Orbis Maps sample | London area, Austin and Los Angeles; road network | free sample | TomTom terms and conditions | [Databricks Marketplace](https://marketplace.databricks.com/details/c67659f9-b681-4c5b-a1f6-50a422102dd9/TomTom_Orbis-Maps) |
| Precisely StreetPro Navigation Premium USA Sample | San Francisco area; navigable road network for point-to-point routes and isochrones; updated quarterly | free sample | Precisely trial evaluation terms | [Databricks Marketplace](https://marketplace.databricks.com/details/e1298eff-03d5-4392-82a0-61040d80b0d6/Precisely_StreetPro-Navigation-Premium-USA-Sample) |

## Free samples on data marketplaces

Databricks Marketplace has free traffic data samples from TomTom and Precisely and a free crash dataset from Dataflix. TomTom has three free sample listings there: Traffic Stats, Traffic Volumes and Orbis Maps. The Traffic Stats and Traffic Volumes samples cover the London area, Austin, Los Angeles and Melbourne; the Orbis Maps sample covers the London area, Austin and Los Angeles. Precisely's US samples cover the San Francisco area.

| Source | What it covers | Access | License | Link |
|---|---|---|---|---|
| TomTom Traffic Stats | Historical traffic speeds for directional road segments, measured from probe vehicles; London area, Austin, Los Angeles and Melbourne | free sample | TomTom terms and conditions | [Databricks Marketplace](https://marketplace.databricks.com/details/2fef5730-7ec7-498f-bd46-e53d5eb61e53/TomTom_Traffic-Stats) |
| TomTom Traffic Volumes | Modeled AADT estimates per directional road segment, built using machine learning from TomTom map data, probe data and historical automatic traffic counter data, with a profile for every hour of every day of the week; London area, Austin, Los Angeles and Melbourne | free sample | TomTom terms and conditions | [Databricks Marketplace](https://marketplace.databricks.com/details/402bfd69-8015-4d8b-8420-a1856792f9a1/TomTom_Traffic-Volumes) |
| TomTom Orbis Maps | Road network; London area, Austin and Los Angeles | free sample | TomTom terms and conditions | [Databricks Marketplace](https://marketplace.databricks.com/details/c67659f9-b681-4c5b-a1f6-50a422102dd9/TomTom_Orbis-Maps) |
| Precisely StreetPro Traffic USA Sample | Typical traffic density per road segment by hour and day of week; San Francisco area | free sample | Precisely trial evaluation terms | [Databricks Marketplace](https://marketplace.databricks.com/details/db56e25e-7d26-45a8-892c-3d13bfa17b62/Precisely_StreetPro-Traffic-USA-Sample) |
| Precisely StreetPro Navigation Premium USA Sample | Navigable road network; San Francisco area | free sample | Precisely trial evaluation terms | [Databricks Marketplace](https://marketplace.databricks.com/details/e1298eff-03d5-4392-82a0-61040d80b0d6/Precisely_StreetPro-Navigation-Premium-USA-Sample) |
| Dataflix Safety & Behavior Dataset | Crash and driver behavior data built from NHTSA, NCSA and BEA sources | free listing | Dataflix dataset license | [Databricks Marketplace](https://marketplace.databricks.com/details/58d90d21-ce41-4ab4-a1b4-cd236115a210/Dataflix-Inc_Safety-Behavior-Dataset) |

To load the TomTom samples, follow the [get-started guide for Databricks](https://www.tomtom.com/newsroom/product-focus/get-started-with-tomtom-traffic-and-maps-on-databricks/?utm_source=github&utm_medium=referral&utm_content=awesome-traffic-data). The code in [tomtom-data-examples](https://github.com/tomtom-international/tomtom-data-examples) has notebooks for the TomTom samples. The code is Apache-2.0 but does not cover the data: data use is governed by the TomTom terms and conditions.

### Trials outside marketplaces

| Source | What it covers | Access | License | Link |
|---|---|---|---|---|
| TomTom MOVE Portal | Traffic Stats and O/D Analysis in the browser: historical speeds and travel times for roads you select, and origin-destination trip matrices between regions you define; 30-day free trial | free trial | TomTom terms and conditions | [docs.tomtom.com](https://docs.tomtom.com/od-analysis/documentation/v1/product-information/introduction?utm_source=github&utm_medium=referral&utm_content=awesome-traffic-data) |
| INRIX IQ | Mobility analytics applications to explore and visualize location data; sign-up page says no credit card is needed | free account (evaluation terms) | INRIX IQ terms of use and evaluation terms | [iq.inrix.com](https://iq.inrix.com/) |

## Worked examples

- [Traffic exposure per road segment in pandas](https://dev.to/lovedata83/traffic-exposure-per-road-segment-in-pandas-hfc): vehicle-miles per segment and hour from AADT, rolled up to areas.
- [What insurers get wrong with traffic data in claims analysis](https://dev.to/lovedata83/what-insurers-get-wrong-with-traffic-data-in-claims-analysis-56co): six mistakes when you look up the traffic at one place and time, with SQL and Python.
- [How current is traffic data?](https://dev.to/lovedata83/how-current-is-traffic-data-real-time-historical-and-road-data-freshness-explained-3hk8): what to ask about updates, periods and versions.
- [road-network-geoparquet](https://github.com/lovedata1983-hash/road-network-geoparquet): a Los Angeles County road network with AADT per segment in GeoParquet.

## Other lists

- [graphhopper/open-traffic-collection](https://github.com/graphhopper/open-traffic-collection): open data resources for traffic information.
- [KEYAGO/nationwide-traffic-counts-aadt-collection](https://github.com/keyago/nationwide-traffic-counts-aadt-collection): links to AADT volumes on national roads by country.
- [EFS-OpenSource/awesome-trajectory-datasets](https://github.com/EFS-OpenSource/awesome-trajectory-datasets): open trajectory datasets for road traffic.

## Contributing

Add a source by pull request. Every entry needs a working link and its access terms; see [CONTRIBUTING.md](CONTRIBUTING.md). A weekly workflow checks every link.

## License

The text of this list is [CC BY 4.0](LICENSE). The linked data keep their own licenses.

Repository: <https://github.com/lovedata1983-hash/awesome-traffic-data>
