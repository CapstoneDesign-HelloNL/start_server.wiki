# Resign Access Token


|METHOD| PATH | DESCRIPTION|
|:---:|:---:|:---:|
|POST | /resign | Verify login user and resign accessToken & refreshToken

## Request Header
```
"Content-Type": "application/json",
"refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwiaWF0IjoxNTE2MjM5MDIyLCJleHAiOiIyMDIwLTEyLTAyVDE4OjI1OjQzLjUxMVoifQ.RSbTGVErU-6GXwDa7OzGuT8PPnQBPvxrJNnoH3lPq1g"

```

## Request Body
```json
```
## Token payload
- __accessToken__
```json
{
  "sub": "1234567890",
  "email": "maestroprog@seoultech.ac.kr",
  "iat": 1516239022,
  "exp": "2020-11-18T20:25:43.511Z"
}
```
- __refreshToken__
```json
{
  "sub": "1234567890",
  "iat": 1516239022,
  "exp": "2020-12-02T20:25:43.511Z"
}
```

## Response Body

- __200 OK__
```json
{
    "status": 200,
     "msg": "Resign success!",
     "data": {
                  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwiZW1haWwiOiJtYWVzdHJvcHJvZ0BzZW91bHRlY2guYWMua3IiLCJpYXQiOjE1MTYyMzkwMjIsImV4cCI6IjIwMjAtMTEtMThUMjA6MjU6NDMuNTExWiJ9.o-Y1wLfg2ocrBzTdTnCKt7agjoS909YBrpQiAVM2edI",
                  "refreshToken: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwiaWF0IjoxNTE2MjM5MDIyLCJleHAiOiIyMDIwLTEyLTAyVDIwOjI1OjQzLjUxMVoifQ.SJHGyWqI1xZRFJWmxIHDOk-nAat7NdR6xWBrBbccWVQ"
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

- __401  Unauthorized(Expired Token, Invalid Token)__
```json
{
    "status": 401,
     "msg": "Token is Invalid or Expired!",
}
```

- __502 DB Error(Bad Gateway)__
```json
{
    "status": 502,
     "msg": "DB Error!",
}
```


