### WebrequestActions
* **CreateBoundingBox**
* **GetMortonCodeCoordinate**
* **WebrequestWMS**
* **WMTSCombineImages**
* **WebrequestWMTS**
* **ImportImageInView**
* **WMTSZoomLevelTileRow**
* **WMTSTileListFromBbox**
* **SetImageWidth**
* **UnzipFile**
* **GeocodingGoogleAPI**
* **CreateBoundingBoxLATLong**
* **DownloadOSM**

### Geometry
* **CreatePointsPolygonFromGMLxy**
* **CreatePointsPolygonFromGMLxyz**
* **FilterGML**
* **CreatePointFromGML**
* **CreateDetailLinesFromPolygons**

### Subsoil
* **ImportGEFCPT

### Pointcloud
* **DownloadLASZIP**
* **BuildCMDLASZIP**
* **LASZIPCommands**
* **PTStoPoints**

### Coordinates
* **SetSharedCoordinate**

### DutchGeo
* **GeoservicesLibraryNetherlands**
* **WMTSScaleSetNetherlands**
* **WMTSGeoservicesLibraryNetherlands**
* **WMTSLayersNetherlands**
* **WMTSRequestAndImport**
* **GetLocationdataNetherlands**
* **DownloadBGTdata**
* **KadasterPercelen**
* **KadasterHouseNumbers**
* **BGT2D**
* **DownloadAHN**


## GeoservicesLibraryNetherlands
Library with multiple webadresses which can be used for WFS and WMS webrequests

****Input****
* Boundingboxstring

****Output****
* Webrequests WMS/WFS

****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.GeoservicesLibraryNetherlands.png]]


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
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.GetLocationdataNetherlands.png]]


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
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.WebrequestWMS.png]]

## DownloadBGTData

Create downloadlink and download BGT als GML to a certain folder

****Input****
* mortoncode
* tempfolder

****Output****
* filelocation

****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.DownloadBGTData.png]]

## UnzipFile
Unzip zip-file 

****Input****
* FilePathZipFile
* DirectoryToExtractTo

****Output****

****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.UnzipFile.png]]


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
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.CreateBoundingBox.png]]


## SetSharedCoordinate

Set shared coordinate/project basepoint

****Input****
* X
* Y
* Z
* MeterstoMM

****Output****


****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.SetSharedCoordinate.png]]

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
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.GetMortonCodeCoordinate.png]]

## CreatePointFromGML

Create Points from space seperated GML

****Input****
* XML
* Tagname
* modX
* modY

****Output****
* points

****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.CreatePointFromGML.png]]

## CreatePointsPolygonFromGMLxy

Create points and polygons from a xml/gml-file

****Input****
* xml
* xmltagname
* deltaX
* deltaY
* connectpolygon

****Output****
* points
* polygons

****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.CreatePointsPolygonFromGMLxy.png]]

## CreatePointsPolygonFromGMLxyz

Create points and polygons from a xml/gml-file with x,y and z value

****Input****
* xml
* xmltagname
* deltaX
* deltaY
* connectpolygon

****Output****
* points
* polygons

****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.CreatePointsPolygonFromGMLxyz.png]]

## CreateDetailLinesFromPolygons

Create detaillines from polygons in a view

****Input****
* view
* linestyle
* polycurves

****Output****

****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.CreateDetailLinesFromPolygons.png]]


## SetImageWidth

set width of imported raster image

****Input****
* imagename
* imagewidth

****Output****

****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.SetImageWidth.png]]

## FilterGML

filter GML-file based on boundingbox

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
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.FilterGML.png]]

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
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.Kadaster.png]]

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
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.Kadaster.png]]

## BGT2D

ntb

****Input****
ntb

****Output****

****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.BGT2D.png]]

## DownloadAHN

****Input****
* URLwebrequest

****Output****
* mapindexnumbers
* downloadlinkAHN2_gefilterd
* downloadlinkAHN2_uitgefilterd
* downloadlinkAHN3

****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.DownloadAHN.png]]

## WebrequestWMTS
WMTS=Web Map Tile Service
imports the result(images) of a webrequest based on WMTS-protocol into a view in Revit

****Input****
* WMTSwebrequest
* temppath
* TileRow
* TileColumn
* Layer
* Zoomlevel

****Output****
* TileFiles
* Layer

****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.WebrequestWMTS.png]]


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
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.WMTSGeoservicesLibraryNetherlands.png]]

## WMTSLayersNetherlands
WMTS=Web Map Tile Service

Library with layers for webrequests of WMTS-services in the Netherlands

****Output****
* layers

****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.WMTSLayersNetherlands.png]]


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
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.WMTSScaleSetNetherlands.png]]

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
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.WMTSZoomLevelTileRow.png]]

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
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.WMTSTileListFromBbox.png]]


## WMTSCombineImages

WMTS=Web Map Tile Service
combine all tiles to 1 images

****Input****
* ImageList
* TileRows
* TileColumns
* NumberOfPixels
* Layer

****Output****
* Watch Image
* ImagePath
****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.WMTSCombineImages.png]]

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
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.ImportImageInView.png]]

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
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.WMTSRequestAndImport.png]]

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
* xml

****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.GeocodingGoogleAPI.png]]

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
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.CreateBoundingBoxLATLONG.png]]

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
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.DownloadOSM.png]]

## DownloadLASZIP

download LASZIP
http://www.laszip.org/ 
https://github.com/LASzip/LASzip

****Input****
* Directory

****Output****
* FilePath laszip.exe

****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.DownloadLASZIP.png]]

## LASZIPCommands

commandline options for LASZIP

****Input****
****Output****
****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.LASZIPCommands.png]]

## BuildCMDLASZIP

create scriptfile to run laszip

****Input****
* 

****Output****
* 

****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.BuildCMDLASZIP.png]]

## PTStoPoints

convert a pts-file(ascii) to dynamo points

****Input****
* 

****Output****
* 

****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.PTStoPoints.png]]

# ADDITIONS 0.2

## ReadGEFCPT

read the content of a GEF-file an order it into unique soillayers and depths GEF=Geotechnical Exchange Format
https://publicwiki.deltares.nl/display/STREAM/GEF-CPT 


****Input****
* file
* soilLayer1aNamePressure0_3MPA
* soilLayer1aNamePressure0_3MPA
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
* thicknessUniqueSoilLayers
* nameUniqueSoilLayers
* pressureFromGEF
* frictionRatioFromGEF
* frictionFromGEF


****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.ImportGEFCPT.png]]


GEF3DSoillayers

## ImportGEFCPT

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
* thicknessUniqueSoilLayers
* nameUniqueSoilLayers
* pressureFromGEF
* frictionRatioFromGEF
* frictionFromGEF


****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.2/images/GIStoBIM.ImportGEFCPT.png]]
