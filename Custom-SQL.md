JFixture allows to put custom SQL fragments around every table:
schematically every table consists of two major parts: cleaning and filling:

```sql
-- Cleaning part
DELETE FROM user;

-- Filling part
INSERT INTO user(...) VALUES(...);
INSERT INTO user(...) VALUES(...);
INSERT INTO user(...) VALUES(...);
```

There are 3 places for custom SQL fragments:
```sql
-- Place 1 - before cleanup
DELETE FROM user;

-- Place 2 - before inserts
INSERT INTO user(...) VALUES(...);
INSERT INTO user(...) VALUES(...);
INSERT INTO user(...) VALUES(...);
-- Place 3 - after inserts
```

Every such place has a corresponding
[table property](https://github.com/vkorobkov/jfixtures/wiki/Table-properties):
`before_cleanup`, `before_inserts` and `after_inserts`.
The values of these properties may either be strings or arrays of
strings. Another useful option is a `$TABLE_NAME` placeholder - it will
be  automatically replaced with the referred table name in custom SQL fragments.

For example, such configuration:
```yml
tables:
  users_with_sql_fragments:
    applies_to: users
      before_cleanup:
        - // Beginning of $TABLE_NAME
        - // Cleaning up
        - BEGIN TRANSACTION;

      before_inserts: // Before populating

      after_inserts:
        - COMMIT;
        - // End of $TABLE_NAME

```

Will produce the following SQL fragments around the `users` table:
```sql
// Beginning of users
// Cleaning up
BEGIN TRANSACTION;
DELETE FROM users;

// Before populating
INSERT INTO user(...) VALUES(...);
INSERT INTO user(...) VALUES(...);
INSERT INTO user(...) VALUES(...);
COMMIT;
// End of users
```