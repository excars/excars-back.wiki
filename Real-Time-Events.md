Table of Contents

- [From Client to Backend](#from-client-to-backend)
  * [JOIN](#join)
  * [LOCATION](#location)
  * [OFFER_FOR_A_RIDE](#offer_for_a_ride)
  * [ACCEPT_OFFER_FOR_A_RIDE](#accept_offer_for_a_ride)
  * [DECLINE_OFFER_FOR_A_RIDE_DECLINE](#decline_offer_for_a_ride)
  * [CANCEL_OFFER_FOR_A_RIDE](#cancel_offer_for_a_ride)
- [From Backend to Client](#from_backend_to_client)
  * [MAP](#map)
  * [RIDE_OFFER](#ride_offer)
  * [OFFER_FOR_A_RIDE_ACCEPTED](#offer_for_a_ride_accepted)
  * [OFFER_FOR_A_RIDE_DECLINED](#offer_for_a_ride_declined)


## From Client to Backend

### `JOIN`

Shows user on the map according to his role

**Payload**
```javascript
{
  "role": "driver"|"hitchhiker"
}
```

***

### `LOCATION`

Current user location

**Payload**
```javascript
{
  "latitude": 34.67,
  "longitude": 33.04, 
  "course": 180,  // The direction in which the device is traveling, measured in degrees and relative to due north
  "speed": 30  // The instantaneous speed of the device, measured in meters per second
}
```

***

### `OFFER_FOR_A_RIDE`

Offers a ride to chosen hitchhiker

**Payload**
```javascript
{
  "to": "<HITCHHIKER_UID>"
}
```

***

### `ACCEPT_OFFER_FOR_A_RIDE`

Accepts a ride from driver

**Payload**
```javascript
{
  "to": "<DRIVER_UID>"
}
```

***

### `DECLINE_OFFER_FOR_A_RIDE`

Declines a ride from driver

**Payload**
```javascript
{
  "to": "<DRIVER_UID>"
}
```

***

### `CANCEL_OFFER_FOR_A_RIDE`

Cancels offer for a ride to hitchhiker. Cancel can only be made before hitchhiker accepts it

**Payload**
```javascript
{
  "to": "<HITCHHIKER_UID>"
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
        "heading": 180  // degrees
    }
  },
  ...
]
```
***

### `RIDE_OFFER`

Notifies hitchhiker he's been offered a ride

**Payload**
```javascript
{
  "from": "<DRIVER_UID>"
}
```

***

### `OFFER_FOR_A_RIDE_ACCEPTED`

Notifies driver his offer has been accepted

**Payload**
```javascript
{
  "from": "<HITCHHIKER_UID>"
}
```

***

### `OFFER_FOR_A_RIDE_DECLINED`

Notifies driver his offer has been declined

**Payload**
```javascript
{
  "from": "<HITCHHIKER_UID>"
}
```