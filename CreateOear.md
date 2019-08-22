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
apply plugin: 'base'

task createOear(type: oe.espresso.latte.CreateOear) {
    projectDir = 'src/oe-services'
    projectName = 'POS'
    webappsDirs = ['src/war']
    plDirs = ['build']
    oearPath = 'build/'
    pfDir = 'src/pf'
}
```

Please refer to the `latte-examples` repository for an example of the files this task takes as input. 

Use the command `./gradlew createOear` to run this example.

On success, there should be a `POS.oear` in your `build` folder.

# Properties

| **Attribute**| **Description**|**Default value**|
|:-------------|:---------------|:---------------:|
| projectDir ‡ |The root directory of the PDSOE project |None|
| projectName ‡|The name of the PDSOE project and the name of the .oear to be produced |None|
| webappsDirs ‡|An array of directories of .war files to be deployed |None|
| oearPath    ‡|The output location of the .oear |None|
| pfDir        |A directory containing .pf files to be used on deployment|None|
| plDirs       |An array of directories of .pl's to be added|None|

† Only one of those attributes is mandatory ‡ Mandatory attribute
