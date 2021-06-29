![Schema](http://kevinbetker.com/App_Academy/soundblender/soundblender_schema.png)


## Users
`POST /login`
* Logs in User

`POST /signup`
* Creates and logs in new User



## Sounds
`POST /sound`
* Creates a new Sound

`GET /sounds`
* Returns a list of sounds

`PUT /sound/:id`
* Edits attributes on Sound

`DELETE /sound/:id`
* Removes sound from User's Library



## Categories
`POST /category`
* Creates a new Category

`GET /categories`
* Returns a list of Categories

`PUT /category/:id`
* Edits a Category

`Delete /category/:id`
* Deletes a Category



## Scenes
`POST /scene`
* Creates a new Scene

`GET /scenes`
* Returns Scene list

`PUT /scene/:id`
* Edits a scene

`Delete /scene/:id`
* Deletes a scene




## Collections
`POST /collection`
* Creates a new collection

`GET /collections`
* Returns a list of Collections

`GET /collection/:id`
* Returns a Collection

`PUT /collection/:collection_id`
* Updates a Collection

`DELETE /collection/:collection_id`
* Deletes a Collection


