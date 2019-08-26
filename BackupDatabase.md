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


task backupDatabase(type: oe.espresso.latte.BackupDatabase) {
    dependsOn createDB

    source = "${buildDir}/db/sports2020.db"
    target = "${buildDir}/db/sports2020.bk"
    overwrite = true
}
```

Use the command `./gradlew backupDatabase` to run this example.

On success, there should be a `sports2020.bk` file in `build/db/` of your project. 

# Properties

| Property| Required | Description | Default Value |
| ------ | ----------- | -------- |  ----------- | 
| source | Yes | Path to the database where the .db is located | None | 
| target | Yes | Path of the backup file for the database. | None |
| overwrite | No |  Overwrite the target file if it exists. If this isn't specified, and the file already exists, the build will fail | False |
| online| No | Indicates the database must be online or not when doing a backup.  If not set, proutil -C holder will be used to detect if the database is up.  Leave this out if you want the task to auto detect if this option should be used.  | Auto |
| incremental | No | Performs an incremental backup. | False |
|DLC | No | Path to where OpenEdge installation is located.  If not specified, the $DLC environment variable will be used. | System.env.DLC |

