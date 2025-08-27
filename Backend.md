# Zis is ze Backend

# Usage


## `GET https://bgj20252.eu.pythonanywhere.com/getleaderboard`

Returns the leaderboard as JSON:
```json
[
    {"id": 0, "name": "John Doe", "score": 13, "timestamp": "1990-01-01 00:00:00"},
    ...
]
```


## `GET https://bgj20252.eu.pythonanywhere.com/submit?name=<name>&score=<score>`

Submits a new entry into the database.

Example:
`https://bgj20252.eu.pythonanywhere.com/submit?name=Jane%20Doe&score=31`


## `GET https://bgj20252.eu.pythonanywhere.com/deleteall`

**DELETES** all entries from the database. Use with caution.


## Admin page (is not working atm): [`https://bgj20252.eu.pythonanywhere.com/admin/`](https://bgj20252.eu.pythonanywhere.com/admin/)


# Passwords:
|           Site          |  username  |     password      |
| ----------------------- | ---------- | ----------------- |
| eu.pythonanywhere.com   | `BGJ20252` | `BGJ 2025.2`      |
| MySQL DB on the site    | -          | `MYSQLBGJ 2025.2` |
| Admin page (link above) | `admin`    | `BGJ20252`        |

