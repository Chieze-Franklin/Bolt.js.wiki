#Introduction
This is a description of the API exposed by the Bolt server for interacting with apps.

The following endpoints are described here:
* [POST: /app-get](#post-app-get)
* [GET: /app-info/:app](#get-app-infoapp)
* [POST: /app-reg](#post-app-reg)
* [GET: /app-start/:app](#get-app-startapp)

## POST: /app-get
Installs an app from an online repository (current only npm is supported).  
This endpoint is still experimental.

## GET: /app-info/:app
Gets the app info of the app with the specified name.

###response
* If the app is found, the <code>code</code> field of the response should be <code>0</code> and the <code>body</code> field of the response should hold an [app object](objects#app).
* If the app is not found, the <code>code</code> field of the response should not be <code>0</code> and the <code>error</code> field of the response should hold an [error object](objects#error).

## POST: /app-reg
Installs an app from an local repository (current only the node_modules folder is supported).

###request
A standard [Bolt request](bolt-request).
<pre>
{
	"path" : String //the path of the folder contain the *package.json*, relative to the *node_modules* folder
}
</pre>

###response
* If the app installed successfully, the <code>code</code> field of the response should be <code>0</code> and the <code>body</code> field of the response should hold an [app object](objects#app).
* If the app did not install successfully, the <code>code</code> field of the response should not be <code>0</code> and the <code>error</code> field of the response should hold an [error object](objects#error).

###security
Any app can send a request to this endpoint provided:
* The user has granted the app [permission to perform an installation](user-permissions#action.install).
* The user has administrative privileges.

## GET: /app-start/:app
Starts the server of the app with the specified name.

###response
* If the app is found, the <code>code</code> field of the response should be <code>0</code> and the <code>body</code> field of the response should hold a [context object](objects#context).
* If the app is not found, the <code>code</code> field of the response should not be <code>0</code> and the <code>error</code> field of the response should hold an [error object](objects#error).

###security
A check is made to see if the current user has the right to start an app. For startup apps, no such check is made.

###note
Calling this endpoint multiple times for a particular app does not start multiple servers for it. If an app's server is already running then a new one will not be started.