# Signup

|METHOD| PATH | DESCRIPTION|
|:---:|:---:|:---:|
|POST | /signup | Add new user account

## Request Header
```
application/json
```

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

- __200 OK__
```json
{
    "status": 200,
     "msg": "Signup success!",
}
```

- __500 Internal Server Error__
```json
{
    "status": 500,
     "msg": "Internal Server Error!",
}
```

- __400 Bad Request__
```json
{
    "status": 400,
     "msg": "Bad Request!",
}
```

- __502 DB Error(Bad Gateway)__
```json
{
    "status": 502,
     "msg": "DB Error!",
}
```


