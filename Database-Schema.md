## Users Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | int | not null, primary key |
| username | string | not null, unique |
| email | string | not null, unique |
| hashedPassword | string | not null|

## Spots Table

| column name | data type | details |
| ----------- | --------- | ------- |
| id | int | not null, primary key |
| userId | int | not null, foreign key |
| city | string | not null |
| state | string | not null|
| country | string | not null|
|title | string | not null |
|details | string | not null |
|aboutThisPace | text | not null |
| name | string | not null|
| price | string | not null|

`userId` references the `Users` table.

## Reviews

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| review |string| not null|
| userId |int| not null, foreign key |
| spotId | int | not null, foreign key |

`userId` references the `Users` table, `spotId` references the `Spots` table.

## Images

| column name | data type | details |
| ----------- | --------- | ------- |
| id | int | not null, primary key |
| url | string | not null |
| spotId | int | not null, foreign key |

`spotId` references the `Spots` table. 

