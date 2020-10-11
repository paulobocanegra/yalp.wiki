**`businesses`**
| column name   |      data type      |  details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key|
| `name` |    string   |   	not null |
| `bio` |    string   |   	not null |
| `rating` |    integer   |   	not null |
| `phone_number` |    string   |   	not null |
| `location` |    string   |   	not null |
| `hours` |    string   |   	not null |
| `created_at` | datetime |    not null |
| `updated_at` | datetime |    not null |



**`reviews`**
| column name   |      data type      |  details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key|
| `body` |    string   |   	not null |
| `marks` |    integer   |   	not null |
| `author_id` | integer |    not null, indexed, foreign key |
| `business_id` | integer |    not null, indexed, foreign key |
| `created_at` | datetime |    not null |
| `updated_at` | datetime |    not null |

* `business_id` references to the business where the review is shown, indexed
* `author_id` references to the user who wrote the review, indexed


**`users`**
| column name   |      data type      |  details |
|----------|:-------------:|------:|
| `id` | integer |    not null, primary key |
| `username` |  string | not null, indexed, unique |
| `email` |    string   |   not null, indexed, unique |
| `password_digest` | string |    not null |
| `session_token` | string |    not null, indexed, unique |
| `created_at` | datetime |    not null |
| `updated_at` | datetime |    not null |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true
 

**`marks`**
| column name   |      data type      |  details |
|----------|:-------------:|------:|
| `id` |  integer | not null, primary key|
| `marker_id` |    integer   |   	not null, indexed, foreign key |
| `review_id` |    integer   |   	not null, indexed, foreign key |
| `type` | integer |    not null |
| `created_at` | datetime |    not null |
| `updated_at` | datetime |    not null |

* `marker_id` references to the user who marked the review, indexed
* `review_id` references to the review that has been marked, indexed


