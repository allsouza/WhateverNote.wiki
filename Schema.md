# Schema

***

### Users

|      column     | data type |    restrictions    |
|-----------------|-----------|--------------------|
| id              | integer   | primary key        |
| email           | string    | null:false, unique |
| session_token   | string    | null:false, unique |
| password_digest | string    | null: false        |
| first_name      | string    | null: false        |
| last_name       | string    | null: false        |
| user_icon       | string    |                    |
| timestamps      |           | null:false         |


***

### Notes

| column     | data type | restrictions |
|------------|-----------|--------------|
| id         | integer   | primary key  |
| author_id  | integer   | null: false  |
| title      | string    | null: false  |
| body       | text      |              |
| timestamps |           | null: false  |


***

### Notebooks

| column     | data type | restrictions |
|------------|-----------|--------------|
| id         | integer   | primary key  |
| author_id  | integer   | null: false  |
| name       | string    | null: false  |
| timestamps |           | null: false  |


***

### Notebook Users join table

| column      | data type | restrictions |
|-------------|-----------|--------------|
| id          | integer   | primary key  |
| notebook_id | integer   | null: false  |
| note_id     | integer   | null: false  |
| timestamps  |           | null: false  |

_Uniqueness constraint for note-notebook_


***

### Tags

| column     | data type | restrictions |
|------------|-----------|--------------|
| id         | integer   | primary key  |
| author_id  | integer   | null: false  |
| name       | string    | null: false  |
| timestamps |           | null: false  |


***

### Tags Notes join table

| column     | data type | restrictions |
|------------|-----------|--------------|
| id         | integer   | primary key  |
| tag_id     | integer   | null: false  |
| note_id    | integer   | null: false  |
| timestamps |           | null: false  |

_Uniqueness constraint for tag-note_


***

Index on all foreign keys