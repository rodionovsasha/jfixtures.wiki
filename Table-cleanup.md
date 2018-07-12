JFixture has facilities to clean tables before it inserts new data into them, so the data won't intersect between JFixtures runs.

There is a [table property](https://github.com/vkorobkov/jfixtures/wiki/Table-properties) named `clean_up` which is responsible for cleaning the the table(s) before the `insert` instructions blocks. It could have following values: `delete`, `truncate` or `none`, the default value is `delete`.

## Delete
Adds `DELETE FROM $table` instruction:
```sql
DELETE FROM users;
INSERT INTO users ...;
INSERT INTO users ...;

DELETE FROM comments;
INSERT INTO comments ...;
INSERT INTO comments ...;
```

## Truncate  
Adds `TRUNCATE TABLE $table` instruction:
```sql
TRUNCATE TABLE users;
INSERT INTO users ...;
INSERT INTO users ...;

TRUNCATE TABLE comments;
INSERT INTO comments ...;
INSERT INTO comments ...;
```

## None
When `none`, the tables won't be cleaned before the insert blocks:
```sql
INSERT INTO users ...;
INSERT INTO users ...;

INSERT INTO comments ...;
INSERT INTO comments ...;
```

## An example of .conf.yaml
```yaml
tables:
  no_clean_up:
    applies_to: "friends"
    clean_method: "none"
  clean_up_table:
    applies_to: "users"
    clean_method: "delete" # might be delete, truncate or none
```