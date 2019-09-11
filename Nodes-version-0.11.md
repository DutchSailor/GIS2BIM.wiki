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
Severa

| Category| Nodename| Nodedescription| Image|
| --- | --- | --- | --- |
| test | test | test | [[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images2x/GIS2BIM_ArcGIS_REST_API_QUERY.png]]|

ARCGIS
* ArcGIS_REST_API_QUERY

COORDINATES
* CreateBoundingBox
* CreateBoundingBoxLATLONG
* DistanceBetweenCoordinatesWGS84
* DoubleToString
* GetMortonCodeCoordinate
* GetSharedCoordinate
* SearchCRS
* SetSharedCoordinate
* TransformCRS_epsg

DUTCHGEO
* AHN3ToPoints
* BAG3D
* BGT2D



#ARCGIS

## ArcGIS_REST_API_QUERY

ArcGIS query to webservers using the REST api. For documentation see: http://help.arcgis.com/en/arcgisserver/10.0/apis/rest/gettingstarted.html 


****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images2x/GIS2BIM_ArcGIS_REST_API_QUERY.png]]

#COORDINATES

## CreateBoundingBox

Create boundingboxstring in syntax to use in webrequests.

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images2x/GIS2BIM_CreateBoundingBox.png]]

## CreateBoundingBoxLATLONG

create boundingbox with from lat/long coordinate in degrees

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images2x/GIS2BIM_CreateBoundingBoxLATLONG.png]]

## DistanceBetweenCoordinatesWGS84

Calculate the distance between 2 lat/lon coördinates in meters

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images2x/GIS2BIM_DistanceBetweenCoordinatesWGS84.png]]

## DoubleToString

Converts a double to a string

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images2x/GIS2BIM_DoubleToString.png]]

## GetMortonCodeCoordinate

Get mortoncode given 2 coordinates and tiledimension.
For more information check: https://en.wikipedia.org/wiki/Z-order_curve

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images2x/GIS2BIM_GetMortonCodeCoordinate.png]]

## GetSharedCoordinate

Get shared coordinate/project basepoint

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images2x/GIS2BIM_GetSharedCoordinate.png]]

## SearchCRS

Search for a Coordinate Reference System

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images2x/GIS2BIM_SearchCRS.png]]

## SetSharedCoordinate

Set shared coordinate/project basepoint

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images2x/GIS2BIM_SetSharedCoordinate.png]]

## TransformCRS_epsg
Uses the ESRI webserver to convert coordinates between coördinatesystems.

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images2x/GIS2BIM_TransformCRS_epsg.png]]

#DUTCHGEO

## AHN3ToPoints

Perform a WCS(Web Coverage Service) webrequest based on a RD-coordinate. Retrieve a Geotiff file. Read the metadata and create a list of dynamopoints.

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images2x/GIS2BIM_AHN3ToPoints.png]]

## BAG3D

Perform a WFS(Web Feature Service) webrequest based on a boundingbox of RD-coordinates(28992). Retrieve an xml-file. Read the metadata and create 3D-solids. Maximum of 1000 buildings per request.

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images2x/GIS2BIM_BAG3D.png]]

## BGT2D

****Example****
[[https://github.com/DutchSailor/GIS2BIM/raw/master/nodes/images2x/GIS2BIM_BGT2D.png]]

