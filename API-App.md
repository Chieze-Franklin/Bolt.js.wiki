#Introduction
This is a description of the API exposed by the Bolt server for interacting with apps.

The following endpoints are described here:
* [POST: /api/app/get](#post-apiappget)
* [POST: /api/app/reg](#post-apiappreg)
* [POST: /api/app/start](#post-apiappstart)
* [POST: /api/app/stop](#post-apiappstop)
* [GET: /api/app-info/:app](#get-apiapp-infoapp)

## POST: /api/app/get
Installs an app from an online repository (current only npm is supported).  
This endpoint is still experimental.

## POST: /api/app/reg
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

## POST: /api/app/start
Starts the server of the app with the specified name.

###request
A standard [Bolt request](bolt-request).
<pre>
{
	"app" : String //the name of the app to start
}
</pre>

###response
* If the app is found, the <code>code</code> field of the response should be <code>0</code> and the <code>body</code> field of the response should hold a [context object](objects#context).
	* To know if a server was started for the app, check if their is a defined <code>port</code> field for the context object.
	* To know if a server was started on another process, check if their is a defined <code>pid</code> field for the context object.
* If the app is not found, the <code>code</code> field of the response should not be <code>0</code> and the <code>error</code> field of the response should hold an [error object](objects#error).

###security
A check is made to see if the current user has the right to start an app. For startup apps, no such check is made.

###note
Calling this endpoint multiple times for a particular app does not start multiple servers for it; if an app's server is already running a new one will <b>not</b> be started.

## POST: /api/app/stop
Stops the server of the app with the specified name.

###request
A standard [Bolt request](bolt-request).
<pre>
{
	"app" : String //the name of the app to stop
}
</pre>

###response
* If the app is found to be running, the <code>code</code> field of the response should be <code>0</code> and the <code>body</code> field of the response should hold a [context object](objects#context).
* If the app is not found to be running, the <code>code</code> field of the response should not be <code>0</code> and the <code>error</code> field of the response should hold an [error object](objects#error).

###security
A check is made to see if the current user has the right to stop an app. For startup apps, no such check is made.  
This is the same check made when starting an app. The rationale is that you should be able to stop only apps you have the right to start.

###note
Although this may change, currently, trying to stop an app that is not running may return a [Bolt response](bolt-response) with [response code](bolt-response-codes) <code>420</code>. Code <code>420</code> means the port on which an app should be running cannot be found. The rationale is that you can only stop apps running on ports, so trying to stop an app that is not running (for which no port can be found) will result in an error with code <code>420</code>.

## GET: /api/app-info/:app
Gets the app info of the app with the specified name.

###response
* If the app is found, the <code>code</code> field of the response should be <code>0</code> and the <code>body</code> field of the response should hold an [app object](objects#app).
* If the app is not found, the <code>code</code> field of the response should not be <code>0</code> and the <code>error</code> field of the response should hold an [error object](objects#error).