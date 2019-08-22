# Example

``` groovy
 def "create a dbconnection with an alias" () {
        given: "an instanceof DBConnection"
        task.dbName = "sports2000"
        task.dbDir = "testdb/"
        task.id = "aliasdb"
        task.singleUser = true
        task.alias("foo2") {
            noError = true
        }

        when : "an alias is created for a database"
        task.connect()

        then: "DBConnection has an alias configured correctly"
        task.aliases.get(0).name == "foo2"
        task.aliases.get(0).noError == true
        1 *  ant.DBConnection([
            dbName: "sports2000",
            dbDir: "testdb/",
            id: "aliasdb",
            singleUser: true
        ], _ as Closure)

    }
```

Use the command `./gradlew DBConnectionTest` to run this example.

On success, there should be a connection to Foo2 for sports2020/sports2000. 

# Properties

| Property| Description |
| ------ | ----------- |
| name   | Required. Name of the alias provided for the database. |
| noError | Optional. Implies no error generated when connecting to the database. |

