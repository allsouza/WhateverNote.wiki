# Schema

***

### Users

|      column     | data type |    restrictions    | index |
|-----------------|-----------|--------------------|-------|
| id              | integer   | primary key        |   Y   |
| email           | string    | null:false, unique |   Y   |
| session_token   | string    | null:false, unique |   Y   |
| password_digest | string    | null: false        |   Y   |
| first_name      | string    | null: false        |   Y   |
| last_name       | string    | null: false        |   N   |
| user_icon       | string    |                    |   N   |
| timestamps      |           | null:false         |   N   |


***

### Notes

| column      | data type | restrictions | index |
|-------------|-----------|--------------|-------|
| id          | integer   | primary key  |   Y   |
| author_id   | integer   | null: false  |   Y   |
| notebook_id | integer   | null: false  |   Y   |
| title       | string    | null: false  |   Y   |
| body        | text      |              |   N   |
| timestamps  |           | null: false  |   N   |


***

### Notebooks

| column     | data type | restrictions | index |
|------------|-----------|--------------|-------|
| id         | integer   | primary key  |   Y   |
| author_id  | integer   | null: false  |   Y   |
| name       | string    | null: false  |   Y   |
| timestamps |           | null: false  |   N   |


***

### Tags

| column     | data type | restrictions | index |
|------------|-----------|--------------|-------|
| id         | integer   | primary key  |   Y   |
| author_id  | integer   | null: false  |   Y   |
| name       | string    | null: false  |   Y   |
| timestamps |           | null: false  |   N   |


***

### Tags Notes join table

| column     | data type | restrictions | index |
|------------|-----------|--------------|-------|
| id         | integer   | primary key  |   Y   |
| tag_id     | integer   | null: false  |   Y   |
| note_id    | integer   | null: false  |   Y   |
| timestamps |           | null: false  |   N   |

_Uniqueness constraint for tag-note_
