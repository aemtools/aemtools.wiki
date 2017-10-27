# Prerequisites:

1. JDK 8 (`JAVA_HOME` should point on JDK as it used in some tests)
2. Gradle 4.2+
3. Idea 2017+

After the project is cloned do the following:

1. run `gradle generateGrammar`
2. run `gradle test` 

Now all dependencies are fetched and if you run `gradle runIde` task the new instance if IDEA with current version of plugin will be started.

## Git workflow:

1. All features are developed in dedicated "feature" branches.
2. Feature branches should be branched of "integration" branch (name of branch - "develop")
3. After development of feature is done (feature should be covered with tests), it should be merged into Integration branch via Pull Request.
4. To pass Pull Request at least one reviewer should approve it.
5. The branches and commits should stick to following name convention:
   * Branch name: `<ticket number>_<ticket description delimited with underscores>` (e.g. `6_htl_resolve_iteration_variables`)
   * Commit name: `#<ticket number> <description>` (e.g. `"#6 added tests"`)

