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

### main

we use a bottom navigation bar to navigate between the home page, scan page, and profile page. 

#### ScanPage
First Page of the scanning function. Users can tap the button at the center to scan the barcode or enter the barcode manually, and a dialog with the food's name and calories will pop up to inform users to check the details of the food.       

#### FoodDetailPage
This is the page to show details of the food and add the food to the recipe. In the center of the page, there is a pie chart showing each nutrient of the food and its percentage, and besides the chart, there are two buttons to switch between different nutrients. At the bottom, users can choose their serving amount and press the button to navigate to the next page.

#### RecipesPage
After choosing the serving amount, users will see a page that lists all the users' recipes, and no matter if users have a recipe, a new button will show up in the first place on the list. Pressing the button or any existing recipes will lead users to a dialog to rename and confirm the addition. After the addition, all pages will be popped and go back to the scan page.

#### ProfilePage
If users want to check their recipes, they can press the bottom navigation bar to go to the profile page on the right. Except for some Basic UI like the user portrait and setting button, there is also a list of user-saved recipes. When users tap anything recipe, they will go to a page of recipe detail which has the total calories at the top and all the foods in the recipe showing below. Also, users can choose to delete the recipe or the food they select.

#### HomePage
When users tap the bottom navigation bar to the left, they will go to the home page. Here the app shows a swiper of recommended recipes' pictures, and when users tap any of them will go to the same recipe detail page as described above. The only difference is that users cannot delete others' recipes, so the icons are different.

#### LoginSignupPage
Before users navigate to any pages which require user info API actions like checking personal recipes in the profile page and adding a recipe in the food detail page, if users haven't logged in, a login page will show up. When users finishing the login, users will return to the previous page.



