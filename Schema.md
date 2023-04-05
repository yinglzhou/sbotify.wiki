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

- indexed on `name`
- indexed on `email` and `session_token`, `unique: true`
- `has_many` playlists


### `artists`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `name` | string | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


- indexed on `name`
- `has_many` albums

### `albums`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `name` | string | not null, indexed |
| `artist_id` | bigint | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `artist_id` references `artists`
- `has_many` songs
- `belongs_to` artist
- indexed on `artist_id` and `name`

### `songs`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `duration` | string | not null |
| `title` | string | not null |
| `album_id` | bigint | not null, indexed, foreign key |
| `artist_id` | bigint | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `album_id` references `albums`
- `artist_id` references `artists`
- `belongs_to` album
- indexed on `album_id`

 
### `playlists`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `name` | string | not null, indexed |
| `owner_id` | bigint | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `owner_id` references `users`
- `belongs_to` user
- indexed on `owner_id` and `name`

### `playlist_tracks`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `playlist_id` | bigint | not null, indexed, foreign key |
| `song_id` | bigint | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `song_id` references `songs`
- `playlist_id` references `playlists`
- indexed on `playlist_id` and `song_id`
- `belongs_to` playlist


