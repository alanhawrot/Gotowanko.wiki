### Address: 
GET /recipes/{id}

### Response-Body:
 ```json
get recipe
No search results.
 URL params   Headers (1)


Add preset   
Send    Save   Preview  Pre-request script   Tests   Add to collection Reset
BodyCookiesHeaders (4)Tests
STATUS 200 OK
TIME 58 ms
Pretty Raw Preview  JSON Copy
{
"title": "jajecznica",
"dateAdded": 1430604000000,
"lastEdited": 1430663967627,
"approximateCost": 100,
"likesNumber": 0,
"cookingTime": 360000,
"photoUrl": "http://localhost:8080/images/recipe/noImage.png",
"recipeSteps": [
{
"title": "Przygotowanie cebulki",
"description": "Na patelnie dodajemy 10g masła, rozpuszczamy na małym ogniu. Drobno pokrojoną cebulkę dodajemy, smażymy na złocisto.",
"ingredients": [
{
"name": "warzywa",
"id": 1,
"iconUrl": "/imagers/warzywa.png",
"amount": 10,
"unitName": "Kilogram",
"unitShortName": "Kg",
"unitId": 1
}
],
"photoUrl": "http://localhost:8080/images/recipe/noImage.png",
"videoUrl": "https://www.youtube.com/watch?v=caV9RdKA0ag",
"realizationTime": 120000,
"timerDuration": 60000
}
],
"comments": [
{
"id": 1,
"content": "some comment",
"lastEdited": 1420066800000
}
]
}
```