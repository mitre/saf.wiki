* Make sure you're on the most recent commit on the SAF CLI
* Bump the version number in package.json
* Run npm install
* Commit this change, associate a tag with the commit
* Watch the Github actions workflow for Windows/Linux/macOS builds, download the artifacts
* Associate the tags with the drafted release (include "## What's New" in the description)
* Attach artifacts from Actions
* Wait for push-to-npm on release to complete
* Update the SAF Github Action Dependency
* Update tarball in https://github.com/mitre/homebrew-saf to reflect proper version
* Update "sha256" hash in https://github.com/mitre/homebrew-saf