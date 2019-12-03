### Users
| Column name | Datatype    | Details     |
| ----------- | ----------- | ----------- |
| id          | integer       |  not null, primary key |
| username   | string        |   not null, unique           |
| email       | string       |    not null, unique          |
| password_digest  |    string     |    not null,    |
| session_token   | string       | not null, unique         |
| created_at   | datetime       |     not null,        |
| updated_at   | datetime       |   not null,     |

1. username:index, unqiue: true
2. email:index, unqiue: true
3. session_token:index, unique: true

### Projects
| Column name | Datatype    | Details     |
| ----------- | ----------- | ----------- |
| id          | integer       |  not null, primary key |
| author_id   | integer       |   not null, index, foreign_key          |
| title       | string       |    not null, index    |
| name        |    string     |    not null,    |
| body        |    text     |    not null,    |
| supplies        |    text     |        |
| created_at   | datetime       |     not null,        |
| updated_at   | datetime       |   not null,     |

1. author_id refers to a user in users table
2. author_id:index
3. title: index

### Steps
| Column name | Datatype    | Details     |
| ----------- | ----------- | ----------- |
| id          | integer       |  not null, primary key |
| project_id   | integer       |   not null, index, foreign_key          |
| title       | string       |    not null,     |
| body        |    text     |    not null,    |
| created_at   | datetime       |     not null,        |
| updated_at   | datetime       |   not null,     |

1. project_id refers to a project in projects table

### Comments
| Column name | Datatype    | Details     |
| ----------- | ----------- | ----------- |
| id          | integer       |  not null, primary key |
| project_id   | integer       |   not null, index, foreign_key          |
| user_id       | integer       |    not null, index, foreign_key      |
| body        |    text     |    not null,    |
| created_at   | datetime       |     not null,        |
| updated_at   | datetime       |   not null,     |

1. project_id refers to a project in project table
2. user_id refers to a user in users table
3. (user_id, project_id):index, unique: true

