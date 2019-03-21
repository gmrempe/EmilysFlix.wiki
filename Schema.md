## Users

| Users           | Data Type | Details                   |
| --------------- | --------- | ------------------------- |
| id              | integer   | not null, primary key     |
| username        | string    | not null                  |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| sign_up_date    | date      | not null                  |
| admin           | boolean   | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on session_token, unique: true

## Content

| Content     | Data Type | Details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| description | text      |                       |
| rating      | string    |                       |
| user_rating | integer   | not null, default=0   |
| year        | string    |                       |
| title       | string    | not null              |
| creator     | string    |                       |
| length      | string    | not null              |
| image_url   | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## MyList

| MyList      | Data Type | Details                        |
| ----------- | --------- | ------------------------------ |
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| content_id  | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on [user_id, content_id], unique: true
* index on user_id, unique: true
* content_id references content
* user_id references user

## Continue Watching

| Continue Watching | Data Type | Details                        |
| ----------------- | --------- | ------------------------------ |
| id                | integer   | not null, primary key          |
| user_id           | integer   | not null, indexed, foreign key |
| content_id        | integer   | not null, indexed, foreign key |
| place_in_content  | string    | not null, indexed              |
| created_at        | datetime  | not null                       |
| updated_at        | datetime  | not null                       |

* index on [user_id, content_id], unique: true
* index on user_id, unique: true
* index on place_in_content
* content_id references content
* user_id references user

## Recently Watched

| Recently Watched  | Data Type | Details                        |
| ----------------- | --------- | ------------------------------ |
| id                | integer   | not null, primary key          |
| user_id           | integer   | not null, indexed, foreign key |
| content_id        | integer   | not null, indexed, foreign key |
| created_at        | datetime  | not null                       |
| updated_at        | datetime  | not null                       |

* index on [user_id, content_id], unique: true
* index on user_id, unique: true
* content_id references content
* user_id references user

## Genres

| Genres      | Data Type | Details                        |
| ----------- | --------- | ------------------------------ |
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## Content Genres

| Content Genres | Data Type | Details                        |
| -------------- | --------- | ------------------------------ |
| id             | integer   | not null, primary key          |
| genre_id       | integer   | not null, indexed, foreign key |
| content_id     | integer   | not null, indexed, foreign key |
| created_at     | datetime  | not null                       |
| updated_at     | datetime  | not null                       |

* genre_id references genres
* content_id references content
* index on genre_id, unique: true
* index on content_id, unique: true

## Likes

| Likes      | Data Type | Details                        |
| ---------- | --------- | ------------------------------ |
| id         | integer   | not null, primary key          |
| user_id    | integer   | not null, indexed, foreign key |
| content_id | integer   | not null, indexed, foreign key |
| created_at | datetime  | not null                       |
| updated_at | datetime  | not null                       |

* index on [user_id, content_id], unique: true
* index on user_id, unique: true
* content_id references content
* user_id references user

