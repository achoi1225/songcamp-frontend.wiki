| Path | HTTP Verb | Meaning| 
|------|-----------|--------|
| /users/ | POST | Create a new user and insert into our users table, logs in the user |
| /users/token/ | POST | Upon successful login create a token, saves the user token to the local storage, redirect to the home page, handle errors gracefully |
| /api/users/userId/ | GET | Get the contents of artist discography page |
| /api/track/trackId | POST | Create a page for a single  |
| /api/album/albumId | POST | Create a page for an album  |
| /api/track/trackId/edit | PATCH | Edit a page for a single  |
| /api/album/albumId/edit | PATCH | Edit a page for an album  |
| /api/track/trackId/delete | DELETE | Delete a page for a single  |
| /api/album/albumId/delete | DELETE | Delete a page for an album  |