# User-facing Routes
---
## `/login`
### Log-in Page
This page displays a log in form
 - `GET /login`
 - `POST /login`

## `/signup`
### Sign Up Page
Will display a signup form.
 - `GET /signup`
 - `POST /signup`

## `/`
### Homepage
This page displays featured playlists
 - `GET /`

## `/playlists`
### Playlists Page
This page displays user's playlist
 - `GET /playlist` 
 - `POST /playlist`

## `/playlist/:id`
### View and edit specific playlist
This page displays specific playlist
 - `GET /playlist/:id`
 - `POST /playlist/:id`
 - `DELETE /playlist:id`

## `/search`
### Search for songs and playlists
This page shows us a search bar
 - `GET /search`
 - `POST /search/:name`

## `/liked-playlists`
### View and edit page content
This page displays saved playlists
 - `GET /liked-playlists`
 - `DELETE /liked-playlists/:id`

## `/user/:id`
### View and edit user page
This page displays user page
 - `GET /user/:id`
 - `PATCH /user/:id`

