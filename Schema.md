**Business**
| column name   |      data type      |  details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key|
| `owner_id` | integer |    not null, indexed, foreign key |
| `name` |    string   |   	not null |
| `location` |    string   |   	not null |
| `created_at` | datetime |    not null |
| `updated_at` | datetime |    not null |


**Reviews**
| column name   |      data type      |  details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key|
| `body` |    string   |   	not null |
| `marks` |    integer   |   	not null |
| `author_id` | integer |    not null, indexed, foreign key |
| `created_at` | datetime |    not null |
| `updated_at` | datetime |    not null |

author_id references users
index on author_id

**Users**
| column name   |      data type      |  details |
|----------|:-------------:|------:|
| `id` | integer |    not null, primary key |
| `username` |  string | not null, indexed, unique |
| `email` |    string   |   not null, indexed, unique |
| `password_digest` | string |    not null |
| `session_token` | string |    not null, indexed, unique |
| `created_at` | datetime |    not null |
| `updated_at` | datetime |    not null |

index on username, unique: true
index on email, unique: true
index on session_token, unique: true


**Marks**
| column name   |      data type      |  details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key|
| `liker_id` |    integer   |   	not null, indexed, foreign key |
| `type` | integer |    not null |
| `created_at` | datetime |    not null |
| `updated_at` | datetime |    not null |



