**Users**

| Column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| username/name | string | not null, unique, indexed |
| email | string | not null, unique, indexed |
| password digest | string | not null |
image_url | string | not null
| session_token | string | not null, unique, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

**Products**

| Column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| seller_id | integer | not null, foreign key |
| name | string | not null |
price | integer | not null
available|integer|not null, integer >= 0
| description | text | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

seller_id references users

**Product_Images**

| Column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| product_id | integer | not null, foreign key |
|image_url | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

product_id references products

**Cart_Items**

| Column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| user id | integer | not null, foreign key |
| product id | integer | not null, foreign key |
quantity|integer|not null, integer >= 0
| created_at | datetime | not null |
| updated_at | datetime | not null |

user_id references users

product_id references products

index on [:user_id , :product_id], unique: true


**Reviews**

| Column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| author_id | integer | not null, foreign key |
| product_id | integer | not null, foreign key |
| body | text | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

author_id references users

product_id references products

index on [:author_id , :product_id], unique: true

Extra:------

**Categories**

| Column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
name|string|not null, unique
| created_at | datetime | not null |
| updated_at | datetime | not null |

**Category_Link**

| Column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| category_id | integer | not null, foreign key |
| product_id | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

index on [:category_id, :product_id], unique

**Favorites**

| Column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| product_id | integer | not null, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

index on [:user_id, :product_id], unique