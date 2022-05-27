Squeals uses these API Routes to get access to all the businesses around town so that the user can get access to all the local businesses. When a user has experienced the business, they can also leave a review as well! 

## Login
* `GET /login`

## Signup
* `GET /signup`

## Business
A logged in user may create, read, edit and delete a task from the list of all tasks without causing a refresh/redirect.
* `GET /business`
* `POST /business`
* `GET /business/businessId`
* `PUT /business/businessId`
* `DELETE /business/:businessId`

## Reviews
A logged in user may create, read, edit and delete a review that they own.
* `GET /review`
* `POST /review`
* `GET /review/reviewId`
* `PUT /review/reviewId`
* `DELETE /review/reviewId`


