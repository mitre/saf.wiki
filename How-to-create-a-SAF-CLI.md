This page provides the methodology of creating a SAF Command Line Interface (CLI). It provides the framework used for all future SAF CLI development.

## Setup the development environment
* Create a new branch from the `main` in the [SAF GitHub repository](https://github.com/mitre/saf)
* Clone the newly created branch `git clone -b <new_branch_name> git@github.com:mitre/saf.git`
* Install the necessary dependencies either via `npm` or `brew` - `npm install` or `brew install`
  *  Execute the command from the root directory where the branch was cloned locally

## SAF CLI directory structure
The SAF source code directory structure is comprised of multiple directories, each containing specific content (code, scripts, documents, tests, etc.)
