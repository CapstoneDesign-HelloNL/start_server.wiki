# Signin


|METHOD| PATH | DESCRIPTION|
|:---:|:---:|:---:|
|POST | /signin | Login exist user and issue accessToken & refreshToken

## Request Header
```
application/json
```

## Request Body
```json
{
    "email": "maestroprog@seoultech.ac.kr",
    "pwd": "12345"
}
```
## Token payload
- __accessToken__
```json
{
  "sub": "1234567890",
  "email": "maestroprog@seoultech.ac.kr",
  "iat": 1516239022,
  "exp": "2020-11-18T18:25:43.511Z"
}
```
- __refreshToken__
```json
{
  "sub": "1234567890",
  "iat": 1516239022,
  "exp": "2020-12-02T18:25:43.511Z"
}
```

## Response Body

- __200 OK__
```json
{
    "status": 200,
     "msg": "Signup success!",
     "data": {
                  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwiZW1haWwiOiJtYWVzdHJvcHJvZ0BzZW91bHRlY2guYWMua3IiLCJpYXQiOjE1MTYyMzkwMjIsImV4cCI6IjIwMjAtMTEtMThUMTg6MjU6NDMuNTExWiJ9.iVfG4Z88GYesVXQynWvB4oftu7Wf3LkYNOrwJDFOXNE",
                  "refreshToken: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwiaWF0IjoxNTE2MjM5MDIyLCJleHAiOiIyMDIwLTEyLTAyVDE4OjI1OjQzLjUxMVoifQ.RSbTGVErU-6GXwDa7OzGuT8PPnQBPvxrJNnoH3lPq1g"
             }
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


