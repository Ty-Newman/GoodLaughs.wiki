Schema for PostgresQL using Sequelize ORM

## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `hashedPassword`  | string    | not null                  |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Chirps` association
- Sequelize `hasMany` `Likes` association
- Sequelize `belongsToMany` `Chirps` through `Likes` as `LikedChirps` association
  
## `Laughs`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | string    | not null                       |
| `authorId`           | integer   | not null, indexed, foreign key |
| `createdAt`          | datetime  | not null                       |
| `updatedAt`          | datetime  | not null                       |

- `authorId` references `Users` table
- index on `authorId`
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Likes` association
- Sequelize `belongsToMany` `Users` through `Likes` as `LikedUsers` association
  
## `Bows`(boolean) `Likes` (integer)

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `userId`          | integer   | not null, indexed, foreign key |
| `laughId`         | integer   | not null, indexed, foreign key |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `userId` references `Users` table
- `laughId` references `Laughs` table
- unique index on `[laughId, userId]`
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Laughs` association

> unique index on `[laughId, userId]` will only not allow a chirp to be liked by
the same user more than once.

> We don't need a separate index for `laughId` or `userId` because the index
on `[laughId, userId]` adds it for us.

> ##TODO : create a table for "LaughBox"
> ##TODO : create a table for "Reviews"
