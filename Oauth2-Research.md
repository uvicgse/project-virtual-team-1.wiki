## Useful Resources
* [Github API](https://developer.github.com/v3)
* [Github API-NewAuthorization](https://developer.github.com/v3/oauth_authorizations/#create-a-new-authorization)
* [Github - Building Oauth Apps](https://developer.github.com/apps/building-oauth-apps/authorizing-oauth-apps/#non-web-application-flow)
* [Octonode](https://github.com/pksunkara/octonode)
* [Nodegit API](https://www.nodegit.org)
* [Electron Oath2 Tutorial](https://medium.com/linagora-engineering/using-oauth-in-an-electron-application-abb0376c2ae0)
* [Using OAuth with Git](https://github.blog/2012-09-21-easier-builds-and-deployments-using-git-over-https-and-oauth/#using-oauth-with-git)

## Authentication Flow
1. The electron-oauth2 package is imported and used to reduce code clutter.
1. An Oauth configuration object is initialized in `app/misc/authenticate.ts`.
    * This is where clientSecret and clientID are set from the Github application.
1. The githubOauth const is initialized for triggering Oauth throughout the application.
1. `authenticateUser(callback)`, can then be called from anywhere in the application. 
1. The user will be presented with a window, prompting them to login to their Github account, and authorize this application to access certain resources on their account. 
1. If the user accepts, then the access token is returned to `authenticateUser` function as promise.
1. The token is then stored to the file system and used to initialize the instance of `octonode`.
1. 

## Setting up With Github Application
1. The application must be authorized with Github, [here](https://github.com/settings/applications/new)
	* a client Id, and client secret are provided once the application is created. These values must be stored in the `app/misc/authenticate.ts` file, inside the `OauthConfig` object.
    ```ts
    const OauthConfig = {
      clientId: 'CLIENT_ID',
      clientSecret: 'CLIENT_SECRET',
      authorizationUrl: 'https://github.com/login/oauth/authorize',
      tokenUrl: 'https://github.com/login/oauth/access_token',
      useBasicAuthorizationHeader: false,
      redirectUri: 'http://localhost'
    }
    ```

2. Calls using octonode are otherwise the same, but using the client ID/secret instead of username/password during initial authentication:

    ```ts
    var client = github.client({
      id: 'CLIENT_ID',
      secret: 'CLIENT_SECRET'
    });
    ```
    ```ts
    github.auth.config({
      id: 'CLIENT_ID',
      secret: 'CLIENT_SECRET'
    }).login({"scopes": loginScopes, "note": Math.random().toString()}, callback_function);
    ```
3. Calls using NodeGit are the same, except that the username is set to the OAuth token obtained for the session, and the password is left blank (or, alternatively, set to `x-oauth-basic`)


## Todo
* Create [new application]('https://github.com/settings/applications/new') under Visual Git account.
* Implement access token into `nodegit` package.
* Securely store client ID and secret.

## Done
* Write function to present user with Oauth login, and acquire access token.
	* `authenticateUser(callback)`
* Write functions for storing and retrieving access token from file system.
	* `encryptAccessToken(accessToken)`
	* `getAccessToken()`
* Write function to trigger Oauth flow in authentication component.
	* `authenticateGithub()`

## Must be Done
1. ~~(feat) Create Function for Logging in With Saved Token~~(DP)
1. (bug) Replace Git.Cred with Actual Values Instead of Empty Strings(NN)
1. ~~(feat) Implement Oauth Window to Appear When User Signs in After Auth Page(NN)~~
1. ~~(bug) Fix Mac Trying to Login With Oauth After Having Already Authenticated the App Before~~(DP)
1. (misc) Create Config File to Keep Oauth App Variables From Being Pushed to the Remote Repo(DP/NN)
1. (misc) ~~Fix Security Warning in Console~~ (Probably Cannot be Fixed...)
1. (bug) ~~Display Username Throwing error~~(DP)
1. (bug) ~~getUsername() Throwing error~~(DP)
1. (bug) Update Sign Out to Remove `data.json`(DP/NN)
1. (bug) Remove Sign Out Button (Maybe we can use, revoke token...?)

