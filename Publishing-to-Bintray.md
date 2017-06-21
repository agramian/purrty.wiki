The following command will publish all of the artifacts to Bintray as drafts which must then be submitted for publishing to jCenter through the Bintray web ui.

```
# Set your Bintray user ID below
export BINTRAY_USER="agramian"
export BINTRAY_API_KEY="YOUR_BINTRAY_API_KEY_HERE"
./gradlew: clean library:prepareArtifacts :library:bintrayUploadAll
```
