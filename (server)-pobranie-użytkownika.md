###Address
GET /users/{id}

###Request-Headers
Cookie: JSESSION=...

###Response-Body
```json
{
    "id": 1,
    "email": "test@test.com",
    "name": "kowalski",
    "recipes": [
        {
            "id": 1,
            "title": "jajecznica",
            "dateAdded": 1430776800000,
            "lastEdited": 1430840510158,
            "likesNumber": 1
        }
    ],
    "comments": [
        {
            "id": 1,
            "content": "komentarz",
            "lastEdited": 1430840572431,
            "recipeId": 1,
            "recipeTitle": "jajecznica"
        }
    ],
    "registrationDate": 1430776800000,
    "lastLogged": 1430840421135,
    "recipeLikes": [
       1,
       2
    ]
}
```