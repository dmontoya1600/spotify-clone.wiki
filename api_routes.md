# API Routes
This web app uses the following API routes to dynamically update the page to create a 
uninterrupted page flow feel with interactive user interface for specific features.
***
### Home
- A logged in user can post, edit, or delete a comment on a movie entry
  - Routes: 
     - GET api/
---
### Playlists
- A logged in user can get all the playlists they created
  - Routes: 
    - POST api/playlists
    - GET api/playlists

- A logged in user can like or unlike a movie
  - Routes: 
    - POST api/playlists/:id
    - DELETE api/playlists/:id

### Follows
- A logged in user can post, edit, or delete a comment on a movie entry
  - Routes: 
     - POST /movie/:id/review 
     - PUT /movie/:id/review
     - DELETE /movie/:id/review
---
### Movie Review Likes
- A logged in user can like or unlike a movie
  - Routes: 
    - POST /movie/:id/review 
    - DELETE /movie/:id/review
---
