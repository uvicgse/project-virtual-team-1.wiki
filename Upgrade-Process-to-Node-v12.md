## Instructions
1. Uninstall current version of node and nvm
1. Install Python 2.7 (Make sure 3 is disabled)
1. Install the latest version of [node](https://nodejs.org/en/) (tested with 10.15.3 and 12.3.1)
   1. Make sure to install the optional build tools when prompted
1. Run npm install
1. Things should run as usual
   1. If you want to verify your install run `process.versions.electron` in the console, should return 5.0.0

If you add a new package run 
.\node_modules\.bin\electron-rebuild.cmd (for Windows) 
$(npm bin)/electron-rebuild (for Mac)

Note: 
* On windows some people may have an issue while running npm install (nodegit not installing). Use the following command as admin:
```npm install --global --production windows-build-tools```
* probably need to get a fresh copy of repo and then run npm install after this.