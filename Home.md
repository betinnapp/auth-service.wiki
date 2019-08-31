Api guide

POST /auth/login

Request:

authorization: 
```JSON
{ 
    "user": "user",
    "password": "password"
}
```

Response:
```JSON
{
    "id": "2689b85c-9d7f-4311-b0f9-ecd8de0bc321",
    "firstName": "vitor",
    "lastName": "marques",
    "shortName": "vitor",
    "email": "vitor",
    "birthDate": "1995-10-10T00:00:00.000+0000",
    "work": true,
    "preferences": null,
    "token": "52bcc69b-602f-467a-95de-594cdd1d88bb"
}
```