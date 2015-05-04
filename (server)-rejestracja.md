DODAĆ HTTPS!

###Address
POST /users

###Request-Body
```json
{
    "name":"kowalski", 
    "email": "test@test.com",
    "password": "test123"
}
```

###Response-Body
```json
{
    "id": number,
    "email": "test@test.com",
    "name":"kowalski",
    "registrationDate": number
}
```