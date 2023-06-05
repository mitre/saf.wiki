If you want to test an unreleased version of HDF Converters on the SAF CLI, follow these steps:

## Run `git clone` for `mitre/heimdall2` and `mitre/saf` repos
If you already have a copy of `mitre/heimdall2` and `mitre/saf`, please keep track of the file paths for a future step.

Otherwise, clone local copies of both the `mitre/heimdall2` repository (which is a mono-repo including the `hdf-converters` repo) and the `mitre/saf` repository. This can be done by using the git clone command like so:

`git clone --branch <tag> <repo>`

where \<tag\> is the name of the branch and \<repo\> is the link to the repository (either SSH or HTTPS). For example, to clone the master branch of `heimdall2`:

```bash
git clone --branch master https://github.com/mitre/heimdall2.git
```

## Install local HDF Converters into the local SAF CLI
To configure the local `saf` repository to use the local version of `hdf-converters`, navigate to the `saf` repository in the terminal and run the following commands in order to package `hdf-converters` for use in the SAF CLI.

```bash
git switch <saf-branch-name>
npm install
npm run pack-hdf-converters --branch=<heimdall-branch-name> --heimdall=<path-to-heimdall>
```
where \<saf-branch-name\> is the desired branch of `saf` you wish to use, \<heimdall-branch-name\> is the desired branch of `heimdall2` you wish to use, and \<path-to-heimdall\> is either the absolute or relative path to your local `heimdall2` repository.

**Defaults:** 
1. If the `git switch` command is not run, the current branch of the SAF CLI is used.
2. If the `heimdall2` branch name is not given (`--branch=<heimdall-branch-name>`), the `master` branch is used.
3. If the path for `heimdall2` (`--heimdall=<path-to-heimdall>`) is not provided, the command will look for a directory called `heimdall2` at the same level as the `saf` repository by default. See the example file tree below.

```
Repositories
├── heimdall2
│   └── ...
└── saf
    └── ...
```

## Testing with the SAF CLI
To run/test your commands and converters use `npm run dev -- <saf-cli-command>`. For example:

```bash
npm run dev -- convert burpsuite2hdf -i dummy/file.xml -o dummy/output.json
```
If this command does not work, Build the SAF-CLI locally and run convert command by first running `npm run prepack`. This will build and create the `bin` directory at root.  Then run `./bin/run convert <converter> -i <path-to-file> -o <path-to-output>.json`
```bash
./bin/run convert burpsuite2hdf - dummy/file.xml - dummy/output.json`
```