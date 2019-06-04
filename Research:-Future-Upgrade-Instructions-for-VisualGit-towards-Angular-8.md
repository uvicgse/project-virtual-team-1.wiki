Angular recommends not to upgrade across multiple major versions. The current project is built on Angular 2.0.0-rc.1 with the next major version as Angular 4. The following describes general and project-specific upgrade steps for VisualGit.

## General Update Steps
Angular.io offers a guide for general steps required to upgrade Angular applications. It can be found at https://angular.io/guide/upgrade.

***

## Project Specific Upgrade Steps
Before Updating:

### Remove Jquery
Angular supports all of jqueries functionality natively and much better through data binding. More recent versions of Angular do not play well with jquery so it should be removed. This would involve setting up proper data binding wherever jquery is used.
### Separate Node modules from Angular modules 
Later versions of angular do not support running node modules client side. The node modules need to be installed separately.
### Refactor scripts in /misc into services
Angular likes all major business logic to run in services so it can do proper dependency injection. This would involve moving all functions that don’t use NodeJS modules into services.
### Refactor rest of scripts to main renderer thread
Any logic requiring NodeJS needs to run in the “main” thread in electron. This would involve setting up these processes and the IPC events to communicate between the main and renderer thread.
### Refactor Router.js to use the Angular router
Currently the app is using a variety of javascript commands to show and hide the various components. Angular supports this natively through it's router, using it would make the app less memory intensive and allow us to role protect components in the future if necessary. 
### Bring remaining files up to typescript standards
A portion of the project’s files are written in javascript, these would need to be ported to typescript to make sure the project builds.

***
**During the Update:**
### Install appropriate Angular packages
Install the desired angular packages
### Set up app module and dependency injection
To properly handle dependency injection, app module will need to be created and the proper providers/declarations be set-up
### Refactor project structure 
_(Not required)_ The projects file structure greatly differs from the setup of later versions of angular projects, this should be brought in line so auto-generated paths do not need to be changed
### Setup Electron bootstrapping
The electron bootstrapping needs to point to the built version of the app in “dist”
### Add necessary new files
Polyfills, various typescript files and CLI configuration files need to be added to the project. Systemjs files should be removed
### Change build script
Change the build script in package.json to “ng build --prod & electron index.js”
