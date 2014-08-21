##### Se connecter/déconnecter
POST /login
GET /logout
- **[<code>GET</code> /login](https://github.com/wfortin/UBeat/wiki/)**
##### Enregistrer un nouvel utilisateur
GET /signup'
POST /signup'

##### Token info
GET /tokenInfo

##### Recherche
GET /search
GET /search/album
GET /search/artist
GET /search/track

##### Utilisateurs
GET /users
GET /users/:id
GET /search/users

##### Album
GET /album/:id
GET /album/:id/tracks

##### Artiste
GET /artist/:id

##### Listes de lectures
GET /playlists
POST /playlists
POST /playlists/:id/tracks
DELETE  /playlists/:playlistId/tracks/:trackId
GET /playlists/:id
PUT   /playlists/:id