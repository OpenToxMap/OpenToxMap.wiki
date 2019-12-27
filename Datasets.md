This page will be used to track the data-sets used in the original site and replacements.

# Data Sources

| Dataset        |  Update Frequency | GeoJSON | WMS | Esri REST | JSON | CSV | SHP |
| -------------- | :---------------: | :-----: | :--: | :------: |:---: | :---: | :----: |
| [Toxic Release Inventory (TRI)](https://edg.epa.gov/metadata/catalog/search/resource/details.page?uuid=%7BFA9226D4-30CB-4DC5-AEA9-FCB2A03CA7C5%7D) | Monthly | [Y](https://opendata.arcgis.com/datasets/2c4a0b5f85b945f8a67125e6a93fa7fe_23.geojson) | [Y](https://geodata.epa.gov/arcgis/services/OEI/FRS_INTERESTS/MapServer/WMSServer?request=GetCapabilities&service=WMS) | [Y](https://geodata.epa.gov/arcgis/rest/services/OEI/FRS_INTERESTS/MapServer/23/query?outFields=*&where=1%3D1) | | [Y](https://opendata.arcgis.com/datasets/2c4a0b5f85b945f8a67125e6a93fa7fe_23.csv?outSR=%7B%22latestWkid%22%3A4269%2C%22wkid%22%3A4269%7D) | [Y](https://opendata.arcgis.com/datasets/2c4a0b5f85b945f8a67125e6a93fa7fe_23.zip?outSR=%7B%22latestWkid%22%3A4269%2C%22wkid%22%3A4269%7D) |
| [Superfund Sites](https://www.epa.gov/superfund/national-priorities-list-npl-sites-state) | | | |[Y](https://services.arcgis.com/cJ9YHowT8TU7DUyn/ArcGIS/rest/services/Superfund_National_Priorities_List_(NPL)_Sites_with_Status_Information/FeatureServer/0) | | | |
| US Census Data | | | | | | | |
| National Cancer Institute SEER | | | | | | | |
| EPA's Air Markets Program Data | | | | | | | |
| Energy Information Administration (EIA) - Coal Plants | | | | | | | |
| EPA's Facility Registry System (FRS) | | | | | | | |
| Hazardous Substances Databank (HSDB) | | | | | | | |
| The Bureau of Economic Analysis (BEA) | | | | | | | |
| National Atlas of the United States of America (USGS) | | | | | | | |
| Environment and Climate Change Canada | | | | | | | |
| Nuclear Regulatory Commission | | | | | | | |

[Web Map](https://seankmcg.maps.arcgis.com/home/webmap/viewer.html?webmap=cc64fc2335d54830b4b830054c278bf7) of current data inventory

# Data Descriptions from Original Site

The following list of data is from the last [Internet Archive](https://web.archive.org/web/20191214030326/https://toxmap.nlm.nih.gov/toxmap/faq/2009/08/what-data-sources-does-toxmap-use.html) capture of the TOXMAP application before it being decommissioned on December 14th, 2019.  

* **Toxic Release Inventory (TRI)** - TOXMAP uses the TRI data from the 2016 National Analysis dataset

* **EPA's CERCLIS** - Information about Superfund sites, such as the current status of cleanup efforts, cleanup milestones reached, and amounts of liquid and solid media treated at sites on the National Priorities List (NPL) or under consideration for the NPL.

* **US Census** - TOXMAP Census data from 2000 and 2010 which includes selected details about county-level demographics (age, male/female ratio, population and race/ethnicity). The Native Lands layer is also comprised of data from the US Census.

* **National Cancer Institute SEER** - NCI's cancer and disease mortality data.

* **EPA's Air Markets Program Data (AMPD)** - A publicly-available data system from the EPA Clean Air Markets program. TOXMAP displays all facilities in all programs covered in the AMPD in 2017 whose primary or secondary fuel type is coal-related (e.g., Coal, Coal Refuse, and Petroleum Coke).

* **Energy Information Administration (EIA)** - Coal plants in TOXMAP link to their associated record in the EIA Electricity Data Browser.

* **EPA's Facility Registry System (FRS)** - TOXMAP plots the location of TRI facilities using addresses and coordinates from the EPA's Facility Registry System (FRS). The FRS is a centrally managed database that identifies facilities, sites or places subject to environmental regulations or of environmental interest.

* **Hazardous Substances Databank (HSDB)** - A comprehensive toxicological information on more than 4,700 chemicals. Data in HSDB are peer-reviewed, and are derived and referenced from a core set of books, government documents, technical reports and selected primary journal literature. For more information, see the HSDB Fact Sheet.

* **The Bureau of Economic Analysis (BEA)** - Part of the US Department of Commerce, publishes the per capita personal income data used by TOXMAP.

* **National Atlas of the United States of America (USGS)** - (now part of The National Map) for 1990 county-level demographics (age, male/female ratio, population and race/ethnicity) and can be found in its original form on the US Census Bureau's website.

* **Environment and Climate Change Canada** - published data from the NPRI, Canada's legislated, publicly accessible inventory of pollutant releases (to air, water and land), disposals and transfers for recycling.

* **Nuclear Regulatory Commission** - commercial nuclear power plant data found in TOXMAP.