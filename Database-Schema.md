# Postgres Database Schema

## `users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `birthday`        | date      | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many friends` 
+ `has_many servers`
+ `has_many server_memberships`
  
## `friends`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, indexed, foreign key |
| `friend_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ `friend_id` references `users`
+ index on `[:user_id, :friend_id], unique: true`
+ `belongs_to user`
  
## `servers`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | text      | not null, indexed              |
| `owner_id`        | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
| `icon`            | text      |                                |

+ `owner_id` references `users`  
+ `belongs_to owner`
+ `has_many channels`
+ `has_many members`

## `members`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `server_id`       | integer   | not null, indexed, foreign key |
| `user_id`         | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `server_id` references `servers`  
+ index on `server_id, unique: true`
+ index on `user_id, unique: true`
+ `belongs_to users`
+ `belongs_to servers`
+ `has-many roles`

## `channels`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | text      | not null, indexed              |
| `server_id`       | integer   | not null, indexed, foreign key |
| `type`            | text      | not null                       |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `server_id` references `servers`  
+ index on `name`
+ index on `server_id, unique: true`
+ `belongs_to servers`

## `messages`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `text`            | text      | not null, indexed              |
| `user_id`         | integer   | not null, indexed, foreign key |
| `messagable_id`   | integer   | not null, indexed, foreign key | 
| `messagable_type` | text      | not null, indexed, foreign key |                    
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`
+ `messagable_id` is a polymorphic association   
+ index on `text`
+ index on `user_id`
+ index on `messagable_id`
+ index on `messagable_type`
+ `belongs_to users`
+ `belongs_to messagable`

## `roles`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | text      | not null, indexed              |
| `color`           | text      | not null                       |
| `server_id`       | integer   | not null, indexed, foreign key |                
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `server_id` references `servers`  
+ index on `server_id`
+ index on `name, unique: true`
+ `belongs_to servers`
+ `has_many members_with_role`

## `member_roles`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `role_id`            | integer   | not null, indexed, foreign key |
| `member_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `role_id` references `roles`  
+ `member_id` references `members`  
+ index on `[:role_id, :member_id], unique: true`
+ `belongs_to member`
+ `belongs_to role`