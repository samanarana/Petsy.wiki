https://dbdiagram.io/d/PETSY-652070cdffbf5169f03406e3

## `Users`

| column name     | data type | details                     |
|-----------------|-----------|-----------------------------|
| id              | integer   | not null, primary key       |
| username        | string    | not null, unique            |
| firstName       | string    | not null                    |
| lastName        | string    | not null                    |
| email           | string    | not null, unique            |
| hashedPassword  | string    | not null                    |

## `Products`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| userId        | integer   | not null, foreign key |
| productName   | string    | not null              |
| description   | string    | not null              |
| price         | float     | not null              |
| imgUrl        | string    | not null              |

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

* `userId` references `Users` table
* `productId` references `Products` table

## `CartItems`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| productId   | integer   | not null, foreign key |
| quantity    | integer   | default: 1            |
| price       | float     | not null              |

* `userId` references `Users` table
* `productId` references `Products` table

## `Favorites`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| productId   | integer   | not null, foreign key |

* `userId` references `Users` table
* `productId` references `Products` table

## `Orders`

| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| id               | integer   | not null, primary key     |
| userId           | integer   | not null, foreign key     |
| orderDate        | datetime  | not null, default         |
| totalPrice       | float     | default: 0                |
| shippingAddress  | string    | not null                  |
| billingAddress   | string    | not null                  |
| paymentMethod    | string    | not null                  |
| orderStatus      | string    | default: "pending"        |

* `userId` references `Users` table

## `OrderItems`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| orderId     | integer   | not null, foreign key |
| productId   | integer   | not null, foreign key |

* `orderId` references `Orders` table
* `productId` references `Products` table

