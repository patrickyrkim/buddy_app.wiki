`users`
---
| Column Name  | Data Type | Detail |
| --- | --- | --- |
| id  | integer | not null, primary key |
| first_name | string | not null |
| last_name | string | not null |
| email | string | not null |
| created_at | datetime | not null |
| password_digest | string | not null |
| session_token | string | not null, unique |

***

`posts`
---
| Column Name  | Data Type | Detail |
| --- | --- | --- |
| id  | integer  | not null, primary key |
| title | string  | not null |
| description | string  | not null |
| start | date  | not null |
| destination | date  | not null |
| created_at | datetime | not null |
