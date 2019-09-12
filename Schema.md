# Tables
Database: PostgreSQL

TV series and Movies are split into two different sets of tables.

## `users`
| Column Name | Data Type | Details |
|:-----------|:-----------:|:-----------:|
| `id` | integer | not null, primary key |
| `email` | string | not null |
| `first_name` | string | not null |
| `middle_initial` | string | not null |
| `last_name` | string | not null |
| `age` | integer | not null |
| `gender` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null |
| `created_at` | timestamp | not null |
| `updated_at` | timestamp | not null |

##### Other Details
- Index on `email, unique: true`
- Index on `session_token, unique: true`

## `episodes`
| Column Name | Data Type | Details |
|:-----------|:-----------:|:-----------:|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `description` | text | not null |
| `length` | integer | not null |
| `season_number` | integer | not null |
| `episode_number` | integer | not null |
| `series_id` | integer | not null, foreign key |
| `created_at` | timestamp | not null |
| `updated_at` | timestamp | not null |

##### Other Details
- `length` is in seconds.
- Index on `name` for search feature
- Index on `series_id`
- `series_id` references `series`

## `series`
| Column Name | Data Type | Details |
|:-----------|:-----------:|:-----------:|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `description` | text | not null |
| `content_rating` | string | not null |
| `network_id` | integer | not null, foreign key |
| `year` | integer | not null |
| `created_at` | timestamp | not null |
| `updated_at` | timestamp | not null |

##### Other Details
- `network_id` references `networks`
- Index on `network_id`
- Index on `title` for searching

## `network`
| Column Name | Data Type | Details |
|:-----------|:-----------:|:-----------:|
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `created_at` | timestamp | not null |
| `updated_at` | timestamp | not null |

##### Other Details
- Index on `name` for searching

## `movies`
| Column Name | Data Type | Details |
|:-----------|:-----------:|:-----------:|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `description` | text | not null |
| `content_rating` | string | not null |
| `year` | integer | not null |
| `created_at` | timestamp | not null |
| `updated_at` | timestamp | not null |

##### Other Details
- Index on `title` for searching

## `trailers`
| Column Name | Data Type | Details |
|:-----------|:-----------:|:-----------:|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `movie_id` | integer | not null, foreign key |
| `created_at` | timestamp | not null |
| `updated_at` | timestamp | not null |

##### Other Details
- `movie_id` references `movies`
- Index on `movie_id`
- Index on `title` for searching

## `extras`
| Column Name | Data Type | Details |
|:-----------|:-----------:|:-----------:|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `description` | text | not null |
| `extrable_id` | integer | not null, foreign key |
| `extrable_type` | string | not null, foreign key |
| `created_at` | timestamp | not null |
| `updated_at` | timestamp | not null |

##### Other Details
- `extrable` is a polymorphic association connecting both the `movies` and `series` tables.
- Index on `[:extrable_id, :extrable_type]`
- Index on `title` for searching

## `genres`
| Column Name | Data Type | Details |
|:-----------|:-----------:|:-----------:|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `description` | integer | not null, foreign key |
| `created_at` | timestamp | not null |
| `updated_at` | timestamp | not null |
##### Other Details
- Index on `title`

## `genre_joins`
| Column Name | Data Type | Details |
|:-----------|:-----------:|:-----------:|
| `id` | integer | not null, primary key |
| `genre_id` | integer | not null, , foreign key |
| `watchable_id` | integer | not null, foreign key |
| `watchable_type` | string | not null, foreign key |
| `created_at` | timestamp | not null |
| `updated_at` | timestamp | not null |
#### Other Details
- Index on `genre_id`
- `watchable` is a polymorphic association connecting the `series` and `movies` tables.


## `watchlists`
| Column Name | Data Type | Details |
|:-----------|:-----------:|:-----------:|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key |
| `title` | string | not null |
| `created_at` | timestamp | not null |
| `updated_at` | timestamp | not null |
##### Other Details
- Index on `user_id`
- Index on `[:title, :user_id], unique: true`

## `watchlist_videos`
| Column Name | Data Type | Details |
|:-----------|:-----------:|:-----------:|
| `id` | integer | not null, primary key |
| `watchlist_id` | integer | not null, , foreign key |
| `watchable_id` | integer | not null, foreign key |
| `watchable_type` | string | not null, foreign key |
| `created_at` | timestamp | not null |
| `updated_at` | timestamp | not null |

##### Other Details
- Index on `watchlist_id`
- Index on `[:listable_id, :listable_type]`
- `watchable` is a polymorphic association connecting the `series` and `movies` tables





