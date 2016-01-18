## Release to jcenter

For contributor, `$bintrayKey` is secret so please ask to @hotchemi.

```sh
./gradlew clean build generatePomFileForMavenPublication :processor:bintrayUpload -PbintrayUser=hotchemi -PbintrayKey={$bintrayKey} -PdryRun=true
./gradlew :library:bintrayUpload -PbintrayUser=hotchemi -PbintrayKey={$bintrayKey} -PdryRun=true
```