## Why
Foreign keys is an important part of the relational databases and is used, basically, to build relationships between the tables.

JFixtures provides significant benefits when it is aware of tables relationships:
1. _Well readable string aliases(row names) to refer tables_:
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

2. Automatic tables ordering:

JFixtures takes care of the tables order, finding the dependencies between tables and aligning the dependent tables first. For example, if table comments has foreign keys to tables users and tickets, then users/tickets go first in the result SQL to satisfy comments