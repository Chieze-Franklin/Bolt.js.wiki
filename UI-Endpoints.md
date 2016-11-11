#Introduction
This is a description of the UI API exposed by the Bolt server.

The following endpoints are described here:
* [GET: /](#get-)
* [GET: /app/:app](#get-appapp)

## GET: /
This displays the [home](views#hoome), [login](views#login) views or [setup](views#setup) depending on certain criteria. See [Booting Up](booting-up).

###response
* If there are no registered users Bolt will assume this is a fresh deployment:
    * The [setup](views#setup) view is shown to guide the user in setting up the environment.
* If there are registered users Bolt will check for a current session (a logged-in user):
    * If there is no logged-in user the [login](views#login) view is shown.
    * If there is a logged-in user the [home](views#home) view is shown.

## GET: /app/:app
This starts the specified app and points the browser to the [index](package.json#index) of the app.

###response
* If the app is found:
    * If the app has a server, the response redirects to the app's [index](package.json#index) endpoint (specified in the app's package.json) after the server is started.
    * If the app has no server, the <code>/error</code> view is shown with the appropriate message.
* If the app is not found, the <code>/404</code> view is shown.
* If an error occurs while starting the app,  the <code>/error</code> view is shown with the appropriate message.