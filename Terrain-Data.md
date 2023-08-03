# Terrain Data

PLEASE ADD TO THIS LIST! We are looking for any free terrain data for anywhere in the world! Please include links. Also PLEASE INCLUDE THE LICENSE IF YOU KNOW IT! If you're not sure, add a link anyway! If it's obviously NOT free data, then don't add it, please.



## SRTM 90m

CGIAR-CSI's post-processed claims to be the "highest quality SRTM dataset available." [More info: PROCESSED SRTM DATA VERSION 4.1](http://www.cgiar-csi.org/data/srtm-90m-digital-elevation-database-v4-1)

License excerpt: 

```
DISTRIBUTION

Users are  prohibited from  any commercial,  non-free resale,  or redistribution
without explicit written permission from CIAT. Ushttp://research.bpcrc.osu.edu/GDG/gimpdem.phpers should acknowledge CIAT  as
the source used  in the creation  of any reports,  publications, new data  sets,
derived products, or services resulting from the use of this data set. CIAT also
request  reprints of  any publications  and notification  of any  redistributing
efforts.   For commercial  access to  the data,  send requests  to Andy   Jarvis
(a.jarvis@cgiar.org).

Citations should be made as follows:

Jarvis A., H.I. Reuter, A.  Nelson, E. Guevara, 2008, Hole-filled  seamless SRTM
data V4, International  Centre for Tropical  Agriculture (CIAT), available  from
http://srtm.csi.cgiar.org/.
```

## NASADEM 30m

NASADEM global (Merged DEM Global 1 arc second) 2020 update:
https://lpdaac.usgs.gov/news/release-nasadem-data-products/

"NASADEM extends the legacy of the Shuttle Radar Topography Mission (SRTM) by improving the digital elevation model (DEM) height accuracy and data coverage as well as providing additional SRTM radar-related data products. The improvements were achieved by reprocessing the original SRTM radar signal data and telemetry data with updated algorithms and auxiliary data not available at the time of the original SRTM processing."

NASADEM are distributed in 1° by 1° tiles and consist of all land between 60° N and 56° S latitude. This accounts for about 80% of Earth’s total landmass.

## SRTM 30m

NASA global 2014/15 update:
http://www2.jpl.nasa.gov/srtm/

Since September 2015 the whole SRTM data is available with a resolution of 30 meters worldwide and void-filled.
Direct download: http://e4ftl01.cr.usgs.gov/SRTM/SRTMGL1.003/2000.02.11/

