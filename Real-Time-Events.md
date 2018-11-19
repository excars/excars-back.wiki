Table of Contents

- [From Client to Backend](#from-client-to-backend)
  * [JOIN](#join)
  * [LOCATION](#location)
  * [OFFER_A_RIDE_REQUEST](#offer_a_ride_request)
  * [OFFER_A_RIDE_ACCEPT](#offer_a_ride_accept)
  * [OFFER_A_RIDE_DECLINE](#offer_a_ride_decline)
  * [OFFER_A_RIDE_CANCEL](#offer_a_ride_cancel)
- [From Backend to Client](#from-backend-to-client)
  * [MAP](#map)
  * [RIDE_OFFER](#ride-offer)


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
  "heading": 180  // degrees
}
```

***

### `OFFER_A_RIDE_REQUEST`

Offers a ride to chosen hitchhiker

**Payload**
```javascript
{
  "to": "<HITCHHIKER_UID>"
}
```

***

### `OFFER_A_RIDE_ACCEPT`

Accepts a ride from driver

**Payload**
```javascript
{
  "to": "<DRIVER_UID>"
}
```

***

### `OFFER_A_RIDE_DECLINE`

Declines a ride from driver

**Payload**
```javascript
{
  "to": "<DRIVER_UID>"
}
```

***

### `OFFER_A_RIDE_CANCEL`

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