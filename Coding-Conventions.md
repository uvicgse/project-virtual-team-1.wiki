# Error Handling 

I am hoping everyone knows basic try-catch in javascript similar to java. if not read this -> [Link](https://basarat.gitbooks.io/typescript/docs/types/exceptions.html)

First, let us see how we want to do error handling during .then() chain and then anyone wants to deep dive go head.

![ErrorHandling](https://github.com/Unimax/studentcorner/blob/master/errorHandling.JPG)

try this code in you console -> [sampleCode](https://github.com/Unimax/studentcorner/blob/master/errorHandling.js) 

## Now some details : (for simplicity assume deferred means the same as a promise if you don't know anything read this -> [Link](https://stackoverflow.com/questions/6801283/what-are-the-differences-between-deferred-promise-and-future-in-javascript))

* So we have `deferred.then( doneCallback, failCallback )` wanna read more? [Link](https://api.jquery.com/deferred.then/)
  which is equivalent to  `deferred.done( doneCallback ).fail( failCallback )`

That is why some places in the code you will see

![eh2](https://github.com/Unimax/studentcorner/blob/master/errorHandling2.JPG)

Note: this catch/failCallback will work for the .open(repo) function in the above example, not the code you write as a successCallback.

**We can do this. but, let us choose not to this way!!!!**

But we mostly use `deferred.then( func )` everywhere

* Another thing is `.done()` don't have a `failCallBack` wanna read more? [Link](http://api.jquery.com/deferred.done/)

So, we can do this too `.then().done().done().then().then().done().then() ….etc`
	
**But, let us choose not to do this way!!!**

* Finally, `deferred.catch( func )` is an alias to `deferred.then( null, func `) [Link](https://api.jquery.com/deferred.catch/)
	
	So, we are only using `.then()` everywhere. We don't even need to use `.done()` and `.catch()`. But these function make code more readable. Lastly a usecase like .`then().catch().then().catch()` is fair if you want do error handling for each then() operation.

more on the same topic : [stackoverflow](https://stackoverflow.com/questions/5436327/jquery-deferreds-and-promises-then-vs-done)
