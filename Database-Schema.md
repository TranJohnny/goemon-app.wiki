Schema for PostgresQL using Sequelize ORM

## `Users`

| column name      | data type | details                   |
| :--------------- | :-------: | :------------------------ |
| `id`             |  integer  | not null, primary key     |
| `username`       |  string   | not null, unique          |
| `firstname`      |  string   | not null,                 |
| `lastName`       |  string   | not null,                 |
| `email`          |  string   | not null, indexed, unique |
| `hashedPassword` |  string   | not null                  |
| `createdAt`      | datetime  | not null                  |
| `updatedAt`      | datetime  | not null                  |

- `username` and `email` must be unique
- User `hasMany` `Portfolios` association
- User `hasMany` `Watchlists` association
- User `hasMany` `Transactions`

## `Portfolios`

| column name | data type | details               |
| :---------- | :-------: | :-------------------- |
| `id`        |  integer  | not null, primary key |
| `userId`    |  integer  | not null, foreign key |
| `stockId`   |  integer  | not null, foreign key |
| `shares`    |  integer  | not null              |

- An entry represents the number of the respective shares in a User's portfolio
- Portfolio `belongsTo` `Users` association
- Portfolio `belongsTo` `Stocks` association

## `Watchlists`

| column name | data type | details               |
| :---------- | :-------: | :-------------------- |
| `id`        |  integer  | not null, primary key |
| `userId`    |  integer  | not null, foreign key |
| `name `     |  string   | not null              |
| `createdAt` | datetime  | not null              |
| `updatedAt` | datetime  | not null              |

- A User can create many watchlists, which hold any number of stocks
- Portfolio `belongsTo` `Users` association
- Portfolio `belongsTo` `Stocks` association
