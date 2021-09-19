Miniproj_463 is a project exploring REST API.

The API used here is FoodData Central API from [FDC](https://fdc.nal.usda.gov/index.html).

## Quick Links

* [Project Report](Project-Report.md)
* [Backend API Document](Backend-API-Document.md)
* [Frontend Document](Frontend-Document.md)


## Install

The project is separated by frontend and backend, which supports by Flutter and JAVA separately. 

### backend

To install backend part, fill in essential parts in the project property 
1. all vacant properties in backend/src/main/resources/application-dev.properties 
2. FDC api_key at backend/src/main/java/com/miniproj/miniproj/service/impl/SearchServiceImpl.java

and package into a jar file.

### frontend

For FrontEnd, we use flutter to develop
1. all entities used to receive API data are saved in /frontend/lib/Entities
2. all UI widgets are saved in /frontend/lib/Pages

