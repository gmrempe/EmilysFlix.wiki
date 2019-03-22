## Users

| Users           | Data Type | Details                   |
| --------------- | --------- | ------------------------- |
| id              | integer   | not null, primary key     |
| phone_number    | integer   |                           |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on email, unique: true
* index on session_token, unique: true

## Videos

| Videos      | Data Type | Details                  |
| ----------- | --------- | ------------------------ |
| id          | integer   | not null, primary key    |
| video_url   | string    | not null, indexed unique |
| description | text      |                          |
| rating      | string    |                          |
| year        | integer   |                          |
| title       | string    | not null                 |
| creator     | string    |                          |
| duration    | string    | not null                 |
| image_url   | string    | not null                 |
| created_at  | datetime  | not null                 |
| updated_at  | datetime  | not null                 |

* index on video_url, unique: true

## MyList

| MyList          | Data Type | Details                        |
| --------------- | --------- | ------------------------------ |
| id              | integer   | not null, primary key          |
| user_id         | integer   | not null, indexed, foreign key |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

* index on user_id, unique: true
* user_id references Users

## Video MyList

| Video MyList | Data Type | Details                        |
| ------------ | --------- | ------------------------------ |
| id           | integer   | not null, primary key          |
| video_id     | integer   | not null, indexed, foreign key |
| mylist_id    | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* index on video_id, unique: true
* index on mylist_id
* video_id references Videos
* mylist_id references MyList

## Genres

| Genres      | Data Type | Details                        |
| ----------- | --------- | ------------------------------ |
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## Video Genres

| Video Genres   | Data Type | Details                        |
| -------------- | --------- | ------------------------------ |
| id             | integer   | not null, primary key          |
| genre_id       | integer   | not null, indexed, foreign key |
| video_id       | integer   | not null, indexed, foreign key |
| created_at     | datetime  | not null                       |
| updated_at     | datetime  | not null                       |

* genre_id references Genres
* video_id references Videos
* index on genre_id, unique: true
* index on video_id, unique: true

## Likes

| Likes      | Data Type | Details                        |
| ---------- | --------- | ------------------------------ |
| id         | integer   | not null, primary key          |
| user_id    | integer   | not null, indexed, foreign key |
| video_id   | integer   | not null, indexed, foreign key |
| created_at | datetime  | not null                       |
| updated_at | datetime  | not null                       |

* index on [user_id, video_id], unique: true
* index on user_id, unique: true
* video_id references Videos
* user_id references Users

