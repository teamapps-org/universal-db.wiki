## Release UniversalDB
```bash
mvn -P javadoc-jar,sources-jar,license-handling,release release:prepare release:perform && cd target/checkout && mvn -P release nexus-staging:release
```