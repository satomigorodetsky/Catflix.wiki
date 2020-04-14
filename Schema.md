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

Associations 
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

Associations 
* belongs to a user 
* has one list

## ```Lists``` 

|  column name  |   data type   |        details        |
| ------- | --------- | ------- |
|  id           |    integer    | not null, primary key |
|  profile_id | string  | not null, indexed, foreign key |
|  created_at  | datetime  | not null |
|  updated_at  | datetime  | not null |

Associations 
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

 Associations 
* belongs to a video 
* belongs to a list

## ```Videos``` 
|  column name  |   data type   |        details        |
| ------- | --------- | ------- |
|  id           |    integer    | not null, primary key |
|  video_type  | string  | not null, indexed |
|  title  | string  | not null, indexed, unique |
|  genre  | string | not null, indexed |
|  description  | text | not null |
|  duration  | integer  | not null |
|  year  | integer  | not null |
|  views | integer  | not null |
|  created_at  | datetime  | not null |
|  updated_at  | datetime  | not null |

 Associations 
* a video has many views 
* has many genres 

## ```Genres```
|  column name  |   data type   |        details        |
| ------- | --------- | ------- |
|  id           |    integer    | not null, primary key |
|  name  | string  | not null, indexed |
|  created_at  | datetime  | not null |
|  updated_at  | datetime  | not null |

Associations 
* has many videos

## ```Video_Genres (JOIN TABLE)```
|  column name  |   data type   |        details        |
| ------- | --------- | ------- |
|  id           |    integer    | not null, primary key |
|  video_id | integer  | not null, indexed |
|  genre_id | integer  | not null, indexed |
|  created_at  | datetime  | not null |
|  updated_at  | datetime  | not null |

Associations 
* belongs to video
* belongs to genre  
