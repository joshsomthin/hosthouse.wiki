![database schema](https://i.gyazo.com/153b350e29104376ff37de03893e363f.png)


## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `hashedPassword`  | string    | not null                  |
| `firstname`       | datetime  | not null                  |
| `lastname`        | datetime  | not null                  |
| `profilePic`      | datetime  | not null                  |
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
| `userId`          | integer   | not null, primary key     |
| `userId`          | integer   | not null, primary key     |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Spots` association
- Sequelize `hasMany` `Bookings` association
- Sequelize `hasMany` `Reviews` association
