#Introduction
This is a description of the API exposed by the Bolt server for handling access control.

The following endpoints are described here:
* [POST: /api/user-role/add](#post-apiuser-roleadd)

## POST: /api/user-role/add
Adds a user-role association to the database. In other words, this associates a user with a role.

###request
A standard [Bolt request](bolt-request).
<pre>
{
	"user" : String, //the username of the user
	"role" : String  //the name of the role
}
</pre>

###response
* If no error occurs, the <code>code</code> field of the response should be <code>0</code> and the <code>body</code> field of the response should hold the [user-role object](objects#user-role) that was added.
* If an error occurs, the <code>code</code> field of the response should not be <code>0</code> and the <code>error</code> field of the response should hold an [error object](objects#error).

###security
The origin of this request is always checked, and only requests from recognized apps are granted.