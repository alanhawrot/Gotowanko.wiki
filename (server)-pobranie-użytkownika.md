###Address
GET /users/{id}

###Request-Headers
Cookie: JSESSION=...

###Response-Body
```json
{
    "comments": null | [with comments],
    "recipes": null | [with recipes],
    "lastLogged": number,
    "id": number,
    "registrationDate": number,
    "email": "test@test.com",
    "name":"kowalski"
}
```