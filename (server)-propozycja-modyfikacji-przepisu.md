### Address: 
POST /recipes/proposition/{id}

### Request-Headers:
Content-Type: application/json

### Request-Body:
```json
{"title" : "jajecznica",
 "approximateCost" : 100,
 "photoUrl" : "http://localhost:8080/images/recipe/noImage.png",
 "cookingTime" : 360000,
   "recipeSteps" : [ 
     { 
      "stepNumber" : 1,
      "photoUrl" : "http://localhost:8080/images/recipe/noImage.png",
      "videoUrl" : "https://www.youtube.com/watch?v=caV9RdKA0ag",
      "timerDuration" : 60000,
      "realizationTime" : 120000,
       "title" : "Przygotowanie cebulki",
       "description" : "Na patelnie dodajemy 10g masła, rozpuszczamy na małym ogniu. Drobno pokrojoną cebulkę dodajemy, smażymy na złocisto.",
       "ingredients" : [ 
         {"ingredientId" : 1,
          "ingredientUnitId" : 1, 
          "ingredientAmount": 10 } ] 
     } 
   ]
}
```

### Response-Body:
```json
{
"recipeUpdatePropositionId": 1
}
```