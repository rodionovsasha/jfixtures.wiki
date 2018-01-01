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
`homer` row has primary key defined(`id: 1`) and goes to SQL "as is", but `flanders` row, instead, does not have a primary key, so a new one was generated automatically and equals to `1620939541`.

## Auto generation
Auto generated primary keys are just _hashed_ row names. As for example above, `1620939541` is a hashed `flanders`. The range of auto generate primary keys is 100_000...2_147_483_647. Values below 100_000 are reserved for user defined primary keys so they do not intersect with auto generates ones.

### Hashing algorithm
Hashing algorithm is a _pure function_ that is based on `java.lang.String#hashCode` method. It guarantees that the generated primary key depends only on the row name. For advanced understanding see the [implementation](https://github.com/vkorobkov/jfixtures/blob/master/src/main/java/com/github/vkorobkov/jfixtures/IntId.java)

### API
We recommend to not define primary keys manually when it is possible and to use auto generated ones instead, because string aliases are much easier to manage and to remember than the numeric primary keys. But in tests, though, it is often needed to pre-calculate the numeric value of primary key - imagine that you want to test a method like `User getUserById(Integer id)`. We have an API to get the numeric primary key value by row name(alias):
```java
import com.github.vkorobkov.jfixtures.IntId;

...

// Get PK by row alias
Integer flandersId = IntId.one("flanders");

// Get a list of PKs by many row aliases
List<Integer> simpsonsIds = IntId.many("homer", "bart", "marge", "lisa", "maggy");
```

### Collisions
Since primary keys are hashed row names, there is a small chance to face a collision: different row names may produce the same primary key. The probability of collision is low: 4.66 * 10<sup>-10</sup> or 4.66 * 10<sup>-12</sup> percent. If you met a collision, think of giving another name to your row or about specifying the PK manually. 

Also, we [work on supporting larger primary keys](https://github.com/vkorobkov/jfixtures/issues/68) so the probability of collisions will be much lower.

## Customisation
Primary keys behaviour for a table(or for a group of tables) could be customised with [table properties](https://github.com/vkorobkov/jfixtures/wiki/Table-properties) that are described above:

### Turn auto generation off and on
Example of `.conf.yml`:
```yaml
tables:
  friends_do_not_have_generated_pk: # do not generate id for friends table automatically
    applies_to: "friends"
    pk:
      generate: false
```
By default PK auto generation is enabled. When disabled, and no PK is specified manually for a row, then no PK column will be generated in destination SQL.

### User defined PK column
Example of `.conf.yml`:
```yaml
tables:
  friends_has_custom_pk:
    applies_to: "friends"
    pk:
      column: friend_id
```
The default JFixture uses `id` as a column name for primary keys. You can override this value if your database or particular table(s) have different primary keys columns or naming conventions/standards.