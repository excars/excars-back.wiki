## Basic event flow for "Offer/request a ride" scenario

### Actors

* `sender` - user who creates offer/request for a ride
* `receiver` - user to whom offer/request for a ride is sent

### Basic Flow

1. _Sender_ creates offer/request for a ride by sending POST to `/api/rides`
    * Backend produces `RIDE_OFFER` to the _receiver_ stream in Redis

2. Backend consumes `RIDE_OFFER` from _receiver_ the stream
    * Backend sends `RIDE_OFFERED`/`RIDE_REQUESTED` to _receiver_ websocket

3. _Receiver_ accepts/declines request/offer for a ride by sending POST to `/api/rides/<ride_uid>`
    * Backend produces `RIDE_ACCEPTED`/`RIDE_DECLINED` to _sender_ stream

4. Backend consumes `RIDE_ACCEPTED`/`RIDE_DECLINED` from _sender_ stream
    * Backend sends `RIDE_ACCEPTED`/`RIDE_DECLINED` to _sender_ websocket
