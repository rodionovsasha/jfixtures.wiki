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