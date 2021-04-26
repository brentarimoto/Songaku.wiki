# **Database Schema**

## `users`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| email          | string    | not null, unique      |
| userName       | string    | not null, unique      |
| hashedPassword | string    | not null, unique      |

## `songs`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| title          | string    | not null              |
| url            | string    | not null, unique      |
| album          | string    | not null              |
| userId         | integer   | not null              |
| genreId        | integer   | not null              |

## `playlists`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| userId         | integer   | not null              |
| songId         | integer   | not null,             |

## `comments`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| userId         | integer   | not null              |
| songId         | integer   | not null,             |
| comment        | integer   | not null,             |

## `likes`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| userId         | integer   | not null              |
| songId         | integer   | not null,             |

## `genres`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| name           | string    | not null              |

![Songaku_Schema](https://github.com/brentarimoto/Songaku/blob/main/wiki/Songaku_Starter_Schema.JPG)

