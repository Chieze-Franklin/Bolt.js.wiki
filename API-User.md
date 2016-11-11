#Introduction
This is a description of the API exposed by the Bolt server for interacting with users.

The following endpoints are described here:
* [POST: /api/user/add](#post-apiuseradd)
* [POST: /api/user/login](#post-apiuserlogin)
* [POST: /api/user/logout](#post-apiuserlogout)
* [GET: /api/users](#get-apiusers)

## POST: /api/user/add
Adds a user to the database.

###request
A standard [Bolt request](bolt-request).
<pre>
{
	"username" : String,
	"password" : String
}
</pre>

###response
* If no error occurs, the <code>code</code> field of the response should be <code>0</code> and the <code>body</code> field of the response should hold the [user object](objects#user) that was added.
* If an error occurs, the <code>code</code> field of the response should not be <code>0</code> and the <code>error</code> field of the response should hold an [error object](objects#error).

###security
The origin of this request is always checked, and only requests from the native [setup view](views#setup) are granted.

###note
This does not log the user in; it simply adds the user to the database.

## POST: /api/user/login
Logs a user into the system.

###request
A standard [Bolt request](bolt-request).
<pre>
{
	"username" : String,
	"password" : String
}
</pre>

###response
* If no error occurs, the <code>code</code> field of the response should be <code>0</code> and the <code>body</code> field of the response should hold the [user object](objects#user) that was logged in.
* If an error occurs, the <code>code</code> field of the response should not be <code>0</code> and the <code>error</code> field of the response should hold an [error object](objects#error).

###security
The origin of this request is always checked, and only requests from the native [login view](views#login) are granted.

## POST: /api/user/logout
Logs a user out of the system.

###response
* If no error occurs, the <code>code</code> field of the response should be <code>0</code>.

###security
The origin of this request is always checked, and only requests from the native [logout view](views#logout) are granted.

###note
This operation almost always succeeds, and the response may contain neither a <code>body</code> nor an <code>error</code> field.

## GET: /api/users
Returns an array of all registered users.

###response
* If no error occurs, the <code>code</code> field of the response should be <code>0</code> and the <code>body</code> field of the response should hold an array of [user objects](objects#user).
* If an error occurs, the <code>code</code> field of the response should not be <code>0</code> and the <code>error</code> field of the response should hold an [error object](objects#error).

###note
This collection is expected to be empty on first launch of Bolt.