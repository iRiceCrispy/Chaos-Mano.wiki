# Database Schema for mongoDB

![dbDiagram](https://i.imgur.com/dchXO8F.png)

## Users
|   column name  |  datatype |        details        |
|:--------------:|:---------:|:---------------------:|
|       id       |  objectId | not null, primary key |
|    username    |   string  |        not null       |
|      email     |   string  |        not null       |
| hashedPassword |   binary  |        not null       |
|    createdAt   | timestamp |        not null       |
|    updatedAt   | timestamp |        not null       |

## Parties
| column name |  datatype |        details        |
|:-----------:|:---------:|:---------------------:|
|      id     |  objectId | not null, primary key |
|   leaderId  |  objectId | not null, foreign key |
|     name    |   string  |        not null       |
|   members   |   array   |     array of userIds  |
|  createdAt  | timestamp |        not null       |
|  updatedAt  | timestamp |        not null       |
* leaderId references Users.id
* members references an array of Users.id

## Drops
| column name |  datatype |          details         |
|:-----------:|:---------:|:------------------------:|
|      id     |  objectId |   not null, primary key  |
|   partyId   |  objectId |   not null, foreign key  |
|   bossName  |   string  |         not null         |
|   itemName  |   string  |         not null         |
|    image    |   string  |                          |
|  salesImage |   string  |                          |
|    price    |    int    |                          |
|     sold    |  boolean  |                          |
|   members   |   array   | nested schema of Members |
|  createdAt  | timestamp |         not null         |
|  updatedAt  | timestamp |         not null         |
* partyId references Party.id

## Members
| column name |  datatype |        details        |
|:-----------:|:---------:|:---------------------:|
|      id     |  objectId | not null, primary key |
|    userId   |  objectId | not null, foreign key |
|    isPaid   |  boolean  |                       |
|  createdAt  | timestamp |        not null       |
|  updatedAt  | timestamp |        not null       |
* Nested schema of Drops.members