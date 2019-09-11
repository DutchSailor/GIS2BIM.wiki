## Changes 0.11
PLEASE NOTE BIG CHANGES AND RESTRUCTURING

**New nodes:**


**Changes to nodes:**

* All nodes renamed due to namegivingpolicies in Dynamo 2.x
* Several incorrect nodenames changed.
* Wiki restructured.
* Inputtypes of nodes changed.
* All coordinate-inputs are now double(not string)

**Nodes removed:**


**Example Workspaces:**

**Nodedescription**
## GeoservicesLibraryNetherlands
Library with multiple webadresses which can be used for WFS and WMS webrequests

****Input****
* Boundingboxstring

****Output****
* Webrequests WMS/WFS

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.GeoservicesLibraryNetherlands.png]]


## GetLocationdataNetherlands
Gives Locationdata based on adress in the Netherlands.

****Input****
* City
* Streetname
* HouseNumber

****Output****
* RD-coordinate X(dutch coördinatesystem)
* RD-coordinate Y(dutch coördinatesystem)
* postalcode(dutch postalcode)
* sectie kadaster(dutch landregistry code)
* perceel kadaster(dutch landregistry code)
* longitude
* latitude

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.GetLocationdataNetherlands.png]]


## WebrequestWMS
imports the result(image) of a webrequest based on WMS-protocol into a view in Revit

****Input****
* WMSwebrequest
* boundingboxwidth[m]
* view
* tempfolder

****Output****
* watch image

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.WebrequestWMS.png]]

## DownloadBGTData

Create downloadlink and download BGT als GML to a certain folder

****Input****
* mortoncode
* tempfolder

****Output****
* filelocation

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.DownloadBGTData.png]]

## UnzipFile
Unzip zip-file 

****Input****
* FilePathZipFile
* DirectoryToExtractTo

****Output****

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.UnzipFile.png]]


## CreateBoundingBox

Create boundingboxstring in syntax to use in webrequests.

****Input****
* boxWidth
* boxHeight
* coordinate X
* coordinate Y

****Output****
* boxstring

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.CreateBoundingBox.png]]


## SetSharedCoordinate

Set shared coordinate/project basepoint

****Input****
* X
* Y
* Z
* MeterstoMM

****Output****


****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.SetSharedCoordinate.png]]

## GetMortonCodeCoordinate

Get mortoncode given 2 coordinates and tiledimension.
For more information check: https://en.wikipedia.org/wiki/Z-order_curve

****Input****
* X
* Y
* modX
* modY
* tileDimension

****Output****
* Z

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.GetMortonCodeCoordinate.png]]

## CreatePointFromGML

Create Points from space seperated GML

****Input****
* XML
* XPATHSTRING
* modX
* modY

****Output****
* points

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.CreatePointFromGML.png]]

## CreatePointsPolygonFromGMLxy

Create points and polygons from a xml/gml-file

****Input****
* xml
* XPATHSTRING
* deltaX
* deltaY
* connectpolygon

****Output****
* points
* polygons

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.CreatePointsPolygonFromGMLxy.png]]

## CreatePointsPolygonFromGMLxyz

Create points and polygons from a xml/gml-file with x,y and z value

****Input****
* xml
* XPATHSTRING
* deltaX
* deltaY
* connectpolygon

****Output****
* points
* polygons

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.CreatePointsPolygonFromGMLxyz.png]]

## CreateDetailLinesFromPolygons

Create detaillines from polygons in a view

****Input****
* view
* linestyle
* polycurves

****Output****

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.CreateDetailLinesFromPolygons.png]]


## SetImageWidth

set width of imported raster image

****Input****
* imagename
* imagewidth

****Output****

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.SetImageWidth.png]]

## FilterGML

filter GML-file based on boundingbox and creates curves and points belonging to this curves.

****Input****
* gmlFile
* XPATH
* coordinateX
* coordinateY
* boundingboxWidthHeight

****Output****
* points
* polycurves

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.FilterGML.png]]

## KadasterPercelen

Place textnotes for percelen from the dutch kadaster

****Input****
* URLWebrequestKadasterPerceel
* deltaX
* deltaY
* view
* texttypePerceel

****Output****

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.Kadaster.png]]

## KadasterHouseNumbers

Place textnotes for housenumbers from the dutch kadaster

****Input****
* URLWebrequestKadasterAnnotation
* deltaX
* deltaY
* view
* texttypePerceel

****Output****

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.Kadaster.png]]

## BGT2D

ntb

****Input****
ntb

****Output****

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.BGT2D.png]]

## DownloadAHN

****Input****
* URLwebrequest

****Output****
* mapindexnumbers
* downloadlinkAHN2_gefilterd
* downloadlinkAHN2_uitgefilterd
* downloadlinkAHN3

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.DownloadAHN.png]]

