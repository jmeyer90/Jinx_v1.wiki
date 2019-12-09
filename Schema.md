# Users
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| email | string | not null, indexed, unique |
| session_token | string | not null, indexed, unique |
| password_digest | string | not null |
| f_name | string | not null |
| l_name | string | not null |
| zipCode | intger | optional |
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
| long | float | not null, indexed |
| lat | float | not null, indexed |
| type | string | not null, indexed |
| website | string | optional |
| phone_number | string | optional |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on name, unique: true
* index on address, unique: true
* index on type
* index on rating
* has_one owner ( instance of user )
* has_one business_type
* has_one menu
* has_one attribute_list
* has_many reviews / ratings

# Reviews / Ratings
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key |
| business_ id | integer | not null, indexed, foreign key |
| rating | integer | not null, indexed |
| body | text | optional |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on user_id
* index on business_id
* index on rating
* has_many comments
* function to make sure at least one of the four is present: title, body, rating, image

# Attribute Lists
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| business_id | integer | foreign key |
| price_rating | integer | null false, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on price_rating
* has_many hours_of_operations
* has_many cuisines
* has_many misc_attributes
* has_many services
* has_one neighborhood

# Neighborhood
| column name | data type | details |
|---|---|---|
| id | integer | primary key |
| name | string | null false, indexed |
|created_at | datetime | not null |
|updated_at | datetime | not null |
* index on name

# Services
| column name | data type | details |
|---|---|---|
| id | integer | primary key |
| name | string | null false, indexed |
|created_at | datetime | not null |
|updated_at | datetime | not null |
* index on name

# Hours of Operation
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| day | string | not null, indexed |
| opens | datetime | not null, indexed |
| closes | datetime | not null, indexed |
|created_at | datetime | not null |
|updated_at | datetime | not null |
* index on day
* index on opens
* index on closes

# Business Type
| column name | data type | details |
|---|---|---|
| id | integer | primary key |
| type | string | null false, indexed |
|created_at | datetime | not null |
|updated_at | datetime | not null |
* index on name

# Cuisine
| column name | data type | details |
|---|---|---|
| id | integer | primary key |
| name | string | null false, indexed |
|created_at | datetime | not null |
|updated_at | datetime | not null |
* index on name

# Misc Attributes
| column name | data type | details |
|---|---|---|
| id | integer | primary key |
| name | string | null false, indexed |
|created_at | datetime | not null |
|updated_at | datetime | not null |
* index on name

# Menus
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| business_id | integer | foreign key |
|created_at | datetime | not null |
|updated_at | datetime | not null |
* has_many menu_items

# MenuItem
| column name | data type | details |
|---|---|---|
| id | integer | not null, primary key |
| menu_id | integer | foreign key |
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