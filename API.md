#Introduction
This is a description of the API exposed by the Bolt server. Most of the responses returned are [Bolt responses](bolt-response), and all Bolt responses contain [status codes](bolt-status-codes).

The endpoint notation used here is that of [Express](http://expressjs.com/).

For the JavaScript client API, see [here](javascript-api).

The following endpoints are described here:
* [GET: /](#get-)
* [GET: /app/:app](#get-appapp)
* [GET: /app-info/:app](#get-app-infoapp)
* [GET: /app-start/:app](#get-app-startapp)
* [GET: /users](#get-users)

## GET: /
This is the only UI endpoint exposed by the Bolt server. It is not to be called by apps running on Bolt but is to handle the beginning of a user's interaction with Bolt. This is the endpoint that determines which of the [index](views#index), [login](views#login), [setup](views#setup) views is to be shown.

###response
Response is a HTML page that may contain template information that is processed by an engine like handlebars.

## GET: /app/:app
This runs the app with the specified name (using default options).

###response
* If the app is found, the <code>status</code> field of the response should be <code>200</code> and:
    * If the app has a server, the response redirects to the app's <code>bolt_index</code> endpoint (specified in the app's package.json) after the server is started.
    * If the app has no server a response with no <code>body</code> is returned.
* If the app is not found, the <code>status</code> field of the response should not be <code>200</code> and the <code>error</code> field of the response should hold an [error object](objects#error).

## GET: /app-info/:app
Gets the app info of the app with the specified name.

###response
* If the app is found, the <code>status</code> field of the response should be <code>200</code> and the <code>body</code> field of the response should hold an [app-info object](objects#app-info).
* If the app is not found, the <code>status</code> field of the response should not be <code>200</code> and the <code>error</code> field of the response should hold an [error object](objects#error).

## GET: /app-start/:app
Starts the server of the app with the specified name.

###response
* If the app is found, the <code>status</code> field of the response should be <code>200</code> and the <code>body</code> field of the response should hold an [app-start object](objects#app-start).
* If the app is not found, the <code>status</code> field of the response should not be <code>200</code> and the <code>error</code> field of the response should hold an [error object](objects#error).

###security
A check is made to see if the current user has the right to start an app. For startup apps, no such check is made.

###note
Calling this endpoint multiple times for a particular app does not start multiple servers for it. If an app's server is already running then a new one will not be started.

## GET: /users
Returns an array of all registered users.

###response
* If no error occurs, the <code>status</code> field of the response should be <code>200</code> and the <code>body</code> field of the response should hold an array of [user objects](objects#user).
* If an error occurs, the <code>status</code> field of the response should not be <code>200</code> and the <code>error</code> field of the response should hold an [error object](objects#error).

###note
This collection is expected to be empty on first launch of Bolt.