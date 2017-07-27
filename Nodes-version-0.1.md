### Geoservices
* GeoservicesLibraryNetherlands
* GetLocationdataNetherlands
* WebrequestWFS
* WebrequestWMS


### Coördinates
* CreateBoundingBox
* SetSharedCoordinate

### Geometry
* CreatePointsPolygonFromGMLxy
* CreatePointsPolygonFromGMLxyz
* CreateDetailLinesFromPolygon
* CreateFamilyFromPolyCurve
* FilterGML
* PointInPolygon
* SetImageWidth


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
![CreateBoundingBox](https://github.com/DutchSailor/GIStoBIM/nodes/0.1/images/GIStoBIM.CreateBoundingBox.png)

![CreateBoundingBox](https://github.com/DutchSailor/GIStoBIM/TEST.png)

[[https://github.com/DutchSailor/GIStoBIM/raw/master/nodes/0.1/images/GIStoBIM.CreateBoundingBox.png]]