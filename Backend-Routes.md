# Backend Routes
## HTML
- `GET /` - `StaticPagesController#FrontendIndex`
## API Endpoints

### `users`
- `GET /api/users` - returns relevant user (filtered by `data`/`params`)
- `POST /api/users` - sign up

### `session`
- `GET /api/session` - current user
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `playlists`
- `GET /api/playlists` - returns relevant playlists (filtered by `data`/`params`) (search)
- `GET /api/playlists/:id` - returns a playlist
- `POST /api/playlists/:id` - create a playlist
- `PATCH /api/playlists/:id` - update a playlist
- `DELETE /api/playlists/:id` - delete a playlist

### `playlist_tracks`
- `POST /api/playlists_tracks` - add track to playlist
- `DELETE /api/playlists_tracks` - delete track from playlist

### `artists`
- `GET /api/artists` - returns relevant artists (filtered by `data`/`params`) (search)
- `GET /api/artists/:id` - returns an artist

### `albums`
- `GET /api/albums` - returns relevant albums (filtered by `data`/`params`) (search)
- `GET /api/albums/:id` - returns an album

### `song`
- `GET /api/songs` - returns relevant song (filtered by `data`/`params`) (search)
- `GET /api/songs/:id` - returns a song 
