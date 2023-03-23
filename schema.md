# Postgres Database Schema
### `users`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `email` | string | not null, unique, indexed |
| `profile_pic_src` | string |  |
| `password_digest` | string | not null |
| `session_token` | string | not null, unique, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

### `artists`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `name` | string | not null, indexed |
| `profile_pic_src` | string |  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

### `albums`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `artist_id` | integer | not null, indexed, foreign key |
| `album_cover_src` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

### `songs`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `album_id` | integer | not null, indexed, foreign key |
| `title` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

### `playlists`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `owner_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

### `playlist_tracks`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `playlist_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


