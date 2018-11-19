Table of Contents

- [From client to backend](#from-client-to-backend)
  * [JOIN](#join)
  * [LOCATION](#location)
  * [OFFER_A_RIDE_REQUEST](#offer_a_ride_request)
  * [OFFER_A_RIDE_ACCEPT](#offer_a_ride_accept)
  * [OFFER_A_RIDE_DECLINE](#offer_a_ride_decline)
  * [OFFER_A_RIDE_CANCEL](#offer_a_ride_cancel)


## From client to backend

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
  "longitude": 34.06, 
  "latitude": 33.64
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

***
