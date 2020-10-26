| Path | HTTP Verb | Meaning| 
|------|-----------|--------|
| /api/users/ | POST | Create a new user and insert into our users table, logs in the user |
| /api/users/token/ | POST | Upon successful login create a token, saves the user token to the local storage, redirect to the home page|
| /api/fans/:userId/ | GET | Get the contents of fan page |
| /api/fans/:userId/artists | GET | Get artists fan is following |
| /api/artists/:userId/ | GET | Get the contents of artist discography page |
| /api/albums | GET | Get ALL albums |
| /api/albums/:albumId | GET | Get contents album page |
| /api/albums/:albumId | POST | Create a page for an album  |
| /api/albums/:albumId | PATCH | Edit a page for an album  |
| /api/albums/:albumId/tracks/ | GET | Get ALL album track  |
| /api/albums/:albumId/tracks/:trackId | GET | Get album track  |
| /api/albums/:albumId/tracks/:trackId | POST | add album track  |
| /api/albums/:albumsId/tracks/trackId/delete | DELETE | Delete album track  |
| /api/album/:albumId | DELETE | Delete album page and content |
| /api/search | GET | GET song/artist list based on search query |