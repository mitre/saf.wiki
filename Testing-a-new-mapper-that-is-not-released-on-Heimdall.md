# Cloning
To test an unreleased mapper from Heimdall2, first clone local copies of both the `mitre/heimdall2` repository and the `mitre/saf` repository. This can be done by using the git clone command like so:

`git clone --branch <tag> <repo>`

where \<tag\> is the name of the branch and \<repo\> is the link to the repository (either SSH or HTTPS). 

# Using local hdf-converters on the SAF CLI
To configure the local `saf` repository to use the local version of `heimdall2` cloned in the previous step, navigate to the `saf` repository on a terminal. On the terminal, run the following commands:

```bash
npm install
npm run pack-hdf-converters --branch=<branch-name> --heimdall=<path-to-heimdall>
```
where \<branch-name\> is the desired branch of heimdall2 you wish to use and \<path-to-heimdall\> is the path to your local `heimdall2` repository.

**Notes:** 
1. If the branch name is not given (--branch=\<branch-name\>), the `main` branch is used.
2. If the path for heimdall (--heimdall=\<path-to-heimdall\>) is not provided, the command will look for the `heimdall2` repository in the same directory as the `saf` repository by default. 

# Running and testing on the SAF CLI
After the execution of the `pack-hdf-converters` script, there are two ways you can run/test your commands and converters. This can be achieved utilizing through either `yarn dev` or `npm run dev` commands. For example:

```bash
yarn dev convert burpsuite2hdf -i dummy/file.xml -o dummy/output.json
```
or
```bash
npm run dev convert burpsuite2hdf -i dummy/file.xml -o dummy/output.json
```