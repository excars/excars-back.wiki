## Table of Contents

- [Joining](#post-apiridesjoin)
- [Getting user profile](#get-apiprofilesuser_uid)
- [Getting current user profile](#get-apiprofilesme)
- [Creating ride request](#post-apirides)
- [Updating ride request](#put-apiridesride_uid)
- [Getting current ride](#get-apiridescurrent)
- [Leaving](#delete-apiridesleave)

### **`POST /api/rides/join`**

Sets role for current user

**Payload**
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

**Response**
```javascript
{
  "uid": "<USER_UID>",
  "name": "FirstName LastName",
  "avatar": "https://path.to.avatar",
  "role": "driver"|"hitchhiker",
  "destination": {
    "name": "Porto Bello",
    "latitude": 34.6709681,
    "longitude": 33.0396582
  },
}
```

***

### **`GET /api/profiles/me`**

Returns profile for current user. Fields `role` and `destination` are optional

**Response**
```javascript
{
  "uid": "<USER_UID>",
  "name": "FirstName LastName",
  "avatar": "https://path.to.avatar",
  "role": "driver"|"hitchhiker",
  "destination": {
    "name": "Porto Bello",
    "latitude": 34.6709681,
    "longitude": 33.0396582
  },
}
```

### **`POST /api/rides`**

Creates an offer or request for a ride from a current user to chosen one

**Payload**
```javascript
{
  "receiver": <USER_UID TO WHOM OFFER/REQUEST A RIDE>,
}
```

***

### **`PUT /api/rides/<ride_uid>`**

Updates ride request status

* `passenger_uid` - this field is required when driver performs update.

**Payload**
```javascript
{
  "status": "accepted"|"declined",
  "passenger_uid": "0962e92e-3221-4c26-9746-7b4d4d9bd174"
}
```

***

### **`GET /api/rides/current`**

Returns current ride

**Response**
```javascript
{
  "uid": "2afbd91e-16ea-4e21-ac91-2fdb1c526f5f",
  "driver": <DRIVER PROFILE>,
  "passengers": [
    {
      "status": "accepted"|"declined",
      "profile": <PASSENGER PROFILE>
    },
    ...
  ]
}
```

***

### **`DELETE /api/rides/leave`**

Remove role for current user. If current role is driver and user has a ride it will be terminated