## WMTSGeoservicesLibraryNetherlands
WMTS=Web Map Tile Service
Library with webrequests of WMTS-services in the Netherlands

****Input****
* TileRow
* TileColumn
* Zoomlevel
* Layer

****Output****
* url

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.WMTSGeoservicesLibraryNetherlands.png]]

## WMTSLayersNetherlands
WMTS=Web Map Tile Service

Library with layers for webrequests of WMTS-services in the Netherlands

****Output****
* layers

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.WMTSLayersNetherlands.png]]


## WMTSScaleSetNetherlands

WMTS=Web Map Tile Service
gives resolution, scaledenominator and number of tiles

****Input****
* Zoomlevel

****Output****
* Zoomlevel
* Resolution
* ScaleDenominator
* NumberOfTiles

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.WMTSScaleSetNetherlands.png]]

## WMTSZoomLevelTileRow

WMTS=Web Map Tile Service
gives the tilerow and tilecolumn for the WMTS webrequest

****Input****
* Resolution
* Xcorner
* Ycorner
* RDx
* RDy
* PixelWidth

****Output****
* TileRow
* TileColumn
* DeltaX
* DeltaY

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.WMTSZoomLevelTileRow.png]]

## WMTSTileListFromBbox

WMTS=Web Map Tile Service
gives a list with tiles 

****Input****
* TileColumn
* TileROw
* bboxWidth
* Resolution
* PixelWidth

****Output****
* NumberOfTiles
* TileRows
* TileColumns

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.WMTSTileListFromBbox.png]]

## ImportImageInView

import image in view

****Input****
* ImageWidth
* View
* ImagePath
* deltaX
* deltaY

****Output****

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.ImportImageInView.png]]

## WMTSRequestAndImport

total node with WMTS webrequest and import of image in view

****Input****
* rdx
* rdy
* boundingboxwidth
* zoomlevel
* temppathFiles
* view
* layer

****Output****
* image
****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.WMTSRequestAndImport.png]]

## GeocodingGoogleAPI

gets coordinate from address with google API

****Input****
* streetname
* housenumber
* place
* country
* google API key

****Output****
* longitude
* latitude
* elevation
* XML

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.GeocodingGoogleAPI.png]]

## CreateBoundingBoxLATLONG

create boundingbox with from lat/long coordinate in degrees

****Input****
* lat
* long
* width

****Output****
* West
* East
* South
* North

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.CreateBoundingBoxLATLONG.png]]

## DownloadOSM

download openstreetmaps using de overpass API

****Input****
* W
* E
* S
* N
* Filelocation

****Output****
* West
* East
* South
* North

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.DownloadOSM.png]]

## DownloadLASZIP

download LASZIP
http://www.laszip.org/ 
https://github.com/LASzip/LASzip

****Input****
* Directory

****Output****
* FilePath laszip.exe

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.DownloadLASZIP.png]]

## LASZIPCommands

commandline options for LASZIP

****Input****
****Output****
****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.LASZIPCommands.png]]

## BuildCMDLASZIP

create scriptfile to run laszip

****Input****
* 

****Output****
* 

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.BuildCMDLASZIP.png]]

## PTStoPoints

convert a pts-file(ascii) to dynamo points

****Input****
* 

****Output****
* 

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.PTStoPoints.png]]



## ReadGEFCPT

convert a GEF-file into soillayers. GEF=Geotechnical Exchange Format

https://publicwiki.deltares.nl/display/STREAM/GEF-CPT 

****Input****
* file
* soilLayer1Name0_3MPA
* soilLayer1Name3_10MPA
* soilLayer1Name10_xMPA
* soilLayer1FrictionRatio
* soilLayer2Name
* soilLayer2FrictionRatio
* soilLayer3Name
* soilLayer3FrictionRatio
* soilLayer4Name
* soilLayer4FrictionRatio
* columnNumberDepth
* columnNumberPressure
* columnNumberFrictionRatio

****Output****
* startDepthUniqueSoilLayers
* nameUniqueSoilLayers
* pressureFromGEF
* frictionRatioFromGEF
* soillayerFromGEF

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.ReadGEFCPT.png]]

## GEFCPTTo3DSoilLayers

creates 3D site families for each unique soillayer

****Input****
* closedPolyCurve
* startDepthUniqueSoilLayers
* nameUniqueSoilLayers
* familyTemplateSite

****Output****

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/0.2/images/GIS2BIM.GEFCPTTo3DSoilLayers.png]]

## OSM3DBuilding

Filter OSM-data and look for buildings with 'height' parameter and create 3D solid

****Input****
* OSMBuildingpoints
* OSMBuildingKeys

****Output****
* Solids

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.OSM3DBuilding.png]]


## TransformCRS_epsg
Uses the ESRI webserver to convert coordinates between coördinatesystems.

****Input****
* SourceCRS
* TargetCRS
* XCoordinate
* YCoordinate

