# **Database Schema**

## `users`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| email          | string    | not null, unique      |
| userName       | string    | not null, unique      |
| hashedPassword | string    | not null, unique      |
| firstName      | string    | not null              |
| lastName       | string    | not null              |

## `music`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| title          | string    | not null              |
| length         | decimal   | not null, unique      |
| url            | string    | not null, unique      |
| genreId        | integer   | not null              |

## `owner`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| userId         | integer   | not null              |
| musicId        | integer   | not null, unique      |
| album          | string    | not null, unique      |

## `playlist`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| userId         | integer   | not null              |
| musicId        | integer   | not null, unique      |

## `comment`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| userId         | integer   | not null              |
| musicId        | integer   | not null, unique      |

## `like`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| userId         | integer   | not null              |
| musicId        | integer   | not null, unique      |

## `genre`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key | 
| name           | string    | not null              |


