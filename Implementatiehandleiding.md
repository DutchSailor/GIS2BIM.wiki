
**Inleiding **
* Dynamoversie: 2.3
* Revitversie: 2020.2
* GIS2BIM-versie: 0.11.10

**Gebruikte packages **
* Clockwork for Dynamo 2.x
* GIS2BIM for Dynamo 2.x 

**Belangrijk**
* Sla een project altijd op. Anders werken de scripts niet. Het defaultpad om afbeeldingen tijdelijk op de te slaan is namelijk in dezelfde map als het revit-project.
* Alle gebruikersinstellingen(teksttype, lijnstijlen, filled regions familytemplatepaths, shared parameternamen, materiaalnamen)  voor de graphs worden uitgelezen uit GIS2BIM_CompanySettings. Je hoeft dus alleen deze node aan te passen naar je eigen Revittemplate instellingen en vervolgens op te slaan. 

**Toelichting per script hoe het werkt.**

**1 Geocoding & views**
* Create views
Er worden een aantal floorplan views gemaakt die gebruikt kunnen worden om 2D GIS-data in te laden.

* Bepaal locatie m.b.v. Revit Site Location
Dit kun je zonder dynamoscript doen in Revit Site Location. Deze locatiegegevens(WGS84) worden gebruikt als projectlocatie.

* Bepaal locatie m.b.v. Adres
Gebruik de PDOK-server om op basis van een adres een RD-coordinaat/WGS84 op te halen. Deze wordt ingesteld in de Revit Site Location.

**2 Rasterdata**
* Luchtfoto 2016
Maakt een boundingbox rondom de projectlocatie op basis van RD-coordinaten. Vervolgens via WMS een afbeelding ophalen en opslaan. Daarna importeren in de current view.

Idem.
* Luchtfoto 2017
* Luchtfoto 20181
* Geluidskaart alle bronnen
* Bestemmingsplan
* Bestemmingsplan bouwvlak
* BGT
* Natura2000
* Opentopo

**3 Vectordata**
* Kadaster+BAG 2D
* Bouwvlak bestemmingsplan

**4 3D data**
* 3D BAG 
* AHN3 Toposurface

