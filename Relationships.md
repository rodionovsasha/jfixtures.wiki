## Why
[Relationships](https://en.wikipedia.org/wiki/Relational_database#Relationships) between the tables is an important part of the relational databases.

When JFixtures is aware of relationships it provides significant benefits:
1. __Well readable string aliases(row names) as bridges to referred tables:__
```yaml
# authors.yml

homer: { name: "Home J Simpson:", age: 45 }
bart: { name: "Bart Simpson", age: 12 }
```
```yaml
# comments.yml

positive_comment:
  author_id: homer # REFERS to authors.homer.id(either auto generated or manually defined)
  text: I liked this movie a lot
  rate: 10

negative_comment:
  author_id: bart # REFERS to authors.bart.id(either auto generated or manually defined)
  text: caramba
  rate: 0
```

2. __Automatic tables ordering:__

JFixtures takes care of the tables ordering, finding dependencies between the tables and putting the dependencies _before_ the tables that refer to them. For example above, table `authors` goes first to the result SQL because it is a _dependency_ for `comments` table.

3. __Early errors detection:__

If a referred row does not exist, or if there is a circular references between the tables, JFixture fails gracefully with a clear message, preventing generation of inconsistent SQL data early.

## Defining relationships
Relations should be defined in `.conf` file with the pattern below:
```yaml
refs:
  <table_name_1>:
    <foregin_key_1>: <referred_table_name_1>
    <foregin_key_2>: <referred_table_name_2>
    # ...
    <foregin_key_n>: <referred_table_name_3>
  <tabe_name_2>:
    <foregin_key_1>: <referred_table_name_4>
    <foregin_key_2>: <referred_table_name_5>
    # ...
    <foregin_key_n>: <referred_table_name_n>
  # ...
  <tabe_name_n>:
    # ...
```
Table names, both referred and referring, can have dots to express the full canonical path: `"admin.permissions"` or `"public.comments"` are _valid_ table names. Note that quotes are required when the dots are used, so YAML parser thinks that table name is a string.

For example above with `authors` and `comments` the config file would describe the relationships like:
```yaml
# .conf.yml

refs:
  comments:
    author_id: authors
```

## How it works
In example above the _referring_ table is `comments`. It has a foreign key called `author_id` which points to the `authors` table. The `authors` table is the _referred_ table.

For every value of the `author_id` foreign key(`homer`, `bart`) _must be defined_ a row in the referred `authors` table, so the FK value and the row name(alias) are the same. JFixtures replaces foreign key values with the primary key value of the referred table, basing on the fact that the foreign key value equals to the referred table's row name(alias).

It does not matter whether primary keys of a referred table are auto generated or specified manually. [See more about the primary keys](https://github.com/vkorobkov/jfixtures/wiki/Primary-keys)

If a referred table's row can not be found by it's name(alias), then JFixtures fails.

JFixtures allows a table to refer to itself, so the "parent-child"-like relationships are possible.