### Geoservices
* **GeoservicesLibraryNetherlands**
* **GetLocationdataNetherlands**
* WebrequestWFS
* WebrequestWMS


### Coördinates
* **CreateBoundingBox**
* **SetSharedCoordinate**

### Geometry
* CreatePointsPolygonFromGMLxy
* CreatePointsPolygonFromGMLxyz
* CreateDetailLinesFromPolygon
* CreateFamilyFromPolyCurve
* FilterGML
* PointInPolygon
* SetImageWidth

## GeoservicesLibraryNetherlands
Library with multiple webadresses which can be used for WFS and WMS webrequests

****Input****
* Boundingboxstring

****Output****
* Webrequests WMS/WFS

****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.1/images/GIStoBIM.GeoservicesLibraryNetherlands.png]]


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
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.1/images/GIStoBIM.GetLocationdataNetherlands.png]]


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
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.1/images/GIStoBIM.CreateBoundingBox.png]]


## SetSharedCoordinate

Set shared coordinate/project basepoint

****Input****
* X
* Y
* Z
* MeterstoMM

****Output****


****Example****
[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.1/images/GIStoBIM.SetSharedCoordinate.png]]