| Path | HTTP Verb | Meaning| 
|------|-----------|--------|
| /fans/ | POST | Create a new user and insert into our users table, logs in the user |
| /fans/token/ | POST | Upon successful login create a token, saves the user token to the local storage, redirect to the home page|
| /artists/ | POST | Create a new user and insert into our users table, logs in the user |
| /artists/token/ | POST | Upon successful login create a token, saves the user token to the local storage, redirect to the home page|
| /api/fans/userId/ | GET | Get the contents of fan page |
| /api/artists/userId/ | GET | Get the contents of artist discography page |
| /api/albums/albumId | POST | Create a page for an album  |
| /api/albums/albumId/edit | PATCH | Edit a page for an album  |
| /api/albums/albumId/tracks/trackId/ | POST | add album track  |
| /api/albums/albumsId/tracks/trackId/delete | DELETE | Delete album track  |
| /api/album/albumId/delete | DELETE | Delete a page for an album  |