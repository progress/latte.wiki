# Example

``` groovy
  @TaskAction
    def compile() {
        this.destinationDir.mkdirs()

        def args = [:]

        if (dlcHome)
            args.put('dlcHome', dlcHome.path)

        args.put("destDir", destinationDir.path)

        args.putAll(compileArgs)

        project.ant.PCTCompile(*:args) {
            if (this.propath && !this.propath.isEmpty()) {
                this.propath.addToAntBuilder(delegate, 'propath')
            }

            if (dbConnections.size() > 5) {
                option(name: '-h', value: dbConnections.size().toString())
            }
            dbConnections.each { DBConnection(refid: it) }

            this.source.addToAntBuilder(delegate, null, AntType.FileSet)
        }
    }
```

Use the command `./gradlew CompileAblTask` to run this example.

On success, there should be rcode files matching .[pw] files found across the defined propath. 

# Properties

| Property         | Description |
| ---------------- | ----------- |
| destinationDir   | Required. Directory to store generated rcode files. |
| propath          | Required. Path to search for .[pw] files . |
|dbConnections     | Required.  Database to connect to to perform compilation task|
