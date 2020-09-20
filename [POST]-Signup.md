# Signup

|METHOD| PATH | DESCRIPTION|
|:---:|:---:|:---:|
|POST | /signup | Add new user account


## Request Body
```json
{
     "name": "Junghun Yang",
     "pwd": "12345",
     "email": "maestroprog@seoultech.ac.kr",
     "grade": 4,
     "school": "seoultech",
     "stdNum": "15109342"
}
```

## Response Body

- 200 OK
```json
{
    "status": 200,
     "msg": "Signup success!",
}
```

- 500 Internal Server Error
```json
{
    "status": 500,
     "msg": "Internal Server Error!",
}
```

- 400 Bad Request
```json
{
    "status": 400,
     "msg": "Bad Request!",
}
```

- 502 DB Error(Bad Gateway)
```json
{
    "status": 502,
     "msg": "DB Error!",
}
```


