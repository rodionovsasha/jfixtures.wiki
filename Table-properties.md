Every table may have it's own specific properties, for example, whether to generate primary keys automatically or not.
There is a special section called `tables` in `.conf.yml` for managing such properties. Here is an example:
```yaml
tables:
  every_table_has_custom_pk:
    applies_to: /.+ # this regexp means the section applies to every table
    property_1: value_1
    property_2: value_2

  friens_does_not_have_generated_pk:
    applies_to: "friends" # applies to the friends table
    property_1: value_1
    property_2: value_2
```
`tables` section consists of user named subsections, or rules, which may be named like `every_table_has_custom_pk` or `friens_does_not_have_generated_pk`.
When JFixtures reads a property of a table, it goes from the top to the bottom and it checks whether the table name
matches the `applies_to` value(s). If two ore more rules define the same property for the same table(s), the last rules have a priority and will be applied.

The value of `applies_to` could be:
* A string which strictly matches table name: `applies_to: "friends"`
* A regexp for pattern matching. Regexp should start from `/` symbol: `applies_to: "/.+"`
* It could be a comma separate list of strings and/or regexps: `applies_to: users, comments, /admin.+`
* It could be an array of the any type above: `applies_to: [users, comments, /admin.+]`
* It could be a nested array with any depth - it is useful for including one YAML lists into anothers.

## Examples
### Switching off the PK auto generation for a table
```yaml
# .conf.yaml

tables:
  users_without_pk:
    applies_to: users
    pk: 
      generate: false
```
Read more about [primary keys](https://github.com/vkorobkov/jfixtures/wiki/Primary-keys)

### Do not clean up any tables except one
```yaml
# .conf.yaml

tables:
  no_cleanup:
    applies_to: /.+ # applies to every tables
    clean_up: none

  # overrides the previous rule for the <logs> table
  clean_logs:
    applies_to: logs
    clean_up: delete
```
Read more about [cleaning tables](https://github.com/vkorobkov/jfixtures/wiki/Table-cleanup)