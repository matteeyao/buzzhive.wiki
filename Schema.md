# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `fname`           | string    | not null,                 |
| `lname`           | string    | not null,                 |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `channels`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `description`        | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ index on `author_id`

## `direct_messages`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+ index on `author_id`

## `messages`
| column name       	| data type 	| details                        	|
|-------------------	|-----------	|--------------------------------	|
| id                	| integer   	| not null, primary key          	|
| body              	| string    	| not null                       	|
| author_id         	| integer   	| not null, indexed, foreign key 	|
| channel_id        	| integer   	| not null, indexed, foreign key 	|
| direct_message_id 	| integer   	| not null, indexed, foreign key 	|
| created_at        	| datetime  	| not null                       	|
| updated_at        	| datetime  	| not null                       	|

+ `author_id` references `users`
+ `channel_id` references `channel`
+ `direct_message_id` references `direct_message`
+ `reply_id` references `message`
+ index on `author_id`

## `reactions`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `reaction_type`   | string    | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `message_id`      | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `message_id` references `message`
+ index on `[:message_id, :user_id], unique: true`