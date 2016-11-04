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
        bolt_tags: Array<String>, //a collection of labels with which this app can be identified
    }
}
</pre>

## error
No schema for error objects yet.