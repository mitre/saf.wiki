# Cloning
To test an unreleased mapper from Heimdall2, first clone local copies of both the `mitre/heimdall2` repository and the `mitre/saf` repository. This can be done by using the git clone command like so:

`git clone --branch <tag> <repo>`

where <tag> is the name of the branch and <repo> is the link to the repository (either SSH or HTTPS). 

# Installing local hdf-converters on the SAF CLI
To configure the local `saf` repository to use the local version of `heimdall2` cloned in the previous step, first navigate to the `mitre/saf` repository on command line. Then run an `npm install` and the `pack-hdf-converters` script like so:

```bash
npm install
npm run pack-hdf-converters --branch=<branch-name> --heimdall=<path-to-heimdall>
```
where <branch-name> is the desired branch of heimdall2 you wish to use and <path-to-heimdall> is the path to your local `heimdall2` repository on your machine. Note that if the path is not provided, the command will look for the `heimdall2` repository in the same directory as the `saf` repository by default. 

# Running and testing on the SAF CLI
After the execution of the `pack-hdf-converters` script, there are two ways you can run/test your commands and converters. This can be achieved through either the `yarn dev` or `npm run dev` commands. For example:

```bash
yarn dev convert burpsuite2hdf -i dummy/file.xml -o dummy/output.json
```