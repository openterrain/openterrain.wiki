# Terrain Data

PLEASE ADD TO THIS LIST! We are looking for any free terrain data for anywhere in the world! Please include links.

## SRTM 90m

CGIAR-CSI's post-processed claims to be the "highest quality SRTM dataset available."

```
PROCESSED SRTM DATA VERSION 4.1

The data  distributed here  are in  ARC GRID,  ARC ASCII  and Geotiff format, in
decimal degrees and datum WGS84.  They are derived from the USGS/NASA SRTM data.
CIAT  have  processed  this  data  to  provide  seamless  continuous  topography
surfaces.  Areas with  regions of no  data in the  original SRTM data  have been
filled using interpolation methods described by Reuter et al. (2007).

Version 4.1 has the following enhancements over V4.0:
- Improved ocean mask used, which includes some small islands  previously  being
  lost in the cut data.
- Single no-data line of pixels along meridians fixed.
- All GeoTiffs with 6000 x 6000 pixels.
- For ASCII format files the projection definition is included in .prj files.
- For GeoTiff format files the projection definition is in the .tfw  (ESRI TIFF
  World) and a .hdr file that reports PROJ.4 equivelent projection definitions.

DISTRIBUTION

Users are  prohibited from  any commercial,  non-free resale,  or redistribution
without explicit written permission from CIAT. Users should acknowledge CIAT  as
the source used  in the creation  of any reports,  publications, new data  sets,
derived products, or services resulting from the use of this data set. CIAT also
request  reprints of  any publications  and notification  of any  redistributing
efforts.   For commercial  access to  the data,  send requests  to Andy   Jarvis
(a.jarvis@cgiar.org).

NO WARRANTY OR LIABILITY

CIAT provides  these data  without any  warranty of  any kind whatsoever, either
express or implied,  including warranties of  merchantability and fitness  for a
particular purpose. CIAT shall not  be liable for incidental, consequential,  or
special damages arising out of the use of any data.

ACKNOWLEDGMENT AND CITATION

We kindly ask  any users to  cite this data  in any published  material produced
using this data,  and if possible  link web pages  to the CIAT-CSI  SRTM website
(http://srtm.csi.cgiar.org).

Citations should be made as follows:

Jarvis A., H.I. Reuter, A.  Nelson, E. Guevara, 2008, Hole-filled  seamless SRTM
data V4, International  Centre for Tropical  Agriculture (CIAT), available  from
http://srtm.csi.cgiar.org.

REFERENCES

Reuter  H.I,  A.  Nelson,  A.  Jarvis,  2007,  An  evaluation  of  void  filling
interpolation  methods  for  SRTM  data,  International  Journal  of  Geographic
Information Science, 21:9, 983-1008.
```
## SRTM 30m

