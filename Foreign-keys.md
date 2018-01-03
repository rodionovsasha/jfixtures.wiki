## Why
Foreign keys is an important part of the relational databases and is used, basically, to build relationships between the tables.

Whenb JFixtures is aware of tables relationships it provides significant benefits:
1. __Well readable string aliases(row names) to refer tables:__
```yaml
# authors.yml

homer: { name: "Home J Simpson:", age: 45 }
bart: { name: "Bart Simpson", age: 12 }
```
```yaml
# comments.yml

positive_comment:
  author_id: homer # REFERS to authors.homer.id(either auto generated or manually defined)
  text: I liked this movies a lot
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