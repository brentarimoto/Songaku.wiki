# **Database Schema**

## `users`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| email          | string    | not null, unique      |
| userName       | string    | not null, unique      |
| hashedPassword | string    | not null, unique      |
| firstName      | string    |                       |
| lastName       | string    |                       |

## `music`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| title          | string    | not null              |
| length         | decimal   | not null              |
| url            | string    | not null, unique      |
| genreId        | integer   | not null              |

## `owner`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| userId         | integer   | not null              |
| musicId        | integer   | not null              |
| album          | string    | not null              |

## `playlist`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| userId         | integer   | not null              |
| musicId        | integer   | not null,             |

## `comment`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| userId         | integer   | not null              |
| musicId        | integer   | not null,             |

## `like`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| userId         | integer   | not null              |
| musicId        | integer   | not null,             |

## `genre`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| name           | string    | not null              |

![Songaku_Schema](https://github.com/brentarimoto/Songaku/blob/main/wiki/Songaku_Starter_Schema.JPG)

