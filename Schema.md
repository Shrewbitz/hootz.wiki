## Users
| Users | Data Type | Details
| ----------- | ----------- | ----------- |
| id | Integer | not null, primary key |
| first_name | string | not null |
| last_name | string | not null |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| zip_code | number | not null |
| pic_count | number | not null |
| review_count | number | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Restaurants
| Restaurants | Data Type | Details
| ----------- | ----------- | ----------- |
| id | Integer | not null, primary key |
| name | String | not null, indexed, unique |
| owner_id | integer | not null |
| hours | string | |
| avg_rating | number | not null |
| pic_count | number | not null |
| review_count | number | not null |
| website | string |  |
| address | string | not null |
| coordinates | point | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Reviews
| Reviews | Data Type | Details
| ----------- | ----------- | ----------- |
| id | Integer | not null, primary key |
| restaurant_id | Integer | not null, foreign key |
| user_id | Integer | not null, foreign key |
| rating | integer | not null |
| body | text | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Tags
| Tags | Data Type | Details
| ----------- | ----------- | ----------- |
| id | Integer | not null, primary key |
| tag | string | not null |

## Tag_joins
| tag_joins | Data Type | Details
| ----------- | ----------- | ----------- |
| id | Integer | not null, primary key |
| restaurant_id | Integer | not null, foreign key |
| tag_id | Integer | not null, foreign key |

## Photos
| Photos | Data Type | Details
| ----------- | ----------- | ----------- |
| id | Integer | not null, primary key |
| photo_url | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Photo_joins
| Photo_joins | Data Type | Details
| ----------- | ----------- | ----------- |
| id | Integer | not null, primary key |
| user_id | Integer | not null, foreign key |
| restaurant_id | integer | foreign key |
| review_id | integer | foreign key |



