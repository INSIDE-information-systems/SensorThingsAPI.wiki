This wiki summarizes how to use the SensorThings API instances deployed / le wiki récapitule comment utiliser les instances SensorThings API déployées

## specification OGC part 1 : 
- http://www.opengeospatial.org/standards/sensorthings
- ‘Figure 2 Sensing Profile Core Entities’ gives you the model / vous donne le modèle
- chapters 9.3 et 9.4 provide most of the operator for interaction / vous donnent la majorité des opérateurs pour l’interrogation
Ex : ‘Table 9-1 Built-in Filter Operators’ for result operators / pour les comparateurs sur les résultats
EX : ‘Table 9-2 Built-in Query Functions’ for spatial operators, date, string / pour les opérateurs spatiaux, date, string…

![Figure 2 : Sensing Profile Core Entities V1.0](https://github.com/INSIDE-information-systems/SensorThingsAPI/blob/master/Figure2_SensingEntities.png)


![Figure 2 : Sensing Profile Core Entities V1.1](https://github.com/INSIDE-information-systems/SensorThingsAPI/wiki/images/SensingEntities_V_1.1.png)


## deployment
good how-to : https://datacoveeu.github.io/API4INSPIRE/sensorthingsapi/2_Deploy.html

## Query samples / exemples de requêtes
### A°/ good how-to 
https://datacoveeu.github.io/API4INSPIRE/sensorthingsapi/3_GettingData.html

### B°/ local examples 
on http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/

#### all / tous les  featuresOfInsterest
http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/FeaturesOfInterest 
just taking Piezometers / en ne filtrat que sur les Piezomètres (test on URI http://ressource.brgm-rec.fr/data/Piezometre/) 
http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/FeaturesOfInterest?$filter=startswith(name,%27http%3A%2F%2Fressource.brgm-rec.fr%2Fdata%2FPiezometre%2F%27)

#### all the observations of one featureOfInterest (with an order by) / toutes les observation d'un featureOfInterest (avec order by)
http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/FeaturesOfInterest(1255)/Observations?$orderby=resultTime  
http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/FeaturesOfInterest(1255)/Observations?$orderby=phenomenonTime  

#### order by asc VS desc
http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/FeaturesOfInterest(1255)/Observations?$skip=500&$orderby=phenomenonTime+asc   
  
http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/FeaturesOfInterest(1255)/Observations?$skip=500&$orderby=phenomenonTime+desc

#### testing on result value / recherche sur la valeur du résultat
- '< 54' 
http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/FeaturesOfInterest(1255)/Observations?$filter=result%20lt%2054

- '> 54' 
http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/FeaturesOfInterest(1255)/Observations?$filter=result%20lt%2054 

#### defining the amount of information returned in the response / définir la quantité d’information dans la réponse 
- just / juste phenomenonTime,result
http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/FeaturesOfInterest(1255)/Observations?$filter=result%20lt%2054&$select=phenomenonTime,result   
- add more information on one associated object / Ajouter plus d’information sur un des objets associés 
http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/FeaturesOfInterest(1255)/Observations?$orderby=resultTime&$expand=FeatureOfInterest   

http://sensorthings.brgm-rec.fr/SensorThingsFlood/v1.0/Locations?$filter=indexof(name,%27Zorn%27)%20ge%201

http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/Things(1219)/Datastreams?$expand=Observations,ObservedProperty

- XPath style
http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/Things(1219)/Datastreams?$expand=Observations/FeatureOfInterest

#### date filter
- '<2016-01-14T00:00:00Z'
http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/Observations?$filter=resultTime%20lt%202016-01-14T00:00:00Z   
- '>2016-01-14T00:00:00Z'  
http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/Observations?$filter=resultTime%20gt%202016-01-14T00:00:00Z   
- /!\ add/ajouter T00:00:00Z (DateTime) 

#### Spatial Filtering / Recherche spatiale 
- POLYGON ((3 49, 4 49, 4 50, 4 50, 3 49))' 
http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/FeaturesOfInterest?$filter=st_within(feature,%20geography%27POLYGON%20((3%2049,%204%2049,%204%2050,%204%2050,%203%2049))%27)   

#### Testing on 'name' content / recherche sur une chaîne de caractères
- DataStreams ending with'PZ/2' 
http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/Datastreams?$filter=endswith(name,%27PZ/2%27)  

#### Finding all things having observed a given property in the last 
##### 2 Month

https://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/Things?
$select=id,name,description,properties&$expand=Locations&$top=1000&$filter=Datastreams/ObservedProperties/id eq 1 and not Datastreams/phenomenonTime lt now() sub duration'P2M'

##### 2 weeks
https://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/Things? $select=id,name,description,properties&$expand=Locations&$top=1000&$filter=Datastreams/ObservedProperties/id eq 1 and not Datastreams/phenomenonTime lt now() sub duration'P2W'

##### 8 days
https://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/Things? $select=id,name,description,properties&$expand=Locations&$top=1000&$filter=Datastreams/ObservedProperties/id eq 1 and not Datastreams/phenomenonTime lt now() sub duration'P8D'

#### Testing on 'properties' (JSON_Object)
also valid for observation parameters
http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/Sensors?$filter=properties/responsibleParty/organisationName%20eq%20%27Ifremer%20(Antoine%20Huguet)%27

#### DataArray response / réponse en mode DataArray
http://sensorthings.brgm-rec.fr/SensorThingsGroundWater/v1.0/Observations?%24filter=resultTime%20lt%202016-01-14T00:00:00Z&$resultFormat=dataArray
