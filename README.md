
# Hotel Booking API Test Automation

Postman collection testing the Restful-Booker API: authentication and the full booking lifecycle.

## Coverage

- generateToken
- createBooking
- getBookingIds
- getBooking
- updateBooking (PUT)
- partialUpdate (PATCH)
- deleteBooking
- Status code, response body and data consistency checks (Chai.js)
- Request chaining via environment variables (token, bookingId)

## Technologies & Tools

- Postman
- JavaScript
- Chai.js
- Newman
- REST API

## Run with Newman

Install Newman:

```bash
npm install -g newman
```

Run the collection:

```bash
newman run HotelReservationTests.json
```
