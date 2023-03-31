# Postgres Database Schema
### `users`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `name` | string | not null, indexed |
| `email` | string | not null, unique, indexed |
| `password_digest` | string | not null |
| `session_token` | string | not null, unique, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `has_many` playlists
- indexed at `email`, `session_token`, and `name`


### `artists`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `name` | string | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `has_many` albums
- indexed at `name`

### `albums`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `name` | string | not null, indexed |
| `artist_id` | bigint | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `has_many` songs
- `belongs_to` artist
- indexed at `artist_id` and `name`

### `songs`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `album_id` | bigint | not null, indexed, foreign key |
| `title` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `belongs_to` album
- indexed at `album_id`

 
### `playlists`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `name` | string | not null, indexed |
| `owner_id` | bigint | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `belongs_to` user
- indexed at `owner_id` and `name`

### `playlist_tracks`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `playlist_id` | bigint | not null, indexed, foreign key |
| `song_id` | bigint | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `belongs_to` playlist
- indexed at `playlist_id` and `song_id`


