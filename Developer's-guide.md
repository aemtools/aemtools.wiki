# Prerequisites:

1. JDK 8 (`JAVA_HOME` should point on JDK as it used in some tests)
2. Gradle 3+
3. Idea 2016.3+

After the project is cloned do the following:

1. run `gradle generateLexerAndParser`
2. run `gradle test` 

Now all dependencies are fetched and if you run `gradle runIdea` task the new instance if IDEA with current version of plugin will be started.
