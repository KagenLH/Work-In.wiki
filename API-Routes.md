#### All API routes in this application are reached with an endpoint that begins with `/api`. The remainder of the routes that follow can be assumed to have `/api` at the beginning. All request bodies sent to the API must be sent in JSON format, and all responses are sent in JSON format as well.

## Session Router
### `GET /session/`
   If a user object is sent attached to the request, this route will send back the user information in the database that corresponds with that token.

### `POST /session/`
   The API server will read the login credentials from the request body (which must come in the form ```{ credential: <username or email>, password: <corresponding password> }```). If there is a user with that credential and password, a JWT with the user information will be created and attached as a cookie to the response and sent back to the user. If there is no match, an error status of 401 will be sent back on the response.

### `DELETE /session/`
   The server will simply clear the JWT token cookie from the response and return a success message.

## User Router 
### `POST /users/`
   This route is responsible for user registration. It will run a list of input validations, and if all of them pass and the username/email are available, a new user will be created and a corresponding JWT will be set on the response and sent back to the user.

## Listings Router
### `GET /listings/`
   All of the listings in the database will be returned as a response.

### `GET /listings/:id`
   The server will query the database for a listing with the ID in the request URL, and if one is found, it will return the object for that listing.

### `POST /listings/`
   After running through a list of input validations and verifying that the request is coming from a logged in user, a listing will be created with the corresponding data in the request body and attached to the user sending the request. The request body should be formatted like so (JavaScript object based example):
```
{
    name,
    address,
    city,
    state,
    country,
    price,
    description,
}
```

### `PUT /listings/:id`
   After running through the same list of input validations as the `POST /listings/` route, and validating that the request is coming from the user that owns the corresponding listing, the database will be updated with the new listing information and a success message will be sent as the response. The request body should be structured the same as the `POST /listings/` route.

### `DELETE /listings/:id`
   If the listing with the given ID exists and the user sending request is the owner of that listing, the listing will be destroyed and a success message returned. If either of those conditions are false, the response will return as an error.

## Image Router
### `DELETE /images/:id/`
   This route is used in the listing edit page when a user removes an image from their listing. It will check that the user sending the request is the owner of the listing that the image is associated to, and if so, the image will be destroyed and a success message returned as a response. If not, the response will be sent as an error.

## Booking Router
### `GET /bookings/`
   Provides a list of all bookings that belong to the user sending the request.

### `GET /bookings/:id`
   Will retrieve the details of the booking with the given ID, but only if the user sending the request is the owner of that booking. Response with an error if the booking does not exist or the user does not own the booking.

### `POST /bookings/`
   After a series of input validations, a booking with data from the request body will be created and attached to the user sending the request. The request body should look like this (JavaScript Object based example):
```
{
    listingId,
    startTime,
    endTime,
}
```
### `DELETE /bookings/:id`
   If the user sending the request owns the booking with the given ID, the booking will be destroyed and a response with a success message will be sent. Otherwise, the response will be sent back as an error.

## Reviews Router 
### `POST /reviews/`
   If the user sending the request owns the booking that is sent with the request body, and there is not already a review that exists for that booking, then a review will be created with the data from the request body and attached to the corresponding user and booking. The request body should look like this (JavaScript Object based example):
```
{
    bookingId,
    numStars,
    content,
}
```

### `DELETE /reviews/:id`
   If the review with the given ID exists and the user sending the request owns that review, then the review will be destroyed and a success message sent with the response. Otherwise, the response will be sent as an error.

### `TODO: PUT /reviews/:id`
   Currently users cannot edit a review that they have created. In the future there should be an API route that enables this functionality. It can use the same request body format as the POST route, with an added validation to confirm ownership of the review by the source of the request.

## Search Router
### `GET /search/:keyword`
   Provides a list of listings that have any of the following attributes partially matching the keyword: `[name, address, city, state, country]`. The response output is limited to 5 items.