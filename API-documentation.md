## Request Headers:

```
{
  "Content-Type": "application/json",
  "Accept": "application/vnd.peerly.v1",
  "Authorization": `Bearer ${apiToken}`
}
```

## API Endpoints

1. ### Google login
`POST /v1/oauth/google`

### Payload:
```
access_token: "" (required)
```
### Success Response:

Status code: 200 (ok)

```
{
  data: {
    token: <string>
  }
}
```

### Error Response:

Status Code: 401 (Unauthorized)

```
{ 
  "error": {
    message: "unauthorized user"
  }
}
```

Status Code: 500 (InternalServerError)

```
{ 
  "error": {
     message: "internal server error"
  }
}
```
