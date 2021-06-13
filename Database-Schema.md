# Users
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | int          | not null, primary key |
| username       | varchar      | not null, unique      |
| email          | varchar      | not null, unique      |
| hashedPassword | varchar      | not null              |


# Songs
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | int          | not null, primary key |
| songName       | string      | not null, unique      |
| artistId         | int      | not null, unique, foreign key      |
| lyrics | text      | not null              |
| albumArtUrl | string      | not null              |


# Translations
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | int          | not null, primary key |
| translation       | string      | not null, unique      |
| startIndex         | int      | not null, unique      |
| stopIndex | int      | not null              |
| userId | int      | not null, foreign key           |
| songId | int      | not null, foreign key          |


# Artists
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | int          | not null, primary key |
| name       | string      | not null, unique      |
| imageUrl         | string      | not null, unique      |
