https://dbdiagram.io/d/PETSY-652070cdffbf5169f03406e3

## `Users`

| column name     | data type | details                     |
|-----------------|-----------|-----------------------------|
| id              | integer   | not null, primary key       |
| firstName       | string    | not null                    |
| lastName        | string    | not null                    |
| email           | string    | not null, unique            |
| hashedPassword  | string    | not null                    |
| dateCreated     | datetime  | not null                    |
| dateUpdated     | datetime  | not null                    |

## `Products`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| userId        | integer   | not null, foreign key |
| productName   | string    | not null              |
| description   | string    | not null              |
| price         | float     | not null              |
| imgUrl        | string    | not null              |
| isFavorite    | boolean   | default: false        |
| dateCreated   | datetime  | not null              |
| dateUpdated   | datetime  | not null              |

* `userId` references `Users` table

## `Reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| userId        | integer   | not null, foreign key |
| productId     | integer   | not null, foreign key |
| description   | string    | not null              |
| rating        | integer   | default: null         |
| dateCreated   | datetime  | not null              |
| dateUpdated   | datetime  | not null              |

* `userId` references `Users` table
* `productId` references `Products` table

## `Carts`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| cartItems   | integer   | not null, foreign key |
| userID      | integer   | not null, foreign key |
| status      | string    | not null              |

* `cartItems` references `CartItems` table
* `userID` references `Users` table

## `CartItems`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| cartId      | integer   | foreign key           |
| productId   | integer   | not null, foreign key |
| quantity    | integer   | default: 1            |
| price       | float     | not null              |

* `cartId` references `Carts` table
* `productId` references `Products` table

## `Orders`

| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| id               | integer   | not null, primary key     |
| userId           | integer   | not null, foreign key     |
| cartId           | integer   | not null, foreign key     |
| orderDate        | datetime  | not null, default         |
| totalPrice       | float     | default: 0                |
| shippingAddress  | string    | not null                  |
| billingAddress   | string    | not null                  |
| paymentMethod    | string    | not null                  |
| orderStatus      | string    | default: "pending"        |

* `userId` references `Users` table
* `cartId` references `Carts` table
