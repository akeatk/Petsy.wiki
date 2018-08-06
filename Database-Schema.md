**`users`**

| Column name | data type | details |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key |
`username`|string|not null, unique, indexed
| `first_name` | string |
| `last_name` | string |
| `email` | string | not null, unique, indexed |
| `password_digest` | string | not null |
`img_id`|integer|not null, foreign_key
| `about`|text|
| `session_token` | string | not null, unique, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`img_id`  references `images`

**`shops`**

| Column name | data type | details |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key |
| `name` | string | not null, unique, indexed |
| `owner_id` | integer | not null, foreign key |
`location`|string|
`img_id`|integer|not null, foreign key
`banner_id`|integer|foreign key
`about_id`|integer|foreign key
`description`|string|
`about`|text|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`owner_id` references `users`

`img_id`, `banner_id`, and `about_id`  reference `images`

**`items`**

| Column name | data type | details |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key |
| `shop_id` | integer | not null, foreign key |
| `name` | string | not null |
`price` | integer | not null
`quantity`|integer|not null
| `description` | text | not null |
`score`|integer|not null|
`num_scores`|integer|not null
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`shop_id` references `shops`

**Item_images**

| Column name | data type | details |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key |
| `item_id` | integer | not null, foreign key |
|`image_id` | integer|not null, foreign key

`item_id` references `items`

`image_id` references `images`

**`cart_items`**

| Column name | data type | details |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key |
| `item_id` | integer | not null, foreign key |
`quantity`|integer|not null
`bought`|boolean|not null
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`user_id` references `users`

`item_id` references `items`

**`reviews`**

| Column name | data type | details |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key |
| `item_id` | integer | not null, foreign key |
| `body` | text | not null |
`score`|integer|not null
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`user_id` references `users`

`item_id` references `items`

index on `[:item_id, :user_id], unique: true`

**`images`**

| Column name | data type | details |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key |
| `url` | string | not null, unique |