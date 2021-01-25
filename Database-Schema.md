Schema for PostgresQL using Sequelize ORM
[[images/Goemon_DB_Schema.png]]

## `Users`

| column name      | data type | details               |
| :--------------- | :-------: | :-------------------- |
| `id`             |  integer  | not null, primary key |
| `username`       |  string   | not null, unique      |
| `firstName`      |  string   | not null,             |
| `lastName`       |  string   | not null,             |
| `email`          |  string   | not null, unique      |
| `hashedPassword` |  string   | not null              |
| `createdAt`      | datetime  | not null              |
| `updatedAt`      | datetime  | not null              |

- `username` and `email` must be unique
- User `hasMany` `Portfolios` association
- User `hasMany` `Watchlists` association
- BONUS: User `hasMany` `Transactions`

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
- Watchlist `belongsTo` `Users` association
- Watchlist `hasMany` `Watchlist_Stocks` association

## `Watchlist_Stocks` (Join Table)

| column name | data type | details               |
| :---------- | :-------: | :-------------------- |
| `id`        |  integer  | not null, primary key |
| `userId`    |  integer  | not null, foreign key |
| `stockId`   |  integer  | not null, foreign key |

- Each entry represents a stock in a given Watchlist
- Watchlist_Stocks `belongsTo` `Watchlists` association
- Watchlist_Stocks `belongsTo` `Stocks` association

## `Stocks`

| column name | data type | details               |
| :---------- | :-------: | :-------------------- |
| `id`        |  integer  | not null, primary key |
| `ticker`    |  string   | not null, unique      |
| `about`     |   text    | not null,             |
| `ceo`       |  string   | not null,             |
| `founded`   |   date    | not null              |

- `ticker` or symbol name is unique
- Stocks `hasMany` `Watchlist_Stocks` association
- Stocks `hasMany` `Portfolios` association
- BONUS: Stocks `hasMany` `Transactions` association

## BONUS: `Transactions`

| column name       | data type | details               |
| :---------------- | :-------: | :-------------------- |
| `id`              |  integer  | not null, primary key |
| `userId`          |  integer  | not null, foreign key |
| `stockId`         |  integer  | not null, foreign key |
| `transactionDate` | datetime  | not null              |
| `sharesDiff`      |  integer  | not null              |

- Each entry represents the difference in shares for a given stock bought/sold
- Transactions `belongsTo` `Users` association
- Transactions `belongsTo` `Stocks` association
