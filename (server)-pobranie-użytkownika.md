###Address
GET /users/{id}

###Request-Headers
Cookie: JSESSION=...

###Response-Body
```json
{
    "comments": null | comments dict,
    "recipes": null | recipes dict,
    "lastLogged": number,
    "id": number,
    "registrationDate": number,
    "email": "test@test.com"
}
```