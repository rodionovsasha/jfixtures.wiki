## Basics

Default columns mechanism allows every row for a given table(or for a group of tables) to inherit a predefined set of columns. It may be useful to extract "service", common columns into a single place instead of having them copied each time manually.

Let's take a look at the `users.yml` fixture:

```yaml
vlad:
  name: Vlad
  age: 29
  version: 1
  active: true
  cr_date: sql:NOW()
homer:
  name: Homer
  age: 45
  version: 1
  active: true
  cr_date: sql:NOW()
bart:
  name: Bart
  age: 12
  version: 1
  active: true
  cr_date: sql:NOW()
```
Here, the values for `version`, `active` and `cr_date` columns are repeated for every row. To reduce copying/pasting job and to improve readability, these columns can be extracted into a [table property](https://github.com/vkorobkov/jfixtures/wiki/Table-properties) of the configuration:
```yaml
tables:
  users_default_columns:
    applies_to: users
    default_columns:
      version: 1
      active: true
      cr_date: sql:NOW()
```
And, given that the rows of `users` table will inherit the default columns, the fixture can be simplified significantly:
```yaml
vlad:
  name: Vlad
  age: 29
  # version, active and cr_date are inherited automatically
homer:
  name: Homer
  age: 45
  # version, active and cr_date are inherited automatically
bart:
  name: Bart
  age: 12
  # version, active and cr_date are inherited automatically
```
or even reformatted to:
```yaml
vlad: { name: 'Vlad', age: 29 }
homer: { name: 'Homer', age: 45 }
bart: { name: 'Bart', age: 12 }
```

Columns in fixtures have a priority over the default columns:
```yaml
vlad:
  name: Vlad
  age: 29
  version: 2 # Overrides the default [version: 1]
  # active and cr_date are inherited
```

## Multirule configuration
When the configuration has many matching rules with default columns, these rules will be merged: every next matching rule extends and overrides the default columns of the previously matched rule:

```yaml
# .conf.yaml
tables:
  every_table_has_version:
    applies_to: /.+ # matches every table
    default_columns:
      version: 1

  users_default_cols:
    applies_to: users
    default_columns:
      version: 2
      active: true
      cr_date: sql:NOW()
  
  roles_default_cols:
    applies_to: roles
    default_columns:
      cr_date: sql:NOW()
```

Within this configuration, every table will inherit `version: 1` for every row.

Rows from `users` table with inherit the following columns:
```yaml
version: 2
active: true
cr_date: sql:NOW()
```

Rows from `roles` table will inherit:
```yaml
version: 1
cr_date: sql:NOW()
```