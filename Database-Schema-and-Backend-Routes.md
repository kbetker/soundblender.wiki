## Users
`POST /login`
* Logs in User

`POST /signup`
* Creates and logs in new User

## Collections
`POST /users/:user_id/collection`
* Creates a new collection

`GET /users/:user_id/collection/:collection_id`
* Returns a list of Collections

`PUT /users/:user_id/collection/:collection_id`
* Updates a Collection

`DELETE /users/:user_id/collection/:collection_id`
* Deletes a Collection
