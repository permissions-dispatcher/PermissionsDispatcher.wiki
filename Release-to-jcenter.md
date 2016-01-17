## Release to jcenter

For contributor.

```sh
./gradlew clean build generatePomFileForMavenPublication bintrayUpload -PbintrayUser=hotchemi -PbintrayKey={$bintrayKey} -PdryRun=true
```