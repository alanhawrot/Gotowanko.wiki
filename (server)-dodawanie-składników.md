###Address
POST /ingredients

###Request-Headers
Content-Type: application/json

###Request-Body
```json
{
    "name": "marchewka",
    "iconUrl": "/images/ingredients/marchewka.png",
    "ingredientCategoryIds" : [1]
}
```
###Response-Body
```json
{
 "ingredientId" : 1
}
```