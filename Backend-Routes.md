# HTML 

* GET / StaticPagesController#root

# API Endpoints

## ```users```

* POST /api/users : sign up

## ```videos```
* GET /api/videos (index page)
* GET /api/videos/:id (get specific video)

## ```session```
* POST /api/session (login)
* DELETE /api/session (logout)

## ```genres```
* GET /api/genres (get all genres)
* GET /api/genres/:id (get specific genres videos)

## ```list_videos```
* POST /api/users/list_videos (add a video to a list)
* DELETE /api/users/list_videos (remove a video from a list)

## ```profiles```
* GET /api/users/:user_id/profiles (get profile page for a specific user)
* GET /api/users/:user_id/profiles/:id (get a profile page for a specific user)
* POST /api/users/:user_id/profiles/ (create a new profile only when logged in)
* PATCH /api/profiles/:id (update a profile when logged in)
* DELETE /api/profiles/:id (delete a profile when logged in)