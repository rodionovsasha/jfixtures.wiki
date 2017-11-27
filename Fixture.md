## Overview

As it was already mentioned, fixtures are files with `.yml`(or `.yaml`) extension located at the source folder. JFixtures scans fixtures recursively and converts them into a _single_ destination SQL file.

The order fixtures appear in destination SQL is _not_ determined except the only rule: dependencies automatically go first. For instance, if table `ticket` refers(has a foreign key) to table `user` means `user` is a _dependency_ of `ticket` and `user` strictly goes _before_ `ticket`.

This chapter explains how exactly a single fixture gets converted into a piece of SQL. 

## Baking a fixture

Let's do a few steps in order to show how JFixtures turns YML into SQL:

1. Create a fixture file named `users.yml` in a folder called `fixtures`

2. Put some content into `users.yml`:
```yaml
homer:
  name: Homer J
  age: 35
  hobby: beer
  children: 3

flanders:
  name: Nat Flanders
  age: 40
  hobby: bible
  children: 2
```
PS: The same YAML could be written with compact syntax:
```yaml
homer: { name: 'Homer J', age: 35, hobby: 'beer', children: 3 }
flanders: { name: 'Nat Flanders', age: 40, hobby: 'bible', children: 2 }
```

3. Call JFixtures:
```java
import com.github.vkorobkov.jfixtures.JFixtures

JFixtures.sql99("fixtures").toFile("test-data.sql")
```

4. Print the result:
```bash
cat test-data.sql
```

```sql
DELETE FROM "users";
INSERT INTO "users" ("id", "name", "age", "hobby", "children") VALUES (99560979, 'Homer J', 35, 'beer', 3);
INSERT INTO "users" ("id", "name", "age", "hobby", "children") VALUES (1620939541, 'Nat Flanders', 40, 'bible', 2);
```

## Understanding the result
### Cleanup
The first line cleans the table up, so old data can be replaced without any conflicts:
```sql
DELETE FROM "users";
```
See more about [table cleanup](https://github.com/vkorobkov/jfixtures/wiki/Table-cleanup) configuration: it could use `DELETE`, `TRUNCATE` or any user defined SQL commands.

### Columns
Last two lines show that row's column nodes(`name`, `age`, `hobby`, `children`) from the source yaml got mapped as they are to correspondingly named columns in SQL. There is no any implicit conventions or conversions for column names.

Note, that table(`"users"`) and column names(`"name"`, `"age"`, `"hobby"`, `"children"`) are properly escaped depending on the SQL dialect. Such escaping prevents conflicts between user defined names and SQL reserved keywords.

### Primary keys
Primary keys(`id` columns) and their values were generated automatically, basing on the row aliases in fixtures: 
```yaml
homer: { name: 'Homer J', age: 35, hobby: 'beer', children: 3 } # id = 99560979 for homer
flanders: { name: 'Nat Flanders', age: 40, hobby: 'bible', children: 2 } # id = 1620939541 for flanders
````
PK generation process it configurable: user can specify primary keys manually in favor of auto generation, PK column name could be changed to any other(by default it is `id`) and also auto generation could be switched off entirely. Different properties can be applied to different tables. Read more on [primary keys generation](https://github.com/vkorobkov/jfixtures/wiki/Primary-keys-generation) article.

### Values
Yaml and SQL have slightly different type systems, so YAML types could not be always mapped to SQL types one to one. Look, all integer values of `age` and `children` columns in our example are mapped as they are: 35, 3, 40, 2, but, string values of `name` and `hobby` columns _converted_ to SQ literals, surrounded with quotes: `'Homer J'`, `'beer'`, `'Nat Flanders'`, `'bible'`. Read more on [type conversions](https://github.com/vkorobkov/jfixtures/wiki/Type-conversions) page.