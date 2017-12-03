## Strategy
By default, JFixtures generates primary keys automatically unless these are specified explicitly. The following fixture:
```yml
homer:
  id: 1
  name: Homer J
  age: 35
  hobby: beer

flanders:
  name: Nat Flanders
  age: 40
  hobby: bible
```
converts to
```sql
INSERT INTO "users" ("id", "name", "age", "hobby") VALUES (1, 'Homer J', 35, 'beer');
INSERT INTO "users" ("id", "name", "age", "hobby") VALUES (1620939541, 'Nat Flanders', 40, 'bible');
```
Please, pay attention, that for `homer` row the primary key(`id` column) is specified and goes to SQL "as is". For `flanders` row there is no primary key specified, so a new one was generated automatically and has value of `1620939541`.

## Auto generation
Auto generated primary keys are just _hashed_ row names. For example above, `1620939541` is a hashed `flanders`. The range of auto generate primary keys is 100_000...2_147_483_647. It does not start from zero so if user defines primary keys manually with values below 100_000, is does guarantees that manually defined primary keys will never intersect with auto generated ones