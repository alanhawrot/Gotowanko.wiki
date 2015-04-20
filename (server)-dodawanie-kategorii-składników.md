###Address
POST /ingredients/categories

###Request-Headers
Content-Type: application/json

###Request-Body
```json
{
    "ingredientName": "warzywa",
    "iconUrl": "/images/ingredients/category.png"
}
```
###Response-Body
```json
{
 "ingredientCateogryId" : 1
}
```