## Users
| Users | Data Type | Details
| ----------- | ----------- | ----------- |
| id | Integer | not null, primary key |
| username | String | not null, indexed, unique |
| password_digest | String | not null |
| session_token | string | not null, indexed, unique |
| number_of_reviews | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |


## Restaurants
| Restaurants | Data Type | Details
| ----------- | ----------- | ----------- |
| id | Integer | not null, primary key |
| name | String | not null, indexed, unique |
| owner_id | integer | not null |
| location | string | not null, indexed, unique |
| review_score | integer | not null |
| photo_id | integer | foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Reviews
| Reviews | Data Type | Details
| ----------- | ----------- | ----------- |
| id | Integer | not null, primary key |
| restaurant_id | Integer | not null, foreign key |
| user_id | Integer | not null, foreign key |
| rating | integer | not null |
| location | string | not null, indexed, unique |
| review_score | integer | not null |
| body | text | not null |
| photo_id | integer | foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Photos
| Photos | Data Type | Details
| ----------- | ----------- | ----------- |
| id | Integer | not null, primary key |
| user_id | Integer | not null, foreign key |
| photo_url | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Restaurant-Tags
| Restaurant-Tags | Data Type | Details
| ----------- | ----------- | ----------- |
| id | Integer | not null, primary key |
| restaurant_id | Integer | not null, foreign key |
| tag_id | Integer | not null, foreign key |

## Tags
| Tags | Data Type | Details
| ----------- | ----------- | ----------- |
| id | Integer | not null, primary key |
| photo_url | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |