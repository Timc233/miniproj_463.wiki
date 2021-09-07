## Food Search

**Description:** Search food by barcode

**Address:** localhost**:**port/food/search

**Request Type:** GET

**API Parameters:**

|No|Name|Data Type|IsRequired|Sample|Description|
|---|---|---|---|---|---|
|1|barCode|String|Yes|894700010069|Barcode of food|

**Result:**

Data Type: JSON

|No|Name|Data Type|IsRequired|Sample|Description|
|---|---|---|---|---|---|
|1|responseCode|Integer|Yes|200|Http response status code|
|2|message|String|Yes|Request success|Information related to the response|
|3|Data|JSONObject|Yes||Data|
|3.1|foodName|String|Yes|NON-FAT GREEK YOGURT WITH PEACH ON THE BOTTOM, PEACH|Food Name|
|3.2|caloriesPerServing|Double|Yes|80.0|Energy value of food per seving in terms of calories|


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
