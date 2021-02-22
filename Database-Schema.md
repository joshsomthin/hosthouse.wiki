![database schema](https://i.gyazo.com/01bdc971b76f4b716572bec3d2ad43f0.png)


## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `hashedPassword`  | string    | not null                  |
| `firstname`       | string    | not null                  |
| `lastname`        | string    | not null                  |
| `profilePic`      | string    | not null                  |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Spots` association
- Sequelize `hasMany` `Bookings` association
- Sequelize `hasMany` `Reviews` association

## `Spots`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `userId`          | integer   | not null, foreign key     |
| `body`            | string    | not null,                 |
| `price`           | integer   | not null,                 |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Reviews` association
- Sequelize `hasOne` `Homes` association
- Sequelize `hasOne` `Locations` association
- Sequelize `hasMany` `Amenities` association





## `Reviews`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `userId`          | integer   | not null, foreign key     |
| `spotId`          | integer   | not null,                 |
| `body`            | string    | not null,                 |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Spots` association


## `Amenities`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `spotId`          | integer   | not null,                 |
| `amenity`         | string    | not null,                 |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- Sequelize `belongsTo` `Spots` association

## `Bookings`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `userId`          | integer   | not null, foreign key     |
| `spotId`          | integer   | not null,                 |
| `body`            | string    | not null,                 |
| `startDate`       | date      | not null,                 |
| `endDate  `       | date      | not null,                 |
| `price`           | integer   | not null,                 |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Spots` association

## `Locations`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `spotId`          | integer   | not null, foreign key     |
| `latitude`        | decimal   | not null,                 |
| `longitude`       | decimal   | not null,                 |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- Sequelize `belongsTo` `Spots` association

## `Images`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `spotId`          | integer   | not null, foreign key     |
| `imageUrl`        | string    | not null,                 |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- Sequelize `belongsTo` `Spots` association

## `Homes`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `spotId`          | integer   | not null, foreign key     |
| `guests`          | integer   | not null,                 |
| `rooms`           | integer   | not null,                 |
| `type`            | string    | not null,                 |
| `beds`            | integer   | not null,                 |
| `baths`           | integer   | not null,                 |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- Sequelize `belongsTo` `Spots` association