****Output****
* Xtransformed
* Ytransformed

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.TransformCRS_epsg.png]]

## HawaiGeoservicesLibrary

Geoservices in Hawai. 

****Input****

****Output****
* Link

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.HawaiGeoservicesLibrary.png]]

## SouthAfricaGeoservicesLibrary

Geoservices in SouthAfrica

****Input****

****Output****
* Link

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.SouthAfricaGeoservicesLibrary.png]]

## ArcGIS_REST_API_QUERY

ArcGIS query to webservers using the REST api. For documentation see: http://help.arcgis.com/en/arcgisserver/10.0/apis/rest/gettingstarted.html 

****Input****

****Output****
* Link

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.ArcGIS_REST_API_QUERY.png]]

## ArcGISJSONtoPolygons

Convert a JSON-file from a ARCGIS-server to points and polygons. And transforms the coordinates to the Revit project basepoint.

****Input****
* JSONConvertedToLists
* X
* Y

****Output****
* Points
* Polycurves

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.ArcGISJSONtoPolygons.png]]

## SearchCRS

Search for a Coordinate Reference System

****Input****
* EPSG-code

****Output****
* Name CRS
* URL CRS
* All CRS-systems

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.SearchCRS.png]]


## SuggestLocationdata

Suggests the adress in the Netherlands that best matches the given search terms.
https://github.com/PDOK/locatieserver/wiki/API-Locatieserver

****Input****
* search terms

****Output****
* plaatsnaam
* postcode
* straatnaam
* huisnummer
* adres
* score

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.SuggestLocationdata.png]]

## OpenBrowser

Opens the browser

****Input****
* toggle
* url

****Output****
* url

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.OpenBrowser.png]]


## SpainGeoservicesLibrary

Geoservices in Spain. 

****Input****
* Boundingbox

****Output****
* Link

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.SpainGeoservicesLibrary.png]]

## Belgium GeoservicesLibrary

Geoservices in Belgium. 

****Input****
* Boundingbox

****Output****
* Link

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.BelgiumGeoservicesLibrary.png]]


## GetRevitSiteLocation

Gets the properties of the current Site Location of the active Revit Project.

****Input****
* Toggle

****Output****
* Name
* Lon
* Lat
* Location

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.GetRevitSiteLocation.png]]


## SetRevitSiteLocation

Sets the properties of the current Site Location of the active Revit Project

****Input****
* Toggle

****Output****
* Name
* Lon
* Lat
* Location

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.SetRevitSiteLocation.png]]


## GoogleStaticMapsAPI

Use the Google Static Maps API to download map or aerialphoto

****Input****
* Latitude
* Longitude
* GoogleAPIKey
* Zoomlevel

****Output****
* Google Satellite
* Google Terrain
* Google Hybrid
* Google Roadmap

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.GoogleStaticMapsAPI.png]]

## TMSTileNumberFromCoordinate

Calculate TMS(Tile Map Service) Number from a lat/lon coördinate

****Input****
* Latitude
* Longitude
* Zoomlevel

****Output****
* strTileX
* strTileY
* dblTileX
* dblTileY

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.TMSTileNumberFromCoordinate.png]]

## TMSBoundingboxFromTileNumber

Calculate Lat/Lon boundaries from a TileNumber in TMS(Tile Map Service)

****Input****
* TileX
* TileY
* Zoomlevel

****Output****
* West
* East
* North
* South

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.TMSBoundingboxFromTileNumber.png]]

## TMSWebServices

Calculate Lat/Lon boundaries from a TileNumber in TMS(Tile Map Service)

****Input****
* TileX
* TileY
* Zoomlevel

****Output****
* URL

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.TMSWebServices.png]]


## SystemDrawingBitmapToJPG

Save an System.Drawing.Bitmap object as a jpg-file

****Input****
* System.Drawing.Bitmap
* FileName

****Output****
* FileName

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.SystemDrawingBitmapToJPG.png]]

## DistanceBetweenCoordinatesWGS84

Calculate the distance between 2 lat/lon coördinates in meters

****Input****
* lat1
* lon1
* lat2
* lon2

****Output****
* Distance

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.DistanceBetweenCoordinatesWGS84.png]]

## TMS_WMTS_WebrequestAndCombineImages

Webrequest for list of WMTS or TMS/Google webrequests for tiles. Combines them to 1 image.

****Input****
* URLs
* UniqueTileNumbersColumnY
* UniqueTileNumbersRowX
* Pixels
* ReverseYaxis

****Output****
* Image
* TileImages

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.TMS_WMTS_WebrequestAndCombineImages.png]]

## DoubleToString

Converts a double to a string

****Input****
* CoordinateDouble

****Output****
* CoordinateString

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.DoubleToString.png]]


## TMSWebServices

Library with TMS Webservices

