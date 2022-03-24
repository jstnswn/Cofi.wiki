# Database Schema

## `users`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| username  | string(35) | not null, unique |
| email  | string(256)  | not null, unique |
| hashed_password  | string | not null |
| created_at  | datetime | not null |

## `artists`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| name  | string(35) | not null |
| created_at  | datetime | not null |

## `albums`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| title  | string(35)  | not null |
| artist_id  | integer  | foreign key |
| user_id  | integer  | foreign key |
| image_url  | string  | |
| private  | boolean  | default False |
| created_at  | datetime | not null |
* `artist_id` references `artists` table
* `user_id` references `users` table

## `songs`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| title  | string(35)  | not null, default 'untitled' |
| user_id  | integer  | foreign key |
| artist_id  | integer  | not null, foreign key |
| album_id  | integer  | foreign key |
| song_url  | string  | not null |
| image_url  | string  | |
| track_number  | integer  | |
| private  | boolean  | default False |
| created_at  | datetime | not null |
* `artist_id` references `artists` table
* `user_id` references `users` table
* 'album_id' references 'albums' table

## `song_likes`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| song_id  | integer  | foreign key |
| user_from_id  | integer  | foreign key |
* `song_id` references `songs` table
* `user_from_id` references `users` table

## `album_likes`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| song_id  | integer  | foreign key |
| from_user_id  | integer  | foreign key |
* `album_id` references `albums` table
* `from_user_id` references `users` table

## `playlists`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| title  | string(35)  | not null |
| user_id  | integer  | foreign key |
| private  | boolean  | default False |
| created_at  | datetime | not null |
| image_url  | string(500)  |  |
* `user_id` references `users` table

## `playlist_songs`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| playlist_id  | integer  | foreign key |
| song_id | integer  | foreign key |
* `playlist_id` references `playlists` table
* `song_id` references `songs` table

