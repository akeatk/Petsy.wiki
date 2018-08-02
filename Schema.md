**Users**

| Column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| username/name | string | not null, unique, indexed |
| email | string | not null, unique, indexed |
| password digest | string | not null |
image url | string | not null
| session token | string | not null, unique, indexed |
| created at | datetime | not null |
| updated at | datetime | not null |

**Products**

| Column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| seller id | integer | not null, foreign key |
| name | string | not null |
price | integer | not null
available|integer|not null
| description | text | not null |
| created at | datetime | not null |
| updated at | datetime | not null |

Seller_id references users

**Product Images**

| Column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| product id | integer | not null, foreign key |
|image url | string | not null, indexed, unique |
| created at | datetime | not null |
| updated at | datetime | not null |

product_id references products

**Shopping Cart**

| Column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| user id | integer | not null, foreign key |
| product id | integer | not null, foreign key |
quantity|integer|not null
| created at | datetime | not null |
| updated at | datetime | not null |

user_id references users

product_id references products

index on [:user_id , :product_id], unique: true


**Reviews**

| Column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| author id | integer | not null, foreign key |
| product id | integer | not null, foreign key |
| body | text | not null |
| created at | datetime | not null |
| updated at | datetime | not null |

author_id references users

product_id references products

index on [:author_id , :product_id], unique: true

Extra:------

**Favorites**

| Column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| user id | integer | not null, foreign key |
| product id | integer | not null, foreign key |
| created at | datetime | not null |
| updated at | datetime | not null |

index on [:user_id, :product_id], unique