[A Cartographic Perspectives article from 2010 with a useful list of sources](http://cartoperspectives.org/index.php/journal/article/viewFile/116/176)

## SRTM30 plus / SRTM15 plus

Note: this is confusing, as here SRTM30 means 30 seconds = 1 km. In the NASA article above, they are in the process of releasing a "SRTM Plus" 30 this year, which means 30 meters.

Global combined [topography/bathymetry data set in 30 second / 15 second resolution](http://topex.ucsd.edu/WWW_html/srtm30_plus.html), combining the following data sources:

Topography:
* USGS SRTM30
* [GTOPO30](http://www1.gsi.go.jp/geowww/globalmap-gsi/gtopo30/gtopo30.html)

Bathymetry:
* [Smith and Sandwell 1 minute grid](http://topex.ucsd.edu/WWW_html/mar_topo.html)
* [LDEO Ridge Multibeam Synthesis Project](http://ocean-ridge.ldeo.columbia.edu/general/html/home.html)
* [JAMSTEC Data Site for Research Cruises](http://www.jamstec.go.jp/cruisedata/e/)
* [NGDC Coastal Relief Model](http://www.ngdc.noaa.gov/mgg/coastal/coastal.html)
* [International Bathymetric Chart of the Oceans](http://www.ngdc.noaa.gov/mgg/bathymetry/arctic/arctic.html)
* [GERBCO General Bathymetric Chart of the Oceans](https://www.gebco.net)

## CleanTOPO2

Global combined [topography/bathymetry data set based on SRTM30, manually edited by Tom Patterson](http://www.shadedrelief.com/cleantopo2/index.html) of the US National Park Service to remove artifacts and balance the different levels of details. Specifically for use in cartography.

## Viewfinder Panoramas

Global coverage cleaned and combined from multiple sources, similar to what OpenTerrain is trying to do:
http://viewfinderpanoramas.org/dem3.html


## EarthEnv-DEM90

A 90m worldwide dataset derived from the CGIAR and ASTER datasets.
Available from http://www.earthenv.org/DEM.html

Description:

> "...a compilation dataset constructed via rigorous techniques by which ASTER GDEM2 and CGIAR-CSI v4.1 products were fused into a quality-enhanced, consistent grid of elevation estimates that spans ∼91% of the globe. EarthEnv-DEM90 was assembled using methods for seamlessly merging input datasets, thoroughly filling voids, and smoothing data irregularities (e.g. those caused by DEM noise) from the approximated surface."

Research paper describing the creation methods: [EarthEnv-DEM90: A nearly-global, void-free, multi-scale smoothed, 
90m digital elevation model from fused ASTER and SRTM data](http://www.researchgate.net/publication/259135511_EarthEnv-DEM90_A_nearly-global_void-free_multi-scale_smoothed_90m_digital_elevation_model_from_fused_ASTER_and_SRTM_data)


## Search tool
A global search tool visualising which countries are covered by which datasets:
http://www.imagico.de/map/demsearch.php

##  
## Other sources

* http://earthexplorer.usgs.gov/ has links to more DEM and LIDAR data sources
* [GEBCO bathymetry](http://www.gebco.net/data_and_products/gridded_bathymetry_data/gebco_30_second_grid/)
* There's a [list of datasets](http://www.laszip.org/#download-laz-data) on laszip.org
* [National LiDAR Datasets Wikipedia Page](http://en.wikipedia.org/wiki/National_lidar_dataset)

### North & South America

* USA
 * [Alaska](http://maps.dggs.alaska.gov/lidar)
 * [Interagency Elevation Inventory](http://www.coast.noaa.gov/inventory/#) - Doesn't host data but tells you who does.  A lot of these datasets are located in a GIS office somewhere and if you call and ask.  Some just ask for a hard drive and return shipping, others charge between $50 - $500, some charge more, and some charge a ridiculous amount.
 * Minnesota - [LiDAR Elevation Data for Minnesota](http://www.mngeo.state.mn.us/chouse/elevation/lidar.html) has LiDAR data for most of Minnesota, including the Twin Cities.
 * New York City - One-foot DEM derived from LiDAR [NYC DEM](https://data.cityofnewyork.us/City-Government/1-foot-Digital-Elevation-Model-DEM-/dpc8-z3jc)
 * [Nationwide LiDAR Dataset Wikipedia Page] (https://en.wikipedia.org/wiki/National_Lidar_Dataset_(United_States)) - Links to web portals.
 * [NOAA Digital Coast](http://coast.noaa.gov/dataregistry/search/collection) - Hosts NOAA and FEMA LiDAR in addition to assorted bathymetric datasets.
 * Pennsylvania - [PAMAP Lidar Elevation Data](http://www.dcnr.state.pa.us/topogeo/pamap/lidar/index.htm)
 * Washington - [Puget Sound LiDAR Consortium](http://pugetsoundlidar.ess.washington.edu/) has lots of LiDAR data for Western WA. They do require an account (free registration) to download the data.
 * [National Map](http://viewer.nationalmap.gov/viewer/) - In the process of updating elevation data to higher res where available.
 * [OpenTopography](http://opentopography.org) - Primarily hosts small scientific LiDAR collects but offers on-demand DEM processing and offers direct FTP access for bulk downloads if you ask.
 * [USGS EROS](http://eros.usgs.gov/elevation-products) maintains a list of large elevation datasets produced by government entities.
 * [Various US elevation datasets](https://catalog.data.gov/dataset?tags=ifsar) including the 30m, 10m and 3m NED, and some regional IFSAR derived elevation datasets.
 * [Vermont](http://vcgi.vermont.gov/opendata) Click Theme -> Elevation and Derived Products. 1m, 1.4m, 1.6m LiDAR-derived DEM, DSM, normalized DSM, Hillshade, contours, slope, and aspect. Raw LiDAR available [here](http://vcgi.vermont.gov/warehouse/products/ALL-LDR_MIX_LIDAR_STATE_ALL)


* Canada
 * Somewhat outdated [list of sources](http://canadiangis.com/data.php)
 * [Canada (~20m)](https://github.com/openterrain/openterrain/wiki/Terrain-Data)
 * [Alberta (5m)] (http://www.altalis.com/products/terrain/dem.html)

* Haiti: 2010 LiDAR data, Point Density: 3.40 pts/m2. [Info] (http://opentopo.sdsc.edu/gridsphere/gridsphere?gs_action=datasetMetadata&cid=geonlidarframeportlet&otCollectionID=OT.072010.32618.1) and [data] (http://waspftp.cis.rit.edu/). public domain: "The Haiti campaign was funded by the World Bank and the Global Facility for Disaster Recovery and Recovery (GFDRR) and have made all data available in the public domain."

### Europe
[EU-DEM (30m)](http://www.eea.europa.eu/data-and-maps/data/eu-dem)

* Austria
 - [Austria (10m)](https://www.data.gv.at/katalog/dataset/b5de6975-417b-4320-afdb-eb2a9e2a1dbf)
 - [Austria // Vienna (1m)](https://open.wien.gv.at/site/datensatz/?id=1eda4b16-05e3-43c3-b5b0-ef8276df0701)
* [Catalonia (Spain)](http://www.icc.cat/vissir3/), [Data License](http://www.icc.cat/eng/Home-ICC/Geoinformacio-digital/Sobre-la-geoinformacio-ICGC/Condicions-d-us)
* Belgium
 - [Flanders (DTM25m)](https://overheid.vlaanderen.be/producten-diensten/digitaal-hoogtemodel-dhmv)
* Czechia
 - [ČÚZK ZABAGED®](https://geoportal.cuzk.cz/(S(yebdni24oc1v3xu1ulewaxj0))/Default.aspx?lng=EN&mode=TextMeta&text=vyskopisZBG&side=vyskopis&head_tab=sekce-02-gp&menu=30) – CC BY 4.0
   - Digital Terrain Model of the Czech Republic, 5th Generation (DMR 5G) – TIN LIDAR; 0.18/0.3m mean error
   - Digital Terrain Model of the Czech Republic, 4th Generation (DMR 4G) – 5m LIDAR; 0.3/1.0 mean error
   - Digital Surface Model of the Czech Republic, 1st Generation (DMP 1G) – TIN LIDAR; 0.4/0.7 mean error
   - and other derived products (contours, INSPIRE datasets)
* Denmark
 - [Denmark DTM (10m)](http://download.kortforsyningen.dk/content/dhm-2007terr%C3%A6n-10-m-grid)
 - [Denmark DTM (1,6m)](http://download.kortforsyningen.dk/content/dhm-2007terr%C3%A6n-16-m-grid)
 - [Denmark DTM (0,4m)](http://download.kortforsyningen.dk/content/dhmterr%C3%A6n-04-m-grid)
 - [Denmark DSM (1,6m)](http://download.kortforsyningen.dk/content/dhm-2007overflade-16-m-grid)
 - [Denmark DSM (0,4m)](http://download.kortforsyningen.dk/content/dhmoverflade-04-m-grid)
 - [Danish Geodata Agency - LICENSE - all danish DEMs above](http://download.kortforsyningen.dk/content/vilkaar-og-betingelser) (in danish)
 - Want FTP access to DEMs above? - contact  @neogeografen
* Germany
 - [Berlin (DTM 2m)](http://www.stadtentwicklung.berlin.de/geoinformation/geodateninfrastruktur/de/geodienste/atom.shtml) > [ATKIS® DGM (2m-Rasterweite)](http://fbinter.stadt-berlin.de/fb/berlin/service.jsp?id=a_dgm2@senstadt&type=FEED), [custom open license (attribution)](http://www.stadtentwicklung.berlin.de/geoinformation/download/nutzIII.pdf)
 - [Hamburg (DTM 1m)](https://www.govdata.de/suchen/-/details/digitales-hohenmodell-hamburg-dgm-1), [Data licence Germany – attribution – version 2.0](https://www.govdata.de/dl-de/by-2-0)
 - [Rheinland-Pfalz (DTM 25m)](http://www.vermkv.service24.rlp.de/opendat/dgm25/dgm25.zip) > "Digitales Geländemodell 25 (DGM25)", [Data licence Germany – attribution – version 2.0](https://www.govdata.de/dl-de/by-2-0)
 - [Thüringen - 25m](http://geoportal.geoportal-th.de/hoehendaten/dgm25_landesweit_th.zip)
 - Nordrhein-Westfalen: [DTM 1m](https://open.nrw/dataset/0c6796e5-9eca-4ae6-8b32-1fcc5ae5c481bkg) or [Lidar points](https://open.nrw/dataset/a0bee703-82db-4cf8-8001-f8d76bc4b115bkg), License: [Datenlizenz Deutschland Namensnennung 2.0](https://www.govdata.de/dl-de/by-2-0)
* [Greenland (30m)](http://research.bpcrc.osu.edu/GDG/gimpdem.php), Data License: "...acknowledge the BPRC Glacier Dynamics Research Group, Ohio State University by name in presentations and publications arising from use of these data."
* France
 - [RGE ALTI (1m and 5m)](https://geoservices.ign.fr/rgealti)
 - [BD ALTI (25m)](https://geoservices.ign.fr/bdalti)
* Finland
 - [Overall download site, for FTP options]( http://kartat.kapsi.fi/)
 - [10m Full Country](http://kartat.kapsi.fi/files/korkeusmalli_10m/hila_10m/etrs89/)
 - [2m Most of the Country](http://kartat.kapsi.fi/files/korkeusmalli_2m/kaikki/etrs89/ascii_grid/)
 - [Many sources of terrain resolution. inc. Lidar data of terrain and forestry height](https://tiedostopalvelu.maanmittauslaitos.fi/tp/kartta?lang=en)
* Italy
 - [National Geoportal - 20m DTM WCS Service](http://wms.pcn.minambiente.it/wcs/dtm_20m) - 
 [Download](http://www.sinanet.isprambiente.it/it/sia-ispra/download-mais/dem20/view)
 - [Autonomous Province Bolzano/Bozen, South Tyrol - 2.5m DTM](http://www.provinz.bz.it/natur-raum/themen/landeskartografie-download.asp) cc-by 3.0
 - [Autonomous Province Bolzano/Bozen, South Tyrol - 5m](ftp://downloads.provinz.bz.it/maps/download/DTM5m_asc.zip)
 - [Autonomous Province Bolzano/Bozen, South Tyrol - 10m](ftp://downloads.provinz.bz.it/maps/download/DTM10m_asc.zip)
 - [Regione Siciliana, Sicilia - 2m DTM](http://www.sitr.regione.sicilia.it/geoportale/it/metadata/details/502) CC BY-SA 3.0 IT
 - [Regione Piemonte 5m 2009-2011](http://www.geoportale.piemonte.it/geonetworkrp/srv/ita/metadata.show?id=2552&currTab=rndt) CC BY 2.5
* Luxembourg
 - [LiDAR 2019 - Modèle numérique de terrain - 50cm DTM](https://data.public.lu/en/datasets/lidar-2019-modele-numerique-de-terrain-mnt/) CC-0
 - [LiDAR 2019 - Modèle numérique de la surface - 50cm DSM](https://data.public.lu/en/datasets/lidar-2019-modele-numerique-de-la-surface-mns/) CC-0
 - [BD-L-MNT5 - 5m](https://data.public.lu/en/datasets/bd-l-mnt5/) CC-0.
 - [Modèle numérique de terrain 75m](https://data.public.lu/en/datasets/modele-numerique-de-terrain-75m/) CC-0.
* Norway
 - [Norway (10m)](http://data.kartverket.no/download/content/geodataprodukter?korttype=3595&aktualitet=All&datastruktur=All&dataskema=All)
 - [Norway Underwater (5m)](http://data.kartverket.no/download/content/sjø-terrengmodell-5m-utm33)
 - [Norway Underwater (25m)](http://data.kartverket.no/download/content/sjø-terrengmodell-25m-utm33)
 - [Norway Underwater (50m)](http://data.kartverket.no/download/content/sjø-terrengmodell-50m-utm33)
* Slovenia
 - [Digital Terrain Model and Digital Surface Model (1m)](http://gis.arso.gov.si/evode/profile.aspx?id=atlas_voda_Lidar@Arso). Correspondence: "In Slovenija we do not have a legislation for licensing access and usage of data. But you can use this data as a open data. It is free of charge to use modify and re-use. 
Please refer to source: Ministry of the environment and spatial planning, Slovenian environment agency." 
  
* Spain
 - [Digital Elevation Model (5m)](http://centrodedescargas.cnig.es/CentroDescargas/buscadorCatalogo.do?codFamilia=MDT05). Since 18th December 2016 all data from National Geographic Institute of Spain (IGN) are Open Data. More info at: [official announcement in Spanish (BOE-A-2015-14129)](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2015-14129).
* Switzerland
 - [Switzerland DEM 0.5m](https://www.swisstopo.admin.ch/en/geodata/height/alti3d.html)
 - [Kanton Zürich](http://geolion.zh.ch/geodatensatz/show?nbid=2618) via @GISUster 
 - [Kanton Zürich LIDAR links](http://maps.zh.ch/download/hoehen/2014/lidar/) via @GISUster
 - [Kanton Zürich DTM](http://maps.zh.ch/download/hoehen/2014/dtm/) via @GISUster
 - [Kanton Zürich DOM](http://maps.zh.ch/download/hoehen/2014/dom/) via @GISUster
* UK
 - [UK OS Terrain (50m)](https://www.ordnancesurvey.co.uk/opendatadownload/products.html) via @charley_glynn
 - [England DTM/DSM (50cm, 1m, 2m)](https://www.geomatics-group.co.uk/GeoCMS/Order.aspx), 72% coverage, UK [Open Government Licence](http://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) (attribution), [Environment Agency LIDAR data (blog)](https://environmentagency.blog.gov.uk/2015/06/16/free-mapping-data-will-elevate-flood-risk-knowledge/)
 - [Wales DTM/DSM (25cm, 50cm, 1m and 2m)](http://lle.gov.wales/Catalogue/Item/LidarCompositeDataset/?lang=en), 70% coverage, UK [Open Government Licence](http://www.nationalarchives.gov.uk/doc/open-government-licence/version/2/)
 - [Scotland DTM/DSM (1m, Outer Hebrides at 25cm and 50cm)](https://remotesensingdata.gov.scot/data#/list), UK [Open Government Licence](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/)
* Sweden  
 - [Sweden (50m)](http://www.lantmateriet.se/sv/Kartor-och-geografisk-information/Kartor/oppna-data/hamta-oppna-geodata/#faq:gsd-hojddata-grid-50), CC BY, version 4.0
* The Netherlands
 - [Netherlands (AHN2, variety of forms)](https://www.pdok.nl/nl/search/node/ahn2)
 - [Netherlands (AHN2, las zip, uitgefilterd)](http://geodata.nationaalgeoregister.nl/ahn2/atom/ahn2_uitgefilterd.xml)
 - [Netherlands (AHN2, las zip, gefilterd)](http://geodata.nationaalgeoregister.nl/ahn2/atom/ahn2_gefilterd.xml)
 - [Netherlands (AHN3, variety of forms)](https://app.pdok.nl/ahn3-downloadpage/)
 - [Netherlands (AHN3, variety of forms)](https://app.pdok.nl/ahn3-downloadpage/)
 - [Netherlands (AHN4, 0.5m DTM/DSM)](https://service.pdok.nl/rws/ahn/atom/index.xml)


### Asia

* Taiwan
 - [Taiwan (2016, 20m)](https://data.gov.tw/dataset/35430) [OGDL v1.0](https://data.gov.tw/license)
 - [Taiwan (2022, 20m)](https://data.gov.tw/dataset/35430) [OGDL v1.0](https://data.gov.tw/license): Parts of Hsinchu/Miaoli no included.

### Oceania

* [New Zealand (8m)](https://data.linz.govt.nz/layer/1768-nz-8m-digital-elevation-model-2012/) CC-BY-3.0
* [New Zealand (15-25m)](https://lris.scinfo.org.nz/search/category/elevation/) CC-BY-3.0 / Landcare Data Use License

### Australia
* [Digital Elevation Model (DEM) of Australia derived from LiDAR 5 Metre Grid](http://www.ga.gov.au/metadata-gateway/metadata/record/gcat_22be4b55-2465-4320-e053-10a3070a5236): CC-BY-4.0, 245000 km² of data, dataset covers "Australia's populated coastal zone; floodplain surveys within the Murray Darling Basin, and individual surveys of major and minor population centres"
* [1 second SRTM Digital Elevation Model of Australia](http://www.ga.gov.au/gisimg/rest/services/topography/dem_1s/ImageServer)
* [+ More DEM/SRTM/derived webservices available with CC-BY-3.0 licence](http://www.ga.gov.au/data-pubs/web-services/ga-web-services)
* [Australia sets from data.gov.au](https://data.gov.au/dataset?q=terrain&organization=geoscienceaustralia&sort=extras_harvest_portal+asc%2C+score+desc%2C+metadata_modified+desc&ext_bbox=&ext_prev_extent=95.2734375%2C-52.908902047770255%2C172.6171875%2C7.710991655433229) via @AllanBarger
* https://data.qld.gov.au/ via @AllanBarger
* http://data.nsw.gov.au/ via @AllanBarger
* https://www.data.vic.gov.au/ via @AllanBarger
* http://data.act.gov.au/ via @AllanBarger
* https://www2.landgate.wa.gov.au/web/guest/about-slip via @AllanBarger
* [Tasmanian data can be discovered at this link.](http://maps.thelist.tas.gov.au/listmap/app/list/mapbookmarkId=43108)
* [National Elevation Data Framework Portal (NEDF, when it works...)](http://nedf.ga.gov.au/geoportal/catalog/main/home.page)


### Polar
* [Bedmap2 - Ice thickness and subglacial topographic model of Antarctic](https://www.bas.ac.uk/project/bedmap-2/#about)
* [CryoSat Antarctica DEM 1.2 (2km)](https://earth.esa.int/web/guest/missions/esa-operational-eo-missions/cryosat/news/-/article/cryosat-antarctica-dem-1-2-now-available-online)
* [ArcticDEM (2m/5m)](https://www.pgc.umn.edu/data/arcticdem/)


# Landcover Data

* [0.5 km MODIS-based Global Land Cover Climatology](http://landcover.usgs.gov/global_climatology.php)
* [ESA GlobCover (300m)](http://due.esrin.esa.int/page_globcover.php)

Here's a list of more landcover sources: 
* http://landcover.usgs.gov/landcoverdata.php
* http://www.laszip.org 

GlobalLandCover.com provides 30m land cover data, published by the Chinese government. [[license | GlobalLandCover.com-license]]

# Bathymetry Data

* [Measured and estimated seafloor topography](http://topex.ucsd.edu/WWW_html/mar_topo.html) from sonar data and satellite altimetry. Licensed for "educational, research and non-profit purposes", but needs permission for commercial use.

* [GEBCO gridded bathymetry data](http://www.gebco.net/data_and_products/gridded_bathymetry_data) global  seafloor data with 15 arc-second resolution.

* [Multibeam sonar data](http://maps.ngdc.noaa.gov/viewers/multibeam/) from NGDC (National Geophysical Data Center). Original soundings, worldwide, need processing.

* [Bathymetry of Lake Baikal (contour lines)](http://pmd.gfz-potsdam.de/SDDB/showshort.php?id=escidoc:76654) from Helmholtz Centre Potsdam. Licensed CC-BY.

* [Topobathymetric Elevation Model of San Francisco Bay Area](http://topotools.cr.usgs.gov/coned/sanfrancisco.php) from USGS. 2-meter resolution.