# Example

``` groovy
// build.gradle 
buildscript {
    repositories {
        flatDir { dirs '/path/to/latte/build/libs/' }
    }
    dependencies {
        // Remember to replace this version number with your own version
        classpath "oe.espresso.latte:latte:0.2.0"
    }
}
    
allprojects {
    repositories {
        jcenter()
    }
}
    
apply plugin: 'base'
apply plugin: 'oe.espresso.latte.latte'

task createDB(type: oe.espresso.latte.CreateDatabase) {
    dbName = "sports2020"
    destDir = "${buildDir}"
    sourceDb = "/path/to/dlc/sports2020.db"
    largeFiles = true
}

task connectDB(type: oe.espresso.latte.DBConnection) {
    dependsOn createDB
    dbName = 'sports2020'
    dbDir = "${buildDir}"
    id = 'sports2020'
    singleUser = true
}

task compileCode(type: oe.espresso.latte.CompileAblTask) {
    dependsOn connectDB
 
    source('src/abl')
    include('**/*.p')

    dbConnections << 'sports2020'

    destinationDir = file("${buildDir}/compiled")
}
```

In your project, create a file called `foo.p` in `src/abl`.

```
// src/abl/foo.p
MESSAGE 'I am foo'.
```

This example creates a database, creates a DBConnection, and uses the created connection to compile code in src/abl. 

Use the command `./gradlew compileCode` to run this example.

On success, there should be a `foo.r` in `build/compiled` of your project. 

# Properties

| **Attribute**| **Description**| **Default value**|
|:-------------|:---------------|:----------------:|
|dbName †       |Database physical name|None|
|paramFile †    |Parameter file (-pf parameter). If paramFile is set and dbName is unset, paramFile is always in first position. If both paramFile and dbName are set, dbName is in first position and paramFile in second position. Don't define multiple database connections in a single paramFile, this can lead to unexpected behavior.|None|
|dbDir         |Directory where database is physically located (relative to baseDir)|None |
|dbPort        |TCP port to connect to (-S parameter)|None|
|protocol      |Protocol to use (-N parameter)|None|
|logicalName   |Logical name for the database (-ld parameter)|None|
|cacheFile     |Name of the binary cache file (-cache parameter)|None|
|dataService   |Dataservice (-DataService parameter)|None|
|dbType        |Database type (Oracle, SQL Server, ...) (-dt parameter)|None|
|hostName      |Host name where the database resides (-H parameter)|None|
|userName      |Login (-U parameter)|None|
|password      |Password (-P parameter)|None|
|readOnly      |Open the database in read-only mode (-RO parameter)|False|
|singleUser    |Open the database in single-user mode (-1 parameter)|False|

† Only one of those attributes is mandatory ‡ Mandatory attribute

Please refer to [PCTConnection](https://github.com/Riverside-Software/pct/wiki/PCTConnection) for more info.