Miniproj_463 is a project exploring REST API.

The API used here is FoodData Central API from [FDC](https://fdc.nal.usda.gov/index.html).

## Quick Links

* [Project Report](https://github.com/Timc233/miniproj_463/wiki/Project-Report)
* [Backend API Document](https://github.com/Timc233/miniproj_463/wiki/Backend-API-Document)
* [Frontend Document](https://github.com/Timc233/miniproj_463/wiki/Frontend-Document)
* [Video Instruction](https://drive.google.com/file/d/1J9sSbZeLXpz5ErUVwDuqORIe2ygHU9-B/view?usp=sharing) (Can only access with bu account)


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

