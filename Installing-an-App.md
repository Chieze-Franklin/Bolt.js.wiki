#Introduction

This document describes the processes involved in installing an app in the Bolt framework. You also see how to update and uninstall those apps.

There are two major steps involved in installing an app:
* [Downloading the app](#downloading-the-app)
* [Registering the app with Bolt](#registering-the-app-with-bolt)

## Downloading the app
This involves fetching the app from an online repository. Currently only npm is supported.  
The endpoint responsible for this is ['/api/app/get'](api-app#post-apiappget).  
After the app has been downloaded successfully the second step commences.

## Registering the app with Bolt
This involves letting the Bolt system know that such an app exists.  
The endpoint responsible for this is ['/api/app/reg'](api-app#post-apiappreg).  
Note that when you sideload an app instead of downloading it, you are skipping <code>'/app-get'</code> and going straight to <code>'/app-reg'</code>.  
The steps involved here are:
* The body of the request to this endpoint must contain a <code>path</code> field which holds the name of the *node_modules* child folder that holds the app to install.
* The [package.json](package.json) is loaded and:
	* Basic app properties like name, version, description are gotten and set.
	* [Plugins](package.json#plugins) are installed.

Any app can perform an installation provided:
* The user has granted the app [permission to perform an installation](user-permissions#action.install).
* The user has administrative privileges.

## Updating Apps

## Uninstalling Apps