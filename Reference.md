#Introduction

This document describes how the Bolt framework works, with the intention of showing developers how to plug into the system to enjoy its many advantages.

##Starting Bolt

Starting bolt is as simple as <code>node bolt</code>. Bolt is designed to be self-contained, possessing all the features and facilities required to function independently. There are a few servers that may need to be up for Bolt to work well. Most notable among these is the MongoDB server. Bolt will always seek to start all its dependencies itself, making the task of starting Bolt as simple as possible.

When the Bolt server is started:
* It starts the mongod server,
* It creates a connection to the mongod server,
* It runs [startup apps](#startup-apps).

On the front end, navigate to *{{protocol}}*://*{{host}}*:*{{port}}*
* Bolt will check to see if there are any registered users,
    * If there are no registered users Bolt will assume this is a fresh deployment:
        * Bolt will show the [setup](views#setup) view to guide the user in setting up the environment.
    * If there are registered users Bolt will check for a current session (a logged-in user):
        * If there is no logged-in user Bolt will show the [login](views#login) view.
        * If there is a logged-in user Bolt will show the [index](views#index) view, which will in turn (perhaps automatically) lead the user to an app that serves as the home page.