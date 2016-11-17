# Introduction
This document describes all the mechanics that go into ensure that apps and users perform actions and access data they have the right to perform and access.

# Request ID
Sometimes it is important to know the origin of an incoming request. This is especially important to Bolt since some requests are granted only if the origin of the request is trusted by Bolt. Request ID helps Bolt to know where a request originated from.

Whenever an app server is started, bolt sends config information (like host and port) to the endpoint defined in the <code>ini</code> field of the <code>bolt</code> object of the [package.json](package.json#ini). In addition to config info, Bolt also sends a request ID associated with the app. The app is expected to include that ID in the custom request header <code>X-Bolt-Req-Id</code> for requests it sends to Bolt. Not every Bolt endpoint checks for a request ID but it doesn't hurt to always include it. Also, do not include your request ID in requests sent to any app or any endpoint that is not a Bolt endpoint.

When Bolt receives a request at a sensitive endpoint, it retrieves the request ID from the request header <code>X-Bolt-Req-Id</code>, and finds the app for which that ID was generated. It then checks if the app is allowed to perform that action or access that data before proceeding to process the request.

# Setting User Privileges
Only users that have admin role can set other users' privileges.  
You set a user's privilege by assigning him a role.  
First, ensure the [user is created](api-user#post-apiuser):
<pre>
    POST: /api/user
    BODY: { username: String, password: String }
</pre>
Also, ensure a [role is created](api-ac##post-apiroleadd):
<pre>
    POST: /api/role/add
    BODY: { name: String, isAdmin: Boolean, description: String }
</pre>
Then [create a user-role association](api-ac#post-apiuser-role):
<pre>
    POST: /api/user-role
    BODY: { user: String, role: String }
</pre>
You can create multiple user-role associations involving the same user. This implies that a user can have multiple role. If even just one of his roles has a privilege, then that user has that privilege too.

Only system apps can call the endpoints just described.

# User's App Privileges
These are the privileges a user has with an app. You can tell if a user has the right to access a particular feature in an app or even to start the app.

Behind the scene there is no direct relationship between users and apps. Instead roles have direct relationships with apps, and users with roles. You have already seen how to [create a user-role association](api-ac#post-apiuser-roleadd). All that is needed here is to [create an app-role association](api-ac#post-apiapp-roleadd).

Having already created [roles](api-ac##post-apiroleadd) and apps (via [download](api-app#post-apiappget) or [sideload](api-app#post-apiappreg)), to [create an app-role association](api-ac#post-apiapp-role):
<pre>
    POST: /api/app-role
    BODY: { app: String, role: String, start: Boolean, features: [String] }
</pre>

## Check If User Has Permission to Start an App
This check happens at endpoints like <code>/api/app-start</code>.  
To check if a user has the right to start an app:

## Check If User Has Permission to Access a Feature