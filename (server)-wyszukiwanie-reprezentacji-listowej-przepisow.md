###Address
GET /rest/recipes?query=jajecznica&page=1&size=20&sort=BY_DATE_ADDED
query, page, size and sort are optional (they have default value)

###Response-Body
```json
{
    "links": [
        {
            "page": "1",
            "href": "http://localhost:8080/rest/recipes?query=test&page=1&size=20&sort=BY_DATE_ADDED"
        }
    ],
    "content": [
        {
            "id": 1,
            "title": "jajecznica",
            "userEmail": "test@test.com",
            "userName":"kowalski",
            "numberOfLikes": 0,
            "photoUrl": "/images/recipe/noImage.png",
            "dateAdded": 1430690400000,
            "lastEdited": 1430756280248
        },
        {
            "id": 2,
            "title": "jajecznica",
            "userEmail": "test@test.com",
            "userName":"kowalski",
            "numberOfLikes": 0,
            "photoUrl": "/images/recipe/noImage.png",
            "dateAdded": 1430690400000,
            "lastEdited": 1430756280378
        },
        {
            "id": 3,
            "title": "jajecznica",
            "userEmail": "test@test.com",
            "userName":"kowalski",
            "numberOfLikes": 0,
            "photoUrl": "/images/recipe/noImage.png",
            "dateAdded": 1430690400000,
            "lastEdited": 1430756280545
        },
        {
            "id": 4,
            "title": "jajecznica",
            "userEmail": "test@test.com",
            "userName":"kowalski",
            "numberOfLikes": 0,
            "photoUrl": "/images/recipe/noImage.png",
            "dateAdded": 1430690400000,
            "lastEdited": 1430756281080
        },
        {
            "id": 5,
            "title": "jajecznica",
            "userEmail": "test@test.com",
            "userName":"kowalski",
            "numberOfLikes": 0,
            "photoUrl": "/images/recipe/noImage.png",
            "dateAdded": 1430690400000,
            "lastEdited": 1430756281264
        }
    ],
    "pageMetadata": {
        "size": 20,
        "totalElements": 5,
        "totalPages": 1,
        "number": 1
    }
}
```