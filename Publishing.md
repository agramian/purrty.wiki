# Publishing to Maven Local

In order to publish to your local maven repository, run the following command:

```
./gradlew: library:prepareArtifacts :library:publishAllToMavenLocal
```

# Publishing to Bintray

The following command will publish all of the artifacts to Bintray as drafts which must then be submitted for publishing to jCenter through the Bintray web ui.

```
export BINTRAY_USER="agramian"
export BINTRAY_API_KEY="YOUR_BINTRAY_API_KEY_HERE"
./gradlew clean library:prepareArtifacts :library:bintrayUploadAll
```
