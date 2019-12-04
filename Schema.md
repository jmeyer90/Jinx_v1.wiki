# Users
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| session_token | string | not null, indexed, unique |
| password_digest | string | not null |
| f_name | string | not null |
| l_name | string | not null |
| location | object / hash | optional |
|created_at | datetime | not null |
|updated_at | datetime | not null |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many authored_reviews / authored_ratings


# Businesses
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| name | string | not null, indexed, unique |
| address | string | not null, indexed, unique |
| type | string | not null, indexed |
| rating | integer | not null, indexed |
| neighborhood | string | not null |
| phone_number | string | not null, indexed |
| cuisine | object / hash | contains strings |
| services | object / hash | contains strings |
| website | string | optional |
| image_url | file_path | optional |
|created_at | datetime | not null |
|updated_at | datetime | not null |
* index on name, unique: true
* index on address, unique: true
* index on type
* index on rating
* has_one owner ( instance of user )
* has one menu
* has_one attribute_list
* has_many reviews / ratings

# Reviews / Ratings
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key |
| business_ id | integer | not null, indexed, foreign key  |
| title | string | optional |
| body | text | optional |
| rating | integer | optional |
| image_url | file_path | optional |
|created_at | datetime | not null |
|updated_at | datetime | not null |
* index on user_id
* index on business_id
* has_many comments
* function to make sure at least one of the four is present: title, body, rating, image

# Search / Filters
### No database storage
* searches through all businesses by attribute keys and values.
* filter by attribute keys, price
* filter by functions: highest rated, most reviewed

# Map
### No database storage
### Will import relevant library / node / gem-file.
* Search for nearby businesses based off filters and user's locations
* Clickable icons to display more info about a business

# Attributes
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| cuisine | array | null false, indexed, array of strings |
| hours of operation | array | null false, indexed, array of datetimes |
| neighborhood | string | null false, indexed |
| misc_attributes | array | indexed, array of strings |
|created_at | datetime | not null |
|updated_at | datetime | not null |

# Menu
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| business_id | string | null false, foreign key |
| menu_items | object / hash | null false, contains foreign keys |
| description | text | optional |
|created_at | datetime | not null |
|updated_at | datetime | not null |

# MenuItem
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| title | string | null false |
| price | integer | null false |
| description | text | optional |
|created_at | datetime | not null |
|updated_at | datetime | not null |

# Comments
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key  |
| business_id | integer | not null, foreign key  |
| rating_review_id | integer | not null, foreign key  |
| parent_ id | integer | optional, foreign key  |
| body | text | not null |
|created_at | datetime | not null |
|updated_at | datetime | not null |
* has_many children

