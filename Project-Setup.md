IF YOU HAVE ALREADY CLONED THE REPO, DELETE THE FOLDER ON YOUR COMPUTER. YOU SHOULD FOLLOW THESE INSTRUCTIONS WHICH MAKE YOU CLONE IT AGAIN - JUST DO IT TO BE SAFE.

Download and install npm and node from [here](https://nodejs.org/en/)

The installer will ask if you want to install other optional build tools like python 2, click yes.

Check your version with `node -v`, project has been tested with 10.15.3 and 12.3.1

Log into GitHub and find the project-seed repo, uvicgse/project-virtual-team-1

Clone the repo by clicking “Clone or Download” and copy the link (use SSH if you have SSH working on your computer (you’ll know if you’ve setup SSH before. If you want to set it up, Google it, we won’t go over that here), otherwise use the HTTPS link.

Open your git terminal and type “git clone ” It’s gonna clone now Ok when it’s one, cd into the repo folder

`cd project-seed`

Run `npm install`

(Run `npm install typescript-compiler` - should run within npm install)

Run `npm start` (Windows) or `npm run macstart` (Mac)

When the application runs, the sign-in page will show. Type in your GitHub credentials to see if it signs you in. 

If you end up having troubles with running `npm install` an alternative is using yarn.
1. Install yarn by following the steps [here](https://yarnpkg.com/en/docs/install#windows-stable)
1. Delete your node modules folder and your package lock file
1. Run `yarn install`
1. Run either `yarn start` or `npm start`
1. When committing changes make sure to not commit your package lock file
