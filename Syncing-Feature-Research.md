## Useful Resources
i. https://help.github.com/en/articles/configuring-a-remote-for-a-fork  
ii. https://help.github.com/en/articles/syncing-a-fork  
iii. https://www.nodegit.org/api/remote/  
iv. https://www.nodegit.org/api/branch/  
v. https://www.nodegit.org/api/repository/  

## Decomposition
This issue has been decomposed into two separate issues. The basic flow of each will look like this
### Adding the remote upstream repository [#95](https://github.com/uvicgse/project-virtual-team-1/issues/95)
1. The user clicks on the "Remote" button
2. A prompt asks the user to enter the address of the remote repository
3. The address is saved using nodegit's Remote API (either [[iii](https://www.nodegit.org/api/remote/)] or [[iv](https://www.nodegit.org/api/branch/)] not sure yet)
```javascript
var result = Remote.setUrl(repo, remote, url);
```
```javascript
Branch.setUpstream(branch, upstream_name).then(function(result) {
  // Use result
});
```

The user should get some type of verification that the upstream has been set. The upstream repository will be retrieved with [iv](https://www.nodegit.org/api/branch/)
```javascript
Branch.upstream(branch).then(function(reference) {
  // Use reference
});
```
and shown to the user for verification.
### Syncing from the remote upstream repository [#96](https://github.com/uvicgse/project-virtual-team-1/issues/96)
1. The user clicks the sync button
2. Nodegit does a fetch from the upstream repository. Commits to `master` will be stored in a local branch, `upstream/master` [[iii](https://www.nodegit.org/api/remote/)]
```javascript
remote.fetch(refSpecs, opts, message, callback).then(function(number) {
  // Use number
});
```
3. Checkout the fork's local `master` branch [[v](https://www.nodegit.org/api/repository/)]
```javascript
repository.checkoutBranch(branch, opts).then(function() {
  // method complete});
```
4. Merge the changes from `upstream/master` into the local `master` branch [[v](https://www.nodegit.org/api/repository/)]
```javascript
repository.mergeBranches(to, from, signature, mergePreference, mergeOptions).then(function(oid) {
  // Use oid
});
```
**note: merge conflicts will probably need to be handled here**
## To Do
* Allow the user to edit the address of the remote upstream repository
* Allow the user to view the origin and remote
* Error handling (invalid upstream address, merge conflicts??)

## Done
* Buttons created in branch issue-95-remote  
![](https://i.ibb.co/kDz9c8m/Screen-Shot-2019-06-04-at-10-45-31-PM.png)
