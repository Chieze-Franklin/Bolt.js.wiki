# Introduction
This document describes the *schemata* of objects that occur regularly in the Bolt system.

## app-info
This object represents information about an app. It is returned primarily by the Bolt endpoint [/app-info](API#get-app-infoapp).

### schema
<pre>
{
    name: String, //the name of the app
    path: String, //the location of the app relative to the node_modules folder of Bolt
    appInfo: {
        name: String, //package name
        version: String, //package version
        description: String, //package description
        main: String, //package main
        bolt_main: String, //Bolt main
        bolt_icon: String, //Bolt icon
        bolt_index: String, //the index endpoint for the UI of the app
        bolt_init: String, //Bolt will send Bolt config info to this endpoint when the app starts
        bolt_startup: Boolean, //if true, Bolt runs this app after it boots up
        bolt_tags: Array<String> //a collection of labels with which this app can be identified
    }
}
</pre>

## app-start
This object represents information about an app that is running. It is returned primarily by the Bolt endpoint [/app-start](API#get-app-startapp).

### schema
The schema here is identical to that of an [app-info object](#app-info), with the addition of the following possibly-undefined fields:
<pre>
{
    pid: Number, //the process ID of the process in which the app is running
    port: Number //the port on which the app's server is running
}
</pre>

## error
No schema for error objects yet.

## user
This object represents a user. It is returned by Bolt endpoints like [/user](API-User#get-user) and [/users](API-User#get-users).

### schema
<pre>
{
    blocked: Boolean, //a value to determine if the user has been blocked from accessing Bolt
    username: String, //the username of the user
    visits: Number //the number of times the user has logged into into Bolt
}
</pre>

## user-role
This object represents a user-role association. It is returned by Bolt endpoints like [/user-role/add](API-AC#post-user-roleadd).

### schema
<pre>
{
    role: String, //the name of the role
    role_id: ObjectId, //the ID of the role
    user: String, //the username of the user
    user_id: ObjectId, //the ID of the user
}
</pre>