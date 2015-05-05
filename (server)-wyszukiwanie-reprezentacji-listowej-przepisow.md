###Address
GET /rest/recipes?query=jajecznica&page=1&size=20&sort=BY_DATE_ADDED

###Additional
query, page, size and sort are optional (they have default value)

###Response-Body
```json
{
    "links": [
        {
            "page": "1",
            "href": "http://localhost:8080/rest/recipes?query=jajecznica&page=1&size=20&sort=BY_DATE_ADDED"
        }
    ],
    "content": [
        {
            "id": 1,
            "title": "jajecznica",
            "userEmail": "test@test.com",
            "userName": "kowalski",
            "numberOfLikes": 1,
            "photoUrl": "/images/recipe/noImage.png",
            "dateAdded": 1430776800000,
            "lastEdited": 1430840510158
        }
    ],
    "pageMetadata": {
        "size": 20,
        "totalElements": 1,
        "totalPages": 1,
        "number": 1
    }
}
```