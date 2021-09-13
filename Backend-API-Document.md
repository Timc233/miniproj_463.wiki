## Food Search

**Description:** Search food by barcode

**Address:** localhost:port/food/search

**Request Type:** GET

**API Parameters:**

|No|Name|Data Type|IsRequired|Sample|Description|Note|
|---|---|---|---|---|---|---|
|1|barcode|String|Yes|894700010069|Barcode of food||

**Result:**

Data Type: JSON

|No|Name|Data Type|IsRequired|Sample|Description|Note|
|---|---|---|---|---|---|---|
|1|responseCode|Integer|Yes|200|Http response status code||
|2|message|String|Yes|Request success|Information related to the response||
|3|Data|JSONObject|Yes||Data||
|3.1|foodName|String|Yes|NON-FAT GREEK YOGURT WITH PEACH ON THE BOTTOM, PEACH|Food Name||
|3.2|caloriesPerServing|Double|Yes|80.0|Energy value of food per seving in terms of calories||


**Result Sample:**
```
{
    "responseCode": 200,
    "message": "Request success",
    "data": {
        "foodName": "NON-FAT GREEK YOGURT WITH PEACH ON THE BOTTOM, PEACH",
        "caloriesPerServing": 80.0
    }
}
```

## Food Detail Search

**Description:** Search detail information of food

**Address:** localhost:port/food/searchDetail

**Request Type:** GET

**API Parameters:**

|No|Name|Data Type|IsRequired|Sample|Description|Note|
|---|---|---|---|---|---|---|
|1|usefoodIndex|Integer|Yes|1488014|Barcode or FDC ID of food||


**Result:**

Data Type: JSON

|No|Name|Data Type|IsRequired|Sample|Description|Note|
|---|---|---|---|---|---|---|
|1|responseCode|Integer|Yes|200|Http response status code||
|2|message|String|Yes|Request success|Information related to the response||
|3|Data|JSONObject|Yes||Data||
|3.1|fdcId|Integer|Yes|1488014|FDC ID of food||
|3.2|foodName|String|Yes|NON-FAT GREEK YOGURT WITH PEACH ON THE BOTTOM, PEACH|Food Name||
|3.3|servingSize|Double|Yes|150.0|Serving size of the food||
|3.4|servingSizeUnit|String|Yes|g|Unit to measure the serving size||
|3.5|nutrients|List|Yes||List of food nutrients||
|3.5.1|Attribute|String|Yes|cholesterol|Name of the food nutrient||
|3.5.2|Value|Double|Yes|4.5|Value of the food nutrient in grams per serving size||


**Result Sample:**
```
{
    "responseCode": 200,
    "message": "Request success",
    "data": {
        "fdcId": 1488014,
        "foodName": "NON-FAT GREEK YOGURT WITH PEACH ON THE BOTTOM, PEACH",
        "servingSize": 150.0,
        "servingSizeUnit": "g",
        "nutrients": [
            {
                "Attribute": "fat",
                "Value": 0.0
            },
            {
                "Attribute": "saturatedFat",
                "Value": 0.0
            },
            {
                "Attribute": "transFat",
                "Value": 0.0
            },
            {
                "Attribute": "cholesterol",
                "Value": 4.5
            },
            {
                "Attribute": "sodium",
                "Value": 49.5
            },
            {
                "Attribute": "carbohydrates",
                "Value": 16.995
            },
            {
                "Attribute": "fiber",
                "Value": 1.05
            },
            {
                "Attribute": "sugars",
                "Value": 15.0
            },
            {
                "Attribute": "protein",
                "Value": 12.0
            },
            {
                "Attribute": "calcium",
                "Value": 150.0
            },
            {
                "Attribute": "iron",
                "Value": 0.0
            },
            {
                "Attribute": "potassium",
                "Value": 190.5
            },
            {
                "Attribute": "calories",
                "Value": 120.0
            }
        ]
    }
}
```

## Recipe Insertion

**Description:** Add food to recipe

**Address:** localhost:port/food/add

**Request Type:** POST

**API Parameters:**

|No|Name|Data Type|IsRequired|Sample|Description|Note|
|---|---|---|---|---|---|---|
|1|userId|Integer|Yes|1|User ID number||
|2|foodIndex|String|Yes|894700010069|Barcode or FDC ID of food||
|3|recipeId|String|No|1|Recipe ID by user|If vacant, assign new recipe ID by default|
|4|recipeDescription|String|Yes|Morning Recipe|Text description of each recipe||
|5|amount|Double|Yes|200|Amount of food in food serving unit||

**Result:**

Data Type: JSON

|No|Name|Data Type|IsRequired|Sample|Description|Note|
|---|---|---|---|---|---|---|
|1|responseCode|Integer|Yes|200|Http response status code||
|2|message|String|Yes|Request success|Information related to the response||
|3|Data|JSONObject|Yes||Data||
|3.1|foodName|String|Yes|NON-FAT GREEK YOGURT WITH PEACH ON THE BOTTOM, PEACH|Food Name||


**Result Sample:**
```
{
    "responseCode": 200,
    "message": "Request success",
    "data": "Food add to recipe successful"
}
```

## Search Recipe

**Description:** Search recipe by user ID

**Address:** localhost:port/food/searchRecipe

**Request Type:** POST

**API Parameters:**

|No|Name|Data Type|IsRequired|Sample|Description|Note|
|---|---|---|---|---|---|---|
|1|userId|Integer|Yes|1|User ID number||


**Result:**

Data Type: JSON

