# Database Schema

## `Users`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| username  | string(30) | not null, unique |
| email  | string(256)  | not null, unique |
| hashed_password  | string | not null |
| created_at  | datetime | not null |
| updated_at  | datetime | not null |

## `Artists`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| name  | string | not null |
| created_at  | datetime | not null |
| updated_at  | datetime | not null |

## `Albums`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| title  | string(50)  | not null |
| artist_id  | integer  | foreign key |
| user_id  | integer  | foreign key |
| image_url  | string  | |
| like_count  | integer  | foreign key, not null, default 0 |
| created_at  | datetime | not null |
| updated_at  | datetime | not null |
* `artist_id` references `Artists` table
* `user_id` references `Users` table

## `Songs`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| title  | string(50)  | not null, default 'untitled' |
| user_id  | integer  | foreign key |
| artist_id  | integer  | not null, foreign key |
| album_id  | integer  | foreign key |
| song_url  | string  | not null |
| image_url  | string  | |
| like_count  | integer  | default 0 |
| track_number  | integer  | |
| user_id  | integer  | foreign key, not null |
| created_at  | datetime | not null |
| updated_at  | datetime | not null |
* `artistId` references `Artists` table
* `userId` references `Users` table
* 'albumId' references 'Albums' table

