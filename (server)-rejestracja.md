DODAĆ HTTPS!

###Address
POST /users

###Request-Body
```json
{
    "name": "kowalski", 
    "email": "test@test.com",
    "password": "test123"
}
```

###Response-Body
```json
{
    "id": 1,
    "email": "test@test.com",
    "registrationDate": 1430839297271,
    "name": "kowalski"
}
```