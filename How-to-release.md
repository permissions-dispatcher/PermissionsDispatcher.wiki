For contributors.

### 1. Set up your env props:

```sh
export bintrayUser=***
export bintrayKey=***
```

### 2. Test the upload process (this doesn't actually upload anything to Bintray):
```sh
./gradlew clean build generatePomFileForMavenPublication bintrayUpload -PbintrayUser=$bintrayUser -PbintrayKey=$bintrayKey -PdryRun=true
```

### 3. Perform the upload & deploy to Bintray:

```sh
./gradlew clean build generatePomFileForMavenPublication bintrayUpload -PbintrayUser=$bintrayUser -PbintrayKey=$bintrayKey
```