****Input****
* TileX
* TileY
* Zoomlevel

****Output****
*URL

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.TMSWebServices.png]]


## TMSGetTileNumbersFromBboxLATLON

Get the Tilenumbers in X and Y in the TMS Webprotocol based on a given Boundingbox in LAT/LON

****Input****
* West
* East
* North
* South
* Zoomlevel
* BoundingboxWidth

****Output****
* TileX
* TileY
* WidthM
* DeltaXinMM
* DeltaYinMM

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.TMSGetTileNumbersFromBboxLATLON.png]]

## CzechRepublicGeoservicesLibrary

Geoservices in the Czech Republic. 

****Input****
* Boundingbox

****Output****
* Link

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.CzechRepublicGeoservicesLibrary.png]]

## GeocodingNomatimAPI

gets WGS-84 coordinate from address with Open Streets Maps API

****Input****
* streetname
* housenumber
* place
* country

****Output****
* longitude
* latitude
* postalcode
* XML


****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.GeocodingNomatimAPI.png]]

## SetMaterialAppearanceTextureGeneric

Change the values of the texture of the appearanceasset of a Revit Material of the type 'generic'

****Input****
* Material
* TextureFileLocation
* TextureOffsetX
* TextureOffsetY
* TextureSizeXmm
* TextureSizeYmm
* LockScale
* Angle

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.SetMaterialAppearanceTextureGeneric.png]]

## SloveniaGeoservicesLibrary

Geoservices in Slovenia. 

****Input****
* Boundingbox

****Output****
* Link

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.SloveniaGeoservicesLibrary.png]]

## XMLXpath

Run an XPathquery on an xml-string

****Input****
* XMLString
* XPathString

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.XMLXPath.png]]


## BitmapRotateFlip

Rotate and/or flip a bitmap/image

****Input****
* Bitmap
* FlipX
* FlipY

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.BitmapRotateFlip.png]]


## BGTGeometry

Returns BGT-curves and metadata using the BGT-direct download method.

****Input****

****Output****

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.BGTGeometry.png]]

## FilterGMLPointsMetadata

Filter GML-file based on boundingbox and create points and belonging meta-data

****Input****
* gmlFile
* XPathPoints
* XPathMetadata
* coordinateX
* coordinateY
* boundingboxWidthHeight

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.FilterGMLPointsMetadata.png]]


## WebrequestCredentials

Webrequest with username and password

****Input****
* url
* username
* password

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.WebrequestCredentials.png]]


## WFSBGTGeometry

Returns BGT-curves and metadata using the beta WFS BGT method.

****Input****

****Output****

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.WFSBGTGeometry.png]]

## PDOKReverseGeocodingNetherlands

Reverse geocoding using the PDOK-server in the netherlands

****Input****

****Output****

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.PDOKReverseGeocodingNetherlands.png]]

## LocationAnalysisNetherlands

Locationanalysis of a location in The Netherlands using a lot of servers.

****Input****
* Rdx
* Rdy
* WidthSmallBoundingbox
* WidthMediumBoundingbox
* WidthLargeBoundingbox

****Output****
* Images

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.LocationAnalysisNetherlands.png]]

## GeotiffReader.Read

Read a Geotiff file and extract the metadata(coordinates and heights) into a list

****Input****
* Filelocation

****Output****
* Metadata

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.GeotiffReader.png]]

## AHN3ToPoints

Perform a WCS(Web Coverage Service) webrequest based on a RD-coordinate. Retrieve a Geotiff file. Read the metadata and create a list of dynamopoints.

****Input****
* Filelocation

****Output****
* Metadata

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.AHN3ToPoints.png]]

## BAG3D

Perform a WFS(Web Feature Service) webrequest based on a boundingbox of RD-coordinates(28992). Retrieve an xml-file. Read the metadata and create 3D-solids. Maximum of 1000 buildings per request.

****Input****
* 3D BAG TU Delft(OGC WFS)
* rdx
* rdy

****Output****
* Metadata
* Solids

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.BAG3D.png]]


##GeoservicesLibraryScotland

Geoservices in Scotland. 

****Input****
* Boundingbox

****Output****
* Link

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.GeoservicesLibraryScotland.png]]

## GoogleEarth 

View Google Earth

****Input****
* Latitude
* Longitude
* WidthBoundingBox
* Zoomlevel

****Output****
* Google Satellite Image

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.GoogleEarth.png]]

## SVGToCurves

Convert an SVG(Vector) to Dynamo Curves and surfaces

****Input****
* SVGString
* WidthPixels
* HeightPixels
* WidthMeters
* HeightMeters

****Output****
* Curves & Faces

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.SVGToCurves.png]]


## GeometryTree

Create a tree of dynamo geometry

****Input****
* H

****Output****
* Curves & Faces

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images/GIS2BIM.SVGToCurves.png]]