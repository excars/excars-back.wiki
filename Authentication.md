To authenticate user you need to [obtain](https://gist.github.com/unmade/258970c6e841ad3f1414c88501d73338) Google OAuth2 Code first.

### **`POST /auth/`**

* **Payload**:
```javascript
{
  "code": <Google OAuth2 Code>,
  "redirect_uri": <URL to be redirected to>
}
```

or
```javascript
{
  "id_token": <Google Plus ID Token>,
  "redirect_uri": <URL to be redirected to>
}
```


* **200 Response**:
```javascript
{
    "access_token": <JWT Token>
}
```

In case of any trouble during authentication response will be like this:
* **401 Response**:
```javascript
{
    "reasons": [
        "Authentication failed."
    ],
    "exception": "AuthenticationFailed"
}
```

### **`GET /auth/me/`**

* **Header**:
```javascript
Authorization: Bearer <JWT Token>
```

* **200 Response**:
```javascript
{
    "me": {
        "id": 1,
        "username": "user",
        "email": "user@excars.com",
        "first_name": "FirstName",
        "name": "FirstName LastName",
        "avatar": "link/to/avatar",
        "role": "driver"|"hitchhiker"|null
    }
}
```

In case of expired signature the response will be like this:
* **401 Response**:
```javascript
{
    "reasons": [
        "Signature has expired."
    ],
    "exception": "Unauthorized"
}
```