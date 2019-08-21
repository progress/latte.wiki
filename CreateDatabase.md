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
    
apply plugin: 'oe.espresso.latte.latte'

task createDB(type: oe.espresso.latte.CreateDatabase) {
    dbName = "sports2020"
    destDir = "${buildDir}/db"
    sourceDb = "$System.env.DLC/sports2020"
    largeFiles = true
}

```

Use the command `./gradlew createDB` to run this example.

On success, there should be a `sports2020.db` file in `build/db` of your project. 

# Properties

| **Attribute**| **Description**|Default value|
|:-------------|:---------------|:---------------:|
| dbName ‡      |Database name |None|
|destDir       |Destination directory where to create the database.|Project basedir|
|sourceDb      |Copy specified DB to target DB.|If attribute is not provided, the empty DB will be used|
|schemaFile    |Initial dump file(s) to load into database. Separate dump filenames with commas. Files are resolved first as an absolute path, then relative to base directory. Wildcards are not expanded|None|
|structFile    |Structure description file.|None|
|blockSize     |Block size in kilobytes (1, 2, 4 or 8). Can't be used with sourceDb attribute|8|
|noInit        |No initialization of database schema (`procopy emptyX dbName`). Can't be used with sourceDb attribute.|False|
|codepage      |Copy empty database from a prolang subdirectory. Can't be used with sourceDb attribute.|None|
|wordRules     |Assign a specific word rules table to a database (ie runs a `proutil dbname -C word-rules XXX`). This command is run before loading schema (if available). |None|
|multiTenant   |Enable multitenancy for this database. |False|
|failOnError   |Only during schema load. |True|
|collation     |Load collation table (copy from `$DLC/prolang` or `$DLC/prolang/codepage`)|None|
|tempDir       |-T parameter when loading schema|None|
|cpInternal    |-cpinternal parameter when loading schema|None|
|cpStream      |-cpstream parameter when loading schema|None|
|cpCase        |-cpcase parameter when loading schema|None|
|cpColl        |-cpcoll parameter when loading schema|None|
|newInstance   |Appends `-newInstance` in the procopy command line. |False|
|largeFiles    |Enable large files for this database. |False|
|relative      |Appends `-relative` in the procopy command line. |False|
|auditing      |Enable auditing for this database. |False|
|auditArea     |Audit tables area name|None|
|auditIndexArea|Audit indexes area name|None|

† Only one of those attributes is mandatory ‡ Mandatory attribute

Please refer to [PCTCreateDatabase](https://github.com/Riverside-Software/pct/wiki/PCTCreateDatabase) for more info.