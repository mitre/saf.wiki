This page provides the methodology of creating a SAF Command Line Interface (CLI). It provides the framework used for all future SAF CLI development.

## Setup the development environment
* Create a new branch from the `main` in the [SAF GitHub repository](https://github.com/mitre/saf)
* Clone the newly created branch `git clone -b <new_branch_name> git@github.com:mitre/saf.git`
* Install the necessary dependencies either via `npm` or `brew` - `npm install` or `brew install`
  *  Execute the command from the root directory where the branch was cloned locally

## SAF CLI directory structure
The SAF source code directory structure is comprised of multiple directories, each containing specific content (code, scripts, documents, tests, etc.)

<img align="left" width="150" height="425" src="https://github.com/user-attachments/assets/5aa67841-1589-4f6d-b699-2f5a04616a05">

- saf - this is the root directory
- .git - contains all the information that is necessary for the project in version control and all the information about commits, remote repository, etc
- .github - used to place GitHub related stuff inside it such workflows, formatting, etc
- .vscode - holds the VS Code editor configuration content
- bin - contains the runtime commands for node.js
- docs - contains eMASSer documentation 
- lib - contains the compiled JavaScript files. This folder is created by the TypeScript Compiler (tsc) command. On the SAF CLI this command is scripted as `npm run prepack` command which will execute based on what OS it is running (win or mac)
- node_modules - contains all of the application supporting resources, created when the `npn install` command is executed
- src - this folder contains all of the SAF CLI commands, it is organized by capabilities
- test - contains all of the automated tests used to verify available capabilities

### New SAF CLI commands
New SAF CLI commands should be added to the `src -> commands` directory inside a directory that indicates what the command is to accomplish. For example, if we are to add commands that connects to other systems like tenable.sc or splunk, we could create a folder inside the `src -> commands` folder and call it interfaces, or a single directory for each interface, like tenable and splunk
```
Example:
  src            or         src           or         src
    └─ commands               └─ commands             └─ commands
             └─ tenable                └─ splunk              └─ interfaces
                                                                         ├─ tenable 
                                                                         └─ splunk

```
The objective is to keep the like commands grouped together.

## [OCLIF Configuration](https://oclif.io/docs/configuring_your_cli/)
The `oclif` behavior is configured inside the SAF CLI package.json under the `oclif` section. If the CLI being created does not belong to one of the available topics (oclif -> topics) a new topic needs to be added to the `oclif` section. See [Topics](https://oclif.io/docs/topics) for more information on how to.

## SAF CLI Template
The following code can be used as a starter template
```
import {Flags} from '@oclif/core';
import {BaseCommand} from '../../baseCommand'

export default class MYCLI extends BaseCommand<typeof MYCLI> {
    static description = 'Describe what the CLI does - short and to the point'

    // Note: the BaseCommand abstract class implements the log level and interactive flags
    static flags = {
      input: Flags.string({char: 'i', required: false, exclusive: ['interactive'], description: '(required if not --interactive) The Input file'}),
      output: Flags.string({char: 'o', required: false, exclusive: ['interactive'], description: '(required if not --interactive) The Output file'}),
    }

    // Note the config.bin (translates to saf), the <%= command.id %> (translates to command to include package)
    static readonly examples = [
      '<%= config.bin %> <%= command.id %> -i the_input_file -o the_out_put_file',
      '<%= config.bin %> <%= command.id %> --interactive',
    ]

    async run(): Promise<any> {
      const {flags} = await this.parse(MYCLI)
      // Implement the CLI code here
    }
}
```
## CLI Interactive Template
[WPI]
## CLI Supporting Functions
[WPI]
