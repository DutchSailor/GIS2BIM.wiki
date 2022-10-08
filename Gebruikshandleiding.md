
**Inleiding**
* Dynamoversie: 2.x
* Revitversie: 2020/2021
* GIS2BIM-versie: GIS2BIM for Dynamo 2.x: 0.11.10

**Gebruikte packages naast GIS2BIM**
* Clockwork for Dynamo 2.x
* Data-shapes
* Springnodes
* MeshToolkit (voor 3D BAG V2)
* Genius Loci (voor materiaal toposurface)
* Iron Python(vanaf Revit 2023)

**Belangrijk**
* Sla een project altijd op. Anders werken de scripts niet. Het defaultpad om afbeeldingen tijdelijk op de te slaan is namelijk in dezelfde map als het revit-project.
* Alle gebruikersinstellingen(teksttype, lijnstijlen, filled regions familytemplatepaths, shared parameternamen, materiaalnamen)  voor de graphs worden uitgelezen uit GIS2BIM_CompanySettings. Je hoeft dus alleen deze node aan te passen naar je eigen Revittemplate instellingen en vervolgens op te slaan. 

**Implementie**
* Revit 2020.2+Dynamo 2.3: Gebruik hiervoor 
* Installeer **GIS2BIM for Dynamo 2.x**(en dus niet GIS2BIM) en de gebruikte packages.
* Plaats de settingsnode in Dynamo'.
* Pas de node aan met je eigen instellingen.

**Toelichting per script hoe het werkt.**

**1 Geocoding & views**
* Create views
Er worden een aantal floorplan views gemaakt die gebruikt kunnen worden om 2D GIS-data in te laden.
[[https://github.com/DutchSailor/GIS2BIM/raw/master/supportfiles/Workflows2x%20Nederland/Workflows2x%20Nederland/1%20Toelichting%20Settingsnode.gif]]

* Bepaal locatie m.b.v. Revit Site Location
Dit kun je zonder dynamoscript doen in Revit Site Location. Deze locatiegegevens(WGS84) worden gebruikt als projectlocatie.

* Bepaal locatie m.b.v. Adres
Gebruik de PDOK-server om op basis van een adres een RD-coordinaat/WGS84 op te halen. Deze wordt ingesteld in de Revit Site Location.

**2 Rasterdata**
* Luchtfoto 2016
Maakt een boundingbox rondom de projectlocatie op basis van RD-coordinaten. Vervolgens via WMS een afbeelding ophalen en opslaan. Daarna importeren in de current view.

[[https://github.com/DutchSailor/GIS2BIM/raw/master/supportfiles/Workflows2x%20Nederland/Workflows2x%20Nederland/2%20WMS.gif]]

* Luchtfoto 2017
* Luchtfoto 20181
* Geluidskaart alle bronnen
* Bestemmingsplan
* Bestemmingsplan bouwvlak
* BGT
* Natura2000
* Opentopo
(bovenstaande scripts idem)

**3 Vectordata**
* Kadaster+BAG 2D
Haalt de kadastrale kaart binnen met sectienummers e.d. Het wordt gecombineerd met het BAG. In 2D filled regions en detaillijnen. De lijntypes e.d. zijn vooraf in te stellen.

[[https://github.com/DutchSailor/GIS2BIM/raw/master/supportfiles/Workflows2x%20Nederland/Workflows2x%20Nederland/3%20Kadaster%2BBAG%202D.gif]]

* Bouwvlak bestemmingsplan



**4 3D data**
* 3D BAG 
Op basis van een WFS van de TU-delft wordt data opgehaald van maximaal 1000 gebouwen uit het BAG met hoogtedata t.o.v. NAP.

* AHN3 Toposurface
Er wordt met WCS een geotiffbestand opgehaald met hoogtedata met een resolutie van 50 cm. Vervolgens wordt deze data hieruit gelezen. Daar wordt een toposurface gemaakt m.b.v. deze hoogtedata.

[[https://github.com/DutchSailor/GIS2BIM/raw/master/supportfiles/Workflows2x%20Nederland/Workflows2x%20Nederland/4%20AHN3.gif]]
