# Users

|  __Columns__  | __DataType__ | __Details__  |
|---------------|--------------|--------------|
| id            | integer      | null: false  |
| first_name    | string       | null: false  |
| last_name     | string       | null: false  |
| email         | string       | null: false  |
| session_token | string       |              |
|password_digest| string       | null: false  |

# Bnb

| __Columns__ | __DataType__ | __Details__  |
|-------------|--------------|--------------|
| id          | integer      | null: false  |
| location_id | integer      | null: false  |
| owner_id    | integer      | null: false  |
| title       | string       | null: false  |
| description | string       | null: false  |
| price       | integer      | null: false  |
| lat         | float        | null: false  |
| long        | float        | null: false  |

# Reservation

| __Columns__ | __DataType__ | __Details__  |
|-------------|--------------|--------------|
| id          | integer      | null: false  |
| bnb_id      | integer      | null: false  |
| traveler_id | integer      | null: false  |
| start_date  | date         | null: false  |
| end_date    | date         | null: false  |

# Location

| __Columns__ | __DataType__ | __Details__  |
|-------------|--------------|--------------|
| id          | integer      | null: false  |
| city        | string       | null: false  |
| country     | string       | null: false  |
| lat         | float        | null: false  |
| long        | float        | null: false  |

# Review

| __Columns__ | __DataType__ | __Details__  |
|-------------|--------------|--------------|
| id          | integer      | null: false  |
| author_id   | integer      | null: false  |
| title       | string       | null: false  |
| body        | string       | null: false  |
| rating      | integer      |              |
| rateable_id | integer      | null: false  |
|rateable_type| integer      | null: false  |
