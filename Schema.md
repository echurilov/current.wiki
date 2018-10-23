# Current Schema

## Basic
### `users`
column name | data type | details
------------|-----------|---------
id          | integer   | not null, primary key
name        | string    | not null, indexed, unique
password    | string    | not null
token       | string    | not null, indexed, unique

has_many:
* `bookmarks`

---

### `bookmarks`
column name | data type | details
------------|-----------|---------
user_id     | integer   | not null, indexed
title       | string    |
query       | string    | not null

belongs_to:
* `user`

---

## Intermediate
### `users`
column name | data type | details
------------|-----------|---------
id          | integer   | not null, primary key
name        | string    | not null, indexed, unique
password    | string    | not null
token       | string    | not null, indexed, unique

has_many:
* `bookmarks`

---

### `bookmarks`
column name | data type | details
------------|-----------|---------
user_id     | integer   | not null, indexed
api_id      | integer   | not null
title       | string    |
query       | string    | not null

belongs_to:
* `user`

---

## Advanced
### `users`
column name | data type | details
------------|-----------|---------
id          | integer   | not null, primary key
name        | string    | not null, indexed, unique
password    | string    | not null
token       | string    | not null, indexed, unique

has_many:
* `interests`
* `bookmarks` through `interests`

---

### `interests`
column name | data type | details
------------|-----------|---------
user_id     | integer   | not null, indexed
topic       | string    |

belongs_to:
* `user`

has_many:
* `bookmarks`

---

### `bookmarks`
column name | data type | details
------------|-----------|---------
interest_id | integer   | not null, indexed
api_id      | integer   | not null
title       | string    |
query       | string    | not null

belongs_to:
* `interest`
* `user` through `interest`

## Expert
### `users`
column name | data type | details
------------|-----------|---------
id          | integer   | not null, primary key
name        | string    | not null, indexed, unique
password    | string    | not null
token       | string    | not null, indexed, unique

has_many:
* `interests`
* `bookmarks` through `interests`

has_one:
* `blacklist`

---

### `blacklist`
column name | data type | details
------------|-----------|---------
user_id     | integer   | not null, indexed
terms       | string    |
apis        | string    |

belongs_to:
* `user`

---

### `interests`
column name | data type | details
------------|-----------|---------
user_id     | integer   | not null, indexed
topic       | string    |

belongs_to:
* `user`

has_many:
* `bookmarks`

---

### `bookmarks`
column name | data type | details
------------|-----------|---------
interest_id | integer   | not null, indexed
api_id      | integer   | not null
title       | string    |
query       | string    | not null

belongs_to:
* `interest`
* `user` through `interest`