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
|3.1.3|foods|List|Yes||List of foods||
|3.1.3.1|foodName|String|Yes|NON-FAT GREEK YOGURT WITH PEACH ON THE BOTTOM, PEACH|Food name||
|3.1.3.2|caloriePerServing|Double|Yes|80.0|Energy per serving in calories||
|3.1.3.3|amountInServing|Double|Yes||Amount of food in terms of serving|Currently unable to obtain, this is a placeholder|

**Result Sample:**
```
{
    "responseCode": 200,
    "message": "Request success",
    "data": [
        {
            "recipeId": 1,
            "recipeDescription": "Morning",
            "totalCalories": null,
            "foods": [
                {
                    "foodName": "NON-FAT GREEK YOGURT WITH PEACH ON THE BOTTOM, PEACH",
                    "caloriePerServing": 80.0,
                    "amountInServing": null
                },
                {
                    "foodName": "NON-FAT GREEK YOGURT WITH PEACH ON THE BOTTOM, PEACH",
                    "caloriePerServing": 80.0,
                    "amountInServing": null
                }
            ]
        },
        {
            "recipeId": 2,
            "recipeDescription": "Evening",
            "totalCalories": null,
            "foods": [
                {
                    "foodName": "NON-FAT GREEK YOGURT WITH PEACH ON THE BOTTOM, PEACH",
                    "caloriePerServing": 80.0,
                    "amountInServing": null
                },
                {
                    "foodName": "DARK CHOCOLATE SOFT BAKED COOKIES, DARK CHOCOLATE",
                    "caloriePerServing": 419.0,
                    "amountInServing": null
                }
            ]
        },
        {
            "recipeId": 3,
            "recipeDescription": "Noon",
            "totalCalories": null,
            "foods": [
                {
                    "foodName": "NON-FAT GREEK YOGURT WITH PEACH ON THE BOTTOM, PEACH",
                    "caloriePerServing": 80.0,
                    "amountInServing": null
                }
            ]
        }
    ]
}
```