[A Cartographic Perspectives article from 2010 with a useful list of sources](https://stamen.slack.com/files/alan/F03CL16GA/tait_2010_some_useful_digital_elevation_datasets.pdf)

## SRTM30 plus / SRTM15 plus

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

## CleanTOPO2

Global combined [topography/bathymetry data set based on SRTM30, manually edited by Tom Patterson](http://www.shadedrelief.com/cleantopo2/index.html) of the US National Park Service to remove artifacts and balance the different levels of details. Specifically for use in cartography.

##  
## Other sources

* http://earthexplorer.usgs.gov/ has links to more DEM and LIDAR data sources
* [GEBCO bathymetry](http://www.gebco.net/data_and_products/gridded_bathymetry_data/gebco_30_second_grid/)
* There's a [list of datasets](http://www.laszip.org/#download-laz-data) on laszip.org
* [National LiDAR Datasets Wikipedia Page](http://en.wikipedia.org/wiki/National_lidar_dataset)

### North & South America

* USA
 * [Alaska](http://maps.dggs.alaska.gov/lidar)
 * Minnesota - [LiDAR Elevation Data for Minnesota](http://www.mngeo.state.mn.us/chouse/elevation/lidar.html) has LiDAR data for most of Minnesota, including the Twin Cities.
 * Washington - [Puget Sound LiDAR Consortium](http://pugetsoundlidar.ess.washington.edu/) has lots of LiDAR data for Western WA. They do require an account (free registration) to download the data.
 * [National Map](http://viewer.nationalmap.gov/viewer/) - In the process of updating elevation data to higher res where available.
 * [OpenTopography](http://opentopography.org) - Primarily hosts small scientific LiDAR collects but offers on-demand DEM processing and offers direct FTP access for bulk downloads if you ask.
 * [NOAA Digital Coast](http://coast.noaa.gov/dataregistry/search/collection) - Hosts NOAA and FEMA LiDAR in addition to assorted bathymetric datasets.
 * [USGS EROS](http://eros.usgs.gov/elevation-products) maintains a list of large elevation datasets produced by government entities.
 * [Nationwide LiDAR Datasets Wikipedia Page](http://en.wikipedia.org/wiki/) - Links to web portals.
 * [Interagency Elevation Inventory](http://www.coast.noaa.gov/inventory/#) - Doesn't host data but tells you who does.  A lot of these datasets are located in a GIS office somewhere and if you call and ask.  Some just ask for a hard drive and return shipping, others charge between $50 - $500, some charge more, and some charge a ridiculous amount.
 * [Various US elevation datasets](https://catalog.data.gov/dataset?tags=ifsar) including the 30m, 10m and 3m NED, and some regional IFSAR derived elevation datasets.
 * [Vermont](http://vcgi.vermont.gov/opendata) Click Theme -> Elevation and Derived Products. 1m, 1.4m, 1.6m LiDAR-derived DEM, DSM, normalized DSM, Hillshade, contours, slope, and aspect. Raw LiDAR available [here](http://vcgi.vermont.gov/warehouse/products/ALL-LDR_MIX_LIDAR_STATE_ALL)

* Canada
 * Good [list of sources](http://canadiangis.com/data.php)

* Haiti: 2010 LiDAR data, Point Density: 3.40 pts/m2. [Info] (http://opentopo.sdsc.edu/gridsphere/gridsphere?gs_action=datasetMetadata&cid=geonlidarframeportlet&otCollectionID=OT.072010.32618.1) and [data] (http://waspftp.cis.rit.edu/). License unknown.

### Europe
[EU-DEM (30m)](http://www.eea.europa.eu/data-and-maps/data/eu-dem)

* [Austria (10m)](https://www.data.gv.at/katalog/dataset/b5de6975-417b-4320-afdb-eb2a9e2a1dbf)
* [Norway (10m)](http://data.kartverket.no/download/content/geodataprodukter?korttype=3595&aktualitet=All&datastruktur=All&dataskema=All)
* [Switzerland](http://geolion.zh.ch/geodatensatz/show?nbid=2618) via @GISUster 
* [Switzerland LIDAR links](http://maps.zh.ch/download/hoehen/2014/lidar/) via @GISUster
* [Switzerland DTM](http://maps.zh.ch/download/hoehen/2014/dtm/) via @GISUster
* [Switzerland DOM](http://maps.zh.ch/download/hoehen/2014/dom/) via @GISUster
* [UK OS Terrain (50m)] (https://www.ordnancesurvey.co.uk/opendatadownload/products.html) via @charley_glynn
* [Denmark DTM (10m)] (http://download.kortforsyningen.dk/content/dhm-2007terr%C3%A6n-10-m-grid)
* [Denmark DTM (1,6m)] (http://download.kortforsyningen.dk/content/dhm-2007terr%C3%A6n-16-m-grid)
* [Denmark DTM (0,4m)] (http://download.kortforsyningen.dk/content/dhmterr%C3%A6n-04-m-grid)
* [Denmark DSM (1,6m)] (http://download.kortforsyningen.dk/content/dhm-2007overflade-16-m-grid)
* [Denmark DSM (0,4m)] (http://download.kortforsyningen.dk/content/dhmoverflade-04-m-grid)
* [Sweden (50m)] (http://www.lantmateriet.se/hacket#faq:gsd-hojddata-grid-50)
* [The Netherlands (AHN2, variety of forms)] (https://www.pdok.nl/nl/search/node/ahn2)
* [The Netherlands (AHN2, las zip, uitgefilterd)] (http://geodata.nationaalgeoregister.nl/ahn2/atom/ahn2_uitgefilterd.xml)
* [The Netherlands (AHN2, las zip, gefilterd)] (http://geodata.nationaalgeoregister.nl/ahn2/atom/ahn2_gefilterd.xml)

###Finland
* [Overall download site, for FTP options] ( http://kartat.kapsi.fi/)
* [10m Full Country] (http://kartat.kapsi.fi/files/korkeusmalli_10m/hila_10m/etrs89/)
* [2m Most of the Country] (http://kartat.kapsi.fi/files/korkeusmalli_2m/kaikki/etrs89/ascii_grid/)

### Oceania

* [New Zealand (8m)](https://data.linz.govt.nz/layer/1768-nz-8m-digital-elevation-model-2012/)

### Australia

* [Australia sets from data.gov.au](https://data.gov.au/dataset?q=terrain&organization=geoscienceaustralia&sort=extras_harvest_portal+asc%2C+score+desc%2C+metadata_modified+desc&ext_bbox=&ext_prev_extent=95.2734375%2C-52.908902047770255%2C172.6171875%2C7.710991655433229) via @AllanBarger
* https://data.qld.gov.au/ via @AllanBarger
* http://data.nsw.gov.au/ via @AllanBarger
* https://www.data.vic.gov.au/ via @AllanBarger
* http://data.act.gov.au/ via @AllanBarger
* https://www2.landgate.wa.gov.au/web/guest/about-slip via @AllanBarger

### Italy

* [National Geoportal - 20m DTM WCS Service](http://wms.pcn.minambiente.it/wcs/dtm_20m)

# Landcover Data

* [0.5 km MODIS-based Global Land Cover Climatology](http://landcover.usgs.gov/global_climatology.php)
* [ESA GlobCover (300m)](http://due.esrin.esa.int/page_globcover.php)

Here's a list of more landcover sources: 
* http://landcover.usgs.gov/landcoverdata.php
* viewfinderpanoramas.org/dem3.html via @liedman
* http://www.imagico.de/map/demsearch.php via @liedman
* http://www.laszip.org 

# Bathymetry Data

* [Measured and estimated seafloor topography](http://topex.ucsd.edu/WWW_html/mar_topo.html) from sonar data and satellite altimetry. Licensed for "educational, research and non-profit purposes", but needs permission for commercial use.

* [GEBCO gridded bathymetry data](http://www.gebco.net/data_and_products/gridded_bathymetry_data) global  seafloor data with 30 arc-second resolution.

* [Multibeam sonar data](http://maps.ngdc.noaa.gov/viewers/multibeam/) from NGDC (National Geophysical Data Center). Original soundings, worldwide, need processing.