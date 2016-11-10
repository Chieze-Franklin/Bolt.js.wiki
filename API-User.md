#Introduction
This is a description of the API exposed by the Bolt server for interacting with users.

The following endpoints are described here:
* [GET: /users](#get-users)

## GET: /users
Returns an array of all registered users.

###response
* If no error occurs, the <code>code</code> field of the response should be <code>0</code> and the <code>body</code> field of the response should hold an array of [user objects](objects#user).
* If an error occurs, the <code>code</code> field of the response should not be <code>0</code> and the <code>error</code> field of the response should hold an [error object](objects#error).

###note
This collection is expected to be empty on first launch of Bolt.