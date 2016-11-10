#Introduction
This is a description of the API exposed by the Bolt server for interacting with users.

The following endpoints are described here:
* [POST: /user/add](#post-useradd)
* [POST: /user/login](#post-userlogin)
* [GET: /users](#get-users)

## POST: /user/add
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

## POST: /user/login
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

## GET: /users
Returns an array of all registered users.

###response
* If no error occurs, the <code>code</code> field of the response should be <code>0</code> and the <code>body</code> field of the response should hold an array of [user objects](objects#user).
* If an error occurs, the <code>code</code> field of the response should not be <code>0</code> and the <code>error</code> field of the response should hold an [error object](objects#error).

###note
This collection is expected to be empty on first launch of Bolt.