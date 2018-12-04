Table of Contents

- [From Client to Backend](#from-client-to-backend)
  * [LOCATION](#location)
- [From Backend to Client](#from_backend_to_client)
  * [MAP](#map)
  * [RIDE_OFFERED](#ride_offered)
  * [RIDE_REQUESTED](#ride_requested)
  * [RIDE_ACCEPTED](#ride_accepted)
  * [RIDE_DECLINED](#ride_declined)


Real-time interaction is based on WeSockets and includes only one endpoint.

### **`WS /channel/`**

* **Payload**:
```javascript
{
  "type": <EVENT_TYPE>,
  "data": {...}  // message payload
}
```


## From Client to Backend

***

### `LOCATION`

Current user location

**Payload**
```javascript
{
  "latitude": 34.67,
  "longitude": 33.04, 
  "course": 179.9,  // The direction in which the device is traveling, measured in degrees and relative to due north
  "speed": 30.1  // The instantaneous speed of the device, measured in meters per second
}
```


## From Backend to Client

### `MAP`

List of current drivers and hitchhikers. This event sends every N seconds

**Payload**
```javascript
[
  {
    "uid": "<UID>",
    "role": "driver"|"hitchhiker",
    "location": {
        "latitude": 34.67,
        "longitude": 33.04,
        "course": 179.9,
        "speed": 30.1
    }
  },
  ...
]
```
***

### `RIDE_OFFERED`

Notifies user he's been offered a ride

**Payload**
```javascript
{
  "ride_uid": "<RIDE_UID>",
  "from": "<USER_UID WHO OFFERED A RIDE>",
  "to": "<USER_UID TO WHOM RIDE WAS OFFERED>"
}
```

***

### `RIDE_REQUESTED`

Notifies user he's been requested a ride

**Payload**
```javascript
{
  "ride_uid": "<RIDE_UID>",
  "from": "<USER_UID WHO REQUESTED A RIDE>",
  "to": "<USER_UID TO WHOM RIDE WAS REQUESTED>"
}
```

***

### `RIDE_ACCEPTED`

Notifies user his offer/request has been accepted

**Payload**
```javascript
{
  "ride_uid": "<RIDE_UID>"
}
```

***

### `RIDE_DECLINED`

Notifies user his offer/request has been declined

**Payload**
```javascript
{
  "ride_uid": "<RIDE_UID>"
}
