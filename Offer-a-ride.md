## Basic event flow for "Offer a ride" scenario

1. Drivers sends `OFFER_FOR_A_RIDE`
2. Backend produces `RIDE_OFFER` to the hitchhiker stream in Redis
3. Backend consumes `RIDE_OFFER` from the stream
4. Backend sends `RIDE_OFFER` to the Hitchhiker
5. Hitchhiker sends `ACCEPT_OFFER_FOR_A_RIDE`
6. Backend produces `OFFER_FOR_A_RIDE_ACCEPTED` to the Driver stream in Redis
7. Backend consumes `OFFER_FOR_A_RIDE_ACCEPTED`
8. Backend sends `OFFER_FOR_A_RIDE_ACCEPTED` to the Driver

![Event flow](https://res.cloudinary.com/dqdmb8lkr/image/upload/v1542654006/Screenshot_2018-11-19_at_20.56.53_rk2hh2.png)