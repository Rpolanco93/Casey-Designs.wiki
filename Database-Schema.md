![image](https://github.com/user-attachments/assets/34435e9e-8d90-4c95-b9c1-359480447c04)

## `Users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, primary key     |
| first_name        | string    | not null                  |
| last_name         | string    | not null                  |
| username          | string    | not null, unique          |
| email             | string    | not null, unique          |
| type              | string    | not null                  |
| hashed_password   | string    | not null                  |
| created_at        | timestampz| not null                  |
| updated_at        | timestampz| not null                  |

* `Users` has many `Products` associations
* `Users` has many `ShoppingCartItems` associations
* `Users` has many `Favorites` associations
* `Users` has many `Reviews` associations
* `Users` has many `PastOrders` associations

