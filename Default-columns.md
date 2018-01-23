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

TBD:
* how the default columns merge in the configuration