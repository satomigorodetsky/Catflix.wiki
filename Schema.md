# Database Schema

## ```Users```
|  column name  |   data type   |        details        |
| ------- | --------- | ------- |
|  id           |    integer    | not null, primary key |
|  email  | string  | not null, indexed, unique |
|  password_digest  | string  | not null, indexed, unique |
|  session_token  | string  | not null, indexed, unique |
|  created_at  | datetime  | not null |
|  updated_at  | datetime  | not null |

1. Indexed
* on email, unique: true
* on session_token, unique: true 
2. Associations 
* has many profiles 

## ```Profiles``` 

|  column name  |   data type   |        details        |
| ------- | --------- | ------- |
|  id           |    integer    | not null, primary key |
|  name  | string  | not null, indexed, unique |
|  image_url  | string  | not null, indexed, unique |
|  user_id  | string  | not null, indexed, foreign key |
|  created_at  | datetime  | not null |
|  updated_at  | datetime  | not null |

1. Indexed
* on user_id, foreign key
2. Associations 
* belongs to a user 
* has one list

## ```Lists``` 

|  column name  |   data type   |        details        |
| ------- | --------- | ------- |
|  id           |    integer    | not null, primary key |
|  profile_id | string  | not null, indexed, foreign key |
|  created_at  | datetime  | not null |
|  updated_at  | datetime  | not null |
1. Indexed
* on profile_id, foreign key
2. Associations 
* belongs to a profile 
* has many list items

## ```List_Items```
|  column name  |   data type   |        details        |
| ------- | --------- | ------- |
|  id           |    integer    | not null, primary key |
|  list_id  | integer  | not null, indexed, unique |
|  video_id | integer  | not null, indexed, unique |
|  created_at  | datetime  | not null |
|  updated_at  | datetime  | not null |
1. Indexed 
* on list_id, foreign key
* on video_id, (foreign key
2. Associations 
* belongs to a video 
* belongs to a list

## ```Videos``` 
|  column name  |   data type   |        details        |
| ------- | --------- | ------- |
|  id           |    integer    | not null, primary key |
|  genre_id  | integer  | not null, indexed |
|  title  | string  | not null, indexed, unique |
|  description  | text | not null |
|  video_url  | string  | not null, unique |
|  duration  | integer  | not null |
|  year  | integer  | not null |
|  views | integer  | not null |
|  created_at  | datetime  | not null |
|  updated_at  | datetime  | not null |
1. Indexed 
* on title, unique: true
* on video_url, unique: true 
* on genre_id, foreign_key
2. Associations 
* a video has many views 
* has many genres  

## ```Genres```
|  column name  |   data type   |        details        |
| ------- | --------- | ------- |
|  id           |    integer    | not null, primary key |
|  name  | string  | not null |
|  created_at  | datetime  | not null |
|  updated_at  | datetime  | not null |
1. Indexed
* N/A
2. Associations 
* has many videos

## ```Video_Genres (JOIN TABLE)```
|  column name  |   data type   |        details        |
| ------- | --------- | ------- |
|  id           |    integer    | not null, primary key |
|  video_id | integer  | not null, indexed |
|  genre_id | integer  | not null, indexed |
|  created_at  | datetime  | not null |
|  updated_at  | datetime  | not null |
1. Indexed
* on video_id, foreign key 
* on genre_id, foreign key 
2. Associations 
* belongs to video
* belongs to genre  
