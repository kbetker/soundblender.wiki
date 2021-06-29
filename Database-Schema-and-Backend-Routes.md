![Schema](http://kevinbetker.com/App_Academy/soundblender/soundblender_schema.png)


## Users
`POST /login`
* Logs in User

`POST /signup`
* Creates and logs in new User

## Collections
`POST /user/:user_id/collection`
* Creates a new collection

`GET /collection/:id`
* Returns a list of Collections

`PUT /user/:user_id/collection/:collection_id`
* Updates a Collection

`DELETE /user/:user_id/collection/:collection_id`
* Deletes a Collection

## Scenes
`GET /scene/:id`
* Creates a new collection

`POST /user/:user_id/collection/:collection_id/scene`
* Creates a new collection


