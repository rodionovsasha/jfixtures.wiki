If JFixtures does not cover the SQL dialect that you use(and the existing dialects do not produce valid SQL for your case), there are few basic ways to add a new dialect to JFixtures.

## Contribution

Contribution is the preferred way of adding new functionality because JFixtures is an open source project. Read [this page](https://github.com/vkorobkov/jfixtures/wiki/Contribution) to learn how to contribute.

Technically, if, for example, a new H2 dialect is required, the following changes need to be done:

1. Add a new class H2 to `com.github.vkorobkov.jfixtures.sql.dialects`.
2. Update `JFixtures.java` with a new static method `h2` which creates new instance of JFixturesResult based on H2 class.
3. Update `SqlType.java` with a new enumeration value for `h2` which allows to extend creation of `JFixturesResult` implementations using `byDialect` method.
4. Add unit tests for `H2.java` and `JFixtures.java` classes and update `SqlTypeTest.groovy`

Make sure that `./mvnw clean install` does not fail.

## Converting the result on your own
JFixtures allows to export the result into XML file:
```java
import com.github.vkorobkov.jfixtures.JFixtures;

JFixtures.xml("/path/to/fixtures/folder").toFile("output.xml");
```
or into XML string:
```java
import com.github.vkorobkov.jfixtures.JFixtures;

String xml = JFixtures.xml("/path/to/fixtures/folder").asString();
```
After that it is possible to convert the XML into any other format using any tools.

Below is the example of how the result XML could look like:
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
    <instructions>
    <instruction type="CleanTable" table="users" cleanMethod="DELETE"/>
    <instruction type="InsertRow" table="users" rowName="bart">
        <values>
            <entry>
                <key>id</key>
                <value type="AUTO">2</value>
            </entry>
            <entry>
                <key>name</key>
                <value type="TEXT">Vlad</value>
            </entry>
            <entry>
                <key>age</key>
                <value type="TEXT">15</value>
            </entry>
            <entry>
                <key>role</key>
                <value type="TEXT">Admin</value>
            </entry>
            <entry>
                <key>hobby</key>
                <value type="TEXT">Programming</value>
            </entry>
        </values>
    </instruction>
</instructions>
```