Squeals uses these API Routes to get access to all the businesses around town so that the user can get access to all the local businesses. When a user has experienced the business, they can also leave a review as well! 

## Login
* `GET /login`

## Signup
* `GET /signup`

## Business
A logged in user may create, read, edit and delete a task from the list of all tasks without causing a refresh/redirect.
* `GET /businesses`
* `POST /businesses`
* `GET /businesses/businessId`
* `PUT /businesses/businessId`
* `DELETE /businesses/:businessId`
 
## Reviews
A logged in user may create, read, edit and delete a review that they own.
* `GET /reviews`
* `POST /reviews`
* `GET /reviews/reviewId`
* `PUT /reviews/reviewId`
* `DELETE /reviews/reviewId`


