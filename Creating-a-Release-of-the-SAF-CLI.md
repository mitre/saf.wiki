* Make sure you're on the most recent commit on the SAF CLI
* Bump the version number in package.json (probably a good idea to up the version of any of the monorepo dependencies in here as well)
* Run npm install
* Commit this change, associate a tag with the commit, and push them up
  - `git commit --signoff -m "[version]"`
  - `git tag -a -m "" [version]`
  - `git push --atomic origin main [version]`
* Watch the Github actions workflow for Windows/Linux/macOS builds, download and rename the artifacts
  - `saf-v[version]-amd64.deb, saf-v[version]-arm64.pkg, saf-v[version]-armel.deb`
  - `saf-v[version]-x64.exe, saf-v[version]-x64.pkg, saf-v[version]-x86.exe`
* Associate the tags with the drafted release (include "## What's New" in the description)
* Attach the aforementioned, renamed artifacts to the draft release
* Publish release
* Wait for push-to-npm on release to complete
* Update the SAF Github Action Dependency
  - [SAF Action Release](https://github.com/mitre/saf_action/wiki/How-to-create-a-SAF-Action-Release)
* Update the Homebrew Formula at https://github.com/mitre/homebrew-saf
  - Go to that repo and open the formula for editing
  - Bump the version number in the url
  - `wget` that url (which points to a tgz file) and get its sha:
  ```
  example
  $ wget https://registry.npmjs.org/@mitre/saf/-/saf-1.1.14.tgz
  ...wget output...
  $ openssl sha256 < saf-1.1.14.tgz
  d42e380dead3c3634b0627b90e2385a2fe8b9f8c357134263cb15ce7089ca7e5
  ```
  - Replace the sha with the new one
  - Commit and push
  - (This process is currently in the works of being automated)