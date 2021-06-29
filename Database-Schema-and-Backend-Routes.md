![Schema](http://kevinbetker.com/App_Academy/soundblender/Screen%20Shot%202021-06-29%20at%2011.38.00%20AM.png)


## Users
`POST /login`
* Logs in User

`POST /signup`
* Creates and logs in new User

## Collections
`POST /user/:user_id/collection`
* Creates a new collection

`GET /user/:user_id/collection/:collection_id`
* Returns a list of Collections

`PUT /user/:user_id/collection/:collection_id`
* Updates a Collection

`DELETE /user/:user_id/collection/:collection_id`
* Deletes a Collection

## Scenes
`POST /user/:user_id/collection/:collection_id`
* Creates a new collection

`GET /user/:user_id/collection/:collection_id/`
* Creates a new collection
