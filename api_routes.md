# API Routes
This web app uses the following API routes to dynamically update the page to create a 
uninterrupted page flow feel with interactive user interface for specific features.
***
### Home
- A logged in user can view a list of featured content.
  - Routes: 
     - GET /api/
---
### Playlists
- A logged in user can get all the playlists they created and playlists they follow
  - Routes: 
    - POST /api/playlists
    - GET /api/playlists

### Individual Playlists
- A logged in user can view, edit, and delete playlists
  - Routes: 
    - POST /api/playlists/:id
    - PATCH /api/playlists/:id
    - DELETE /api/playlists/:id

### Create Playlists
- A logged in user can click a button to create a playlist
  - Routes: 
    - POST /api/playlists/create

### Follows Playlists
- A logged in user can follow playlists, get the playlists they follow, and unfollow playlists
  - Routes: 
     - POST /api/playlist/follow/:id
     - GET /api/playlist/follow/:id
     - DELETE /api/playlist/follow/:id
---

### Follows Users
- A logged in user can follow users, get information about followed users, unfollow users, and get the number of users following them.
  - Routes: 
     - POST /api/user/follow/:id
     - GET /api/user/follow/:id
     - DELETE /api/user/follow/:id
---

### Search
- A logged in user can search for songs.
  - Routes: 
     - POST api/search 
     - PUT api/search
     - DELETE api/search
---
