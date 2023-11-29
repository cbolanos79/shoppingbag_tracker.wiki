### Login ###
First of all, a user needs to authenticate before sending any kind of information
The simplest way to do it is using third party auth services, like google. There are a lot of libraries and good SDK for Golang.
Login in Google is assumpted to be done in the frontend, therefore an auth token is returned (really a JWT token with user information) once the user is logged, and can be used to verify the identity.
If token is not valid, an error is returned during login process.

** Request **
```json
POST /login/google

{
  "token": "..."}
}
```

** Response OK **
```json
HTTP 200

{
 "user": {
   "name": "John",
   "picture_url": "http://...",
 }
}
```

** Response error **
```json
HTTP 422

{
  "message": "There was an error validating auth token"
}
```

### Send receipt
This is the most important endpoint, because it's the responsible of receiving and processing the receipt information. Despiste being a process which can delay for some seconds, it's not planned to run as a background service yet.
In order to process a receipt, an image has to be sent with valid format (currently JPG, TIFF, PDF) and enough quality. If image lacks details or has not enough information, the receipt will not be processed.
Take into consideration each request is charged in AWS, so avoid trial-and-error while uploading receipts.

** Request **
```json
POST /receipt

Headers:
Content-type: multipart/form-data
Authorization: Bearer ...
...
```

```
** Response ok **
{
  "message": "Ticket created successfully",
  "ticket": {
    "id": 1,
    "date": "1/1/2023",
    "supermarket": "Any",
    "items": [
      {
        "concept": "Bread",
        "quantity": 5
        "unit_price": 1
        "price": 5
      },
      ...
    ]
  }
}
```

** Response error **
```
{
  "message": "Missing file"
}
```
