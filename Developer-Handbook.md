### Introduction

This manual is intended for programmers wishing to customize or extend KoBIT. Programmers wishing to extend or customize KoBIT are expected to know and understand the VueJs framework as well as object oriented and TypeScript design principles.

### Requirements

#### System Requirements

A developer PC with at least 16GB RAM (recommended 32GB RAM)

#### Developer Requirements

IDE IntelliJ or VSCode IDE

NPM Version: 8.15.0

Vue.js Version: ^2.6.11

Vuetify Version: ^2.2.25

Java Version JDK: 11.0.10

Springboot Version: 2.7.5

Maven Apache Version: 3.8.1

### Installation

#### Maven Installation

Set the environment variables for `MAVEN_HOME` to `C:\Program Files\apache-maven-3.8.1`

#### Node.js Installation

Add the environment variables in Path to `C:\Program Files\nodejs\`

Downgrade to the correct npm version: `npm install -g npm@8.15.0`


#### Frontend Vue.js Kickstarter-GUI

Project setup

`npm install`

Compiles and hot-reloads for development

`npm run serve`

Compiles and minifies for production

`npm run build`

Run your tests

`npm run test`

Lints and fixes files

`npm run lint`

Customize configuration
: See [Configuration Reference](https://cli.vuejs.org/config/).

### Rules When the Using the Repositories

#### Branching Rules

##### master is the main branch
* No one is allowed to push on it
* The goal of all feature or bug branches
* should always be able to become a release
* can be rolled out to the demo environment

##### release branches are used for the prod environment
* name follows the rule **release/Major.Minor **
* only from the master-branch a release-branch may be created
* release-branches are used to generate a version history

##### Development branches
* there are 2 different development tags: feature or bug - depending on the ticket
* name follows the rule: feature|bug/KOB-TicketNumber_TicketDescription
* after completion the branches are merged with a MR to the master

##### Hotfixes
* if it is necessary to create a system critical fix this type will be used
* hotfix branches follow the same naming scheme as feature and bug branches


#### Merge Rules

1. Code review by at least 1 other developer
2. Successful tests
3. No merge conflicts
4. Technical review by at least 1 other developer --> If it happens that only one developer is present, then merge can also be performed without code and technical review. In this case, the critical eye of the request creator is appealed to.