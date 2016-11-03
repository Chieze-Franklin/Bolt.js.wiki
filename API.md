#Introduction

This is a description of the API exposed by the Bolt server.

For the JavaScript client API, see [here](javascript-api)

## GET: /users

###description
Returns an array of all registered users.

###response
Response is an array, where each array element has the schema:  
<pre>
{
    username: String
}
</pre>

###note
This collection is expected to be empty on first launch of Bolt.