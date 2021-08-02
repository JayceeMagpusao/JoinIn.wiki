## **users**
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| first_name      | string    | not null, indexed     |
| last_name       | string    | not null, indexed     |
| email           | string    | not null, indexed     |
| company_name    | string    | not null, indexed     |
| industry_type   | string    | not null, indexed     |
| start_date      | datetime  | not null              |
| end_date        | datetime  | not null              |
| job_title       | string    | not null, indexed     |
| password_digest | string    | not null              |
| session_token   | string    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

* index on `session_token`, `email` unique: true
* index on `first_name`, `last_name`, `job_title`, `company_name`, `industry_type`

## **posts**
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| body        | string    | not null                  |
| author_id   | integer   | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

* `author_id` references users
* index on `author_id`

## **likes**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| post_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `user_id` references users
* `chirp_id` references chirps
* index on `chirp_id`, `user_id`, unique true

## **companies**
| column name   | data type | details                  |
|---------------|-----------|--------------------------|
| id            | integer   | not null, primary key    |
| company_name  | string    | not null, indexed, unique|
| size          | integer   | not null                 |
| industry_type | string    | not null                 |
| location      | string    | not null                 |
| created_at    | datetime  | not null                 |
| updated_at    | datetime  | not null                 |

* index on `company_id`, `company_name`, unique true

## **industries**
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| id            | integer   | not null, primary key     |
| industry_type | string    | not null, indexed, unique |
| created_at    | datetime  | not null                  |
| updated_at    | datetime  | not null                  |

* index on `industry_id`, `industry_type`, unique true

## **connections**
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| id             | integer   | not null, primary_key          |
| user_id        | integer   | not null, indexed, foreign_key |
| connected_user | integer   | not null, indexed, foreign_key |
| created_at     | datetime  | not null                       |
| updated_at     | datetime  | not null                       |

* index on `user_id`, `connected_user` references users

## **comments**
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| id                | integer   | not null, primary_key          |
| post_id           | integer   | not null, indexed, foreign_key |
| comment_author_id | integer   | not null, indexed, foreign_key |
| post_author_id    | integer   | not null, indexed, foreign_key |
| body              | string    | not null                       |
| created_at        | datetime  | not null                       |
| updated_at        | datetime  | not null                       |

* index on `post_id`, `comment_author_id`, `post_author_id`
* `post_id`, `post_author_id` references posts
* `comment_author_id` references users