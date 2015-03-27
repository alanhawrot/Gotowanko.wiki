DODAĆ HTTPS!

###Address
POST /users

###Request-Body
```json
{
    "email": "test@test.com",
    "password": "test123"
}
```

###Response-Body
```json
{
    "id": number,
    "email": "test@test.com",
    "registrationDate": number
}
```