|No|Name|Data Type|IsRequired|Sample|Description|Note|
|---|---|---|---|---|---|---|
|1|responseCode|Integer|Yes|200|Http response status code||
|2|message|String|Yes|Request success|Information related to the response||
|3|Data|JSONObject|Yes||Data||
|3.1|Recipe|List|Yes||List of recipes|List in ascending order by recipe ID|
|3.1.1|recipeId|Integer|Yes|1|Recipe ID||
|3.1.2|recipeDescription|String|Yes|Morning Recipe|Text description to the recipe||
|3.1.3|totalCalories|Double|Yes|33333333333333|Total calories of this recipe
|3.1.4|foods|List|Yes||List of foods||
|3.1.4.1|recipeId|Integer|Yes|5|Unique recipe ID to each food||
|3.1.4.2|foodName|String|Yes|NON-FAT GREEK YOGURT WITH PEACH ON THE BOTTOM, PEACH|Food name||
|3.1.4.3|caloriePerServing|Double|Yes|80.0|Energy per serving in calories||
|3.1.4.4|servingSize|Double|Yes|150.0|Serving size of the food||
|3.1.4.5|servingSizeUnit|String|Yes|g|Unit to measure the serving size||
|3.1.4.6|amount|Double|Yes||Amount of food ||

**Result Sample:**
```
{
    "responseCode": 200,
    "message": "Request success",
    "data": [
        {
            "userDefinedRecipeId": 1,
            "recipeDescription": "Morning",
            "totalCalories": 53.33333333333333,
            "foods": [
                {
                    "recipeId": 1,
                    "foodName": "NON-FAT GREEK YOGURT WITH PEACH ON THE BOTTOM, PEACH",
                    "caloriePerServing": 80.0,
                    "servingSize": 150.0,
                    "servingSizeUnit": "g",
                    "amount": 100.0
                }
            ]
        },
        {
            "userDefinedRecipeId": 2,
            "recipeDescription": "Evening",
            "totalCalories": 739.8064516129032,
            "foods": [
                {
                    "recipeId": 2,
                    "foodName": "NON-FAT GREEK YOGURT WITH PEACH ON THE BOTTOM, PEACH",
                    "caloriePerServing": 80.0,
                    "servingSize": 150.0,
                    "servingSizeUnit": "g",
                    "amount": 120.0
                },
                {
                    "recipeId": 4,
                    "foodName": "DARK CHOCOLATE SOFT BAKED COOKIES, DARK CHOCOLATE",
                    "caloriePerServing": 419.0,
                    "servingSize": 31.0,
                    "servingSizeUnit": "g",
                    "amount": 50.0
                }
            ]
        },
        {
            "userDefinedRecipeId": 3,
            "recipeDescription": "Noon",
            "totalCalories": 80.0,
            "foods": [
                {
                    "recipeId": 3,
                    "foodName": "NON-FAT GREEK YOGURT WITH PEACH ON THE BOTTOM, PEACH",
                    "caloriePerServing": 80.0,
                    "servingSize": 150.0,
                    "servingSizeUnit": "g",
                    "amount": 150.0
                }
            ]
        }
    ]
}
```

## Food Deletion

**Description:** Delete food from user

**Address:** localhost:port/food/deleteFood

**Request Type:** POST

**API Parameters:**

|No|Name|Data Type|IsRequired|Sample|Description|Note|
|---|---|---|---|---|---|---|
|1|userId|Integer|Yes|1|User ID number||
|2|recipeId|Integer|Yes|1|Recipe ID Unique to each food|It's different from an user defined recipe ID|


**Result:**
```
{
    "responseCode": 200,
    "message": "Request success",
    "data": "Food(2) has been deleted from user(1)"
}
```




## Recipe Deletion

**Description:** Delete recipe from user

**Address:** localhost:port/food/deleteRecipe

**Request Type:** POST

**API Parameters:**

|No|Name|Data Type|IsRequired|Sample|Description|Note|
|---|---|---|---|---|---|---|
|1|userId|Integer|Yes|1|User ID number||
|2|userDefinedRecipeId|Integer|Yes|1|Recipe ID defined by user||


**Result:**
```
{
    "responseCode": 200,
    "message": "Request success",
    "data": "Recipe(2) has been deleted from user(1)"
}
```

## User Registration

**Description:** Sign up user to the system

**Address:** localhost:port/user/add

**Request Type:** POST

**API Parameters:**

|No|Name|Data Type|IsRequired|Sample|Description|Note|
|---|---|---|---|---|---|---|
|1|userEmail|String|Yes|test@gmail.com|User email||
|2|userName|String|Yes|test123|User name||
|3|password|String|Yes|password|User password|

**Result:**

Data Type: JSON

|No|Name|Data Type|IsRequired|Sample|Description|Note|
|---|---|---|---|---|---|---|
|1|responseCode|Integer|Yes|200|Http response status code||
|2|message|String|Yes|Request success|Information related to the response||
|3|Data|String|Yes|Data|User registration success||

**Result Sample:**
```
{
    "responseCode": 200,
    "message": "Request success",
    "data": "User registration success"
}
```

## User Login

**Description:** Sign user into the system

**Address:** localhost:port/user/login

**Request Type:** POST

**API Parameters:**

|No|Name|Data Type|IsRequired|Sample|Description|Note|
|---|---|---|---|---|---|---|
|1|userEmail|String|Yes|test@gmail.com|User email||
|2|password|String|Yes|password|User password|

**Result:**

Data Type: JSON

|No|Name|Data Type|IsRequired|Sample|Description|Note|
|---|---|---|---|---|---|---|
|1|responseCode|Integer|Yes|200|Http response status code||
|2|message|String|Yes|Request success|Information related to the response||
|3|Data|JsonObject|Yes|Data|||
|3.1|userId|Integer|Yes|1|User ID||

**Result Sample:**
```
{
    "responseCode": 200,
    "message": "Request success",
    "data": {
        "userId": 1
    }
}
```