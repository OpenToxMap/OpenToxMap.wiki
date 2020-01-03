This page will be used to track the data-sets used in the original site and replacements.

[Web Map](https://seankmcg.maps.arcgis.com/home/webmap/viewer.html?webmap=cc64fc2335d54830b4b830054c278bf7) of current data inventory

# Data Descriptions from Original Site

The following list of data is from the last [Internet Archive](https://web.archive.org/web/20191214030326/https://toxmap.nlm.nih.gov/toxmap/faq/2009/08/what-data-sources-does-toxmap-use.html) capture of the TOXMAP application before it being decommissioned on December 14th, 2019.

In each section there are links to applications or the data in different formats.

## Toxic Release Inventory (TRI)
TOXMAP uses the TRI data from the 2016 National Analysis dataset

**Update Frequency:** Monthly

**Available as:**
- [GeoJSON](https://opendata.arcgis.com/datasets/2c4a0b5f85b945f8a67125e6a93fa7fe_23.geojson)
- [WMS](https://geodata.epa.gov/arcgis/services/OEI/FRS_INTERESTS/MapServer/WMSServer?request=GetCapabilities&service=WMS)
- [GeoService](https://geodata.epa.gov/arcgis/rest/services/OEI/FRS_INTERESTS/MapServer/)
- JSON
- [CSV](https://opendata.arcgis.com/datasets/2c4a0b5f85b945f8a67125e6a93fa7fe_23.csv?outSR=%7B%22latestWkid%22%3A4269%2C%22wkid%22%3A4269%7D)
- [SHP](https://opendata.arcgis.com/datasets/2c4a0b5f85b945f8a67125e6a93fa7fe_23.zip?outSR=%7B%22latestWkid%22%3A4269%2C%22wkid%22%3A4269%7D)

## EPA's CERCLIS & FRS
Information about Superfund sites, such as the current status of cleanup efforts, cleanup milestones reached, and amounts of liquid and solid media treated at sites on the National Priorities List (NPL) or under consideration for the NPL.

TOXMAP plots the location of TRI facilities using addresses and coordinates from the EPA's Facility Registry System (FRS). The FRS is a centrally managed database that identifies facilities, sites or places subject to environmental regulations or of environmental interest.

**[Metadata](https://www.arcgis.com/home/item.html?id=e2442b425b114b7588bdb27ba128af95)**

**Update Frequency:** Unknown

**Available as:**
- [GeoJSON](https://opendata.arcgis.com/datasets/e2442b425b114b7588bdb27ba128af95_7.geojson)
- [WMS](https://geodata.epa.gov/arcgis/services/OEI/FRS_INTERESTS/MapServer/WMSServer?request=GetCapabilities&service=WMS)
- [GeoService](https://geodata.epa.gov/arcgis/rest/services/OEI/FRS_INTERESTS/MapServer/7/query?outFields=*&where=1%3D1)
- [CSV](https://opendata.arcgis.com/datasets/e2442b425b114b7588bdb27ba128af95_7.csv?outSR=%7B%22latestWkid%22%3A4269%2C%22wkid%22%3A4269%7D)
- [SHP](https://opendata.arcgis.com/datasets/e2442b425b114b7588bdb27ba128af95_7.zip?outSR=%7B%22latestWkid%22%3A4269%2C%22wkid%22%3A4269%7D)

## US Census
TOXMAP Census data from 2000 and 2010 which includes selected details about county-level demographics (age, male/female ratio, population and race/ethnicity). The Native Lands layer is also comprised of data from the US Census.

## National Cancer Institute SEER
NCI's cancer and disease mortality data.

## EPA's Air Markets Program Data (AMPD)
A publicly-available data system from the EPA Clean Air Markets program. TOXMAP displays all facilities in all programs covered in the AMPD in 2017 whose primary or secondary fuel type is coal-related (e.g., Coal, Coal Refuse, and Petroleum Coke).

**[Potential Source Website for Spatial](https://ampd.epa.gov/ampd/)**

## Energy Information Administration (EIA)
Coal plants in TOXMAP link to their associated record in the EIA Electricity Data Browser.

**[Potential Source Website](https://www.eia.gov/state/maps.php)**
**[Electricity Data Browser](https://www.eia.gov/electricity/data/browser/#/plant/3845)**

## Hazardous Substances Databank (HSDB)
A comprehensive toxicological information on more than 4,700 chemicals. Data in HSDB are peer-reviewed, and are derived and referenced from a core set of books, government documents, technical reports and selected primary journal literature. For more information, see the HSDB Fact Sheet.

**[Potential Source](https://www.nlm.nih.gov/databases/download/hsdb.html)**

## The Bureau of Economic Analysis (BEA)
Part of the US Department of Commerce, publishes the per capita personal income data used by TOXMAP.

## National Atlas of the United States of America (USGS)
Now part of The National Map for 1990 county-level demographics (age, male/female ratio, population and race/ethnicity) and can be found in its original form on the US Census Bureau's website.

## Environment and Climate Change Canada
Published data from the NPRI, Canada's legislated, publicly accessible inventory of pollutant releases (to air, water and land), disposals and transfers for recycling.

**[Metadata](https://open.canada.ca/data/en/dataset/3b7dd693-52dc-4e55-828f-37c8172f009b)**

**Available as:**
- [WMS](https://maps-cartes.ec.gc.ca/arcgis/services/NPRI_INRP/NPRI_INRP/MapServer/WMSServer?request=GetCapabilities&service=WMS&layers=5&legend_format=image/png&feature_info_type=text/html)
- [GeoService](https://maps-cartes.ec.gc.ca/arcgis/rest/services/NPRI_INRP/NPRI_INRP/MapServer/)
- [CSV](http://data.ec.gc.ca/data/substances/plansreports/national-pollutant-release-inventory-npri-geographic-distribution-of-npri-reporting-facilities/national-pollutant-release-inventory-npri-geographic-distribution-of-npri-reporting-facilities-mapping-service/npri-geo-lastest-reported-facilities.csv)
- [Excel](http://data.ec.gc.ca/data/substances/plansreports/national-pollutant-release-inventory-npri-geographic-distribution-of-npri-reporting-facilities/national-pollutant-release-inventory-npri-geographic-distribution-of-npri-reporting-facilities-mapping-service/Npri-geo-lastest-reported-facilities.xlsx)

## Nuclear Regulatory Commission
Commercial nuclear power plant data found in TOXMAP.

# Data To Do's

- [ ] Inspect the TRI data to see if one of the ID's in the existing coal plant data can be linked to records in the [Electricity Data Browser](https://www.eia.gov/electricity/data/browser)
