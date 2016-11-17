# Introduction
This document describes the *schemata* of objects that occur regularly in the Bolt system.

## app
This object represents information about an app. It is returned primarily by the Bolt endpoint [/api/app-info](API-App#get-apiapp-infoapp).

### schema
<pre>
{
    name: String, //package name
    path: String, //the path to the folder containing the *package.json*, relative to the *node_modules* folder
    title: String, //the user-friendly title for the app
    main: String, //the file containing ther server
    description: String,
    files: Object, //object holder file names and paths exposed by the app
    icon: String, //app icon
    index: String, //the index endpoint for the UI of the app
    ini: String, //Bolt will send Bolt config info to this endpoint when the app starts; formerly 'init' but changed to 'ini' to avoid internal conflicts with mongoose
    install: String, //called when the app installs
    package: Object, //the entire package.json for this app at the time of installation
    startup: Boolean, //if true, Bolt runs this app after it boots up
    tags: [String], //a collection of labels with which this app can be searched for
    version: String
}
</pre>

## context
This object represents information about the environment in which an app is running. It is returned primarily by the Bolt endpoint [/api/app-start](API-App#post-apiappstart).

### schema
It holds its [app object](#app) in the <code>app</code> field.
<pre>
{
    app: Object, //the app running in this context
    name: String, //same as app.name
    path: String, //same as app.path
    pid: Number, //the process ID of the process in which the app is running
    port: Number, //the port on which the app's server is running
    host: String //the host on which the app's server is running
}
</pre>

## error
No schema for error objects yet.

## user
This object represents a user. It is returned by Bolt endpoints like [/api/user](API-User#get-user) and [/api/users](API-User#get-users).

### schema
<pre>
{
    isBlocked: Boolean, //a value to determine if the user has been blocked from accessing Bolt
    username: String, //the username of the user
    visits: Number //the number of times the user has logged into into Bolt
}
</pre>

## user-role
This object represents a user-role association. It is returned by Bolt endpoints like [/api/user-role/add](API-AC#post-apiuser-roleadd).

### schema
<pre>
{
    role: String, //the name of the role
    role_id: ObjectId, //the ID of the role
    user: String, //the username of the user
    user_id: ObjectId, //the ID of the user
}
</pre>