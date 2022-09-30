* Make sure you're on the most recent commit on the SAF CLI
* Bump the version number in package.json
* Run npm install
* Commit this change, associate a tag with the commit
* Watch the Github actions workflow for Windows/Linux/macOS builds, download the artifacts
  - `saf-v[version]-amd64.deb, saf-v[version]-arm64.pkg, saf-v[version]-armel.deb`
  - `saf-v[version]-x64.exe, saf-v[version]-x64.pkg, saf-v[version]-x86.exe`
* Associate the tags with the drafted release (include "## What's New" in the description)
* Attach artifacts from Actions
  - Files listed in step above (download the artifacts)
* Publish release
* Wait for push-to-npm on release to complete
* Update the SAF Github Action Dependency
  - [SAF Action Release](https://github.com/mitre/saf_action/wiki/How-to-create-a-SAF-Action-Release)
* Update tarball in https://github.com/mitre/homebrew-saf to reflect proper version
  - Update the file `saf-cli.rb` variable `url` (This has been automated - once verified we can remove this step)
* Update "sha256" hash in https://github.com/mitre/homebrew-saf
  - Update the file `saf-cli.rb` variable `sha256` (This has been automated - once verified we can remove this step)