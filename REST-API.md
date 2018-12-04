### **`POST /api/join`**

Sets role for current user

* **Payload**:
```javascript
{
  "role": "driver"|"hitchhiker",
  "destination": {
    "name": "Porto Bello",
    "latitude": 34.6709681,
    "longitude": 33.0396582
  }
}
```

***

### **`GET /api/profiles/<user_uid>`**

Returns user profile for "joined" user.

* **Response**:
```javascript
{
  "uid": "<USER_UID>",
  "name": "FirstName LastName",
  "avatar": "/path/to/avatar",
  "role": "driver"|"hitchhiker",
  "destination": {
    "name": "Porto Bello",
    "latitude": 34.6709681,
    "longitude": 33.0396582
  },
  "distance": 1.4,
  "plate": "NAM 384"|""
}
```

***

### **`POST /api/rides`**

Creates an offer or request for a ride from a current user to chosen one

* **Payload**:
```javascript
{
  "to": <USER_UID TO WHOM OFFER/REQUEST A RIDE>,
}
```

***

### **`PUT /api/rides/<ride_uid>`**

Updates ride status

* **Payload**:
```javascript
{
  "status": "accepted"|"declined"|"cancelled",
}
```
