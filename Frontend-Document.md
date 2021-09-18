### Entities

* FoodSearchResponse
* FoodDetailSearchResponse
* RecipeSearchResponse
* StringDataResponse
* UserResponse

* FoodEntity
* FoodDetailEntity
* NutrientsEntity
* RecipeEntity
* RecipeFoodEntity
* UserEntity

All entities which end with "Response" consist of three fields: responseCode, message, and data, and data of different responses have different types, which are the Entities listed above.

All Entities mentioned above have the same structure as the backend document describes [check here](https://github.com/Timc233/miniproj_463/wiki/Backend-API-Document)

### Pages

#### ScanPage
First Page of the scanning function. Users can tap the button at the center to scan the barcode               



### main

we use a bottom navigation bar to navigate between the home page, scan page, and profile page. 
