### Geoservices
* GeoservicesLibraryNetherlands
* GetLocationdataNetherlands
* WebrequestWFS
* WebrequestWMS

### Coördinates
* CreateBoundingBox
* SetSurveyPoint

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
* City
* Streetname
* HouseNumber

****Output****
* RD-coordinate X
* RD-coordinate Y
* postalcode
* sectie kadaster
* perceel kadaster
* longitude
* latitude
