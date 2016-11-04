#Introduction

This is a description of the API exposed by the Bolt server.

For the JavaScript client API, see [here](javascript-api)

## GET: /

###description
This is the only UI endpoint exposed by the Bolt server. It is not to be called by apps running on Bolt but is to handle the beginning of a user's interaction with Bolt. This is the endpoint that determines which of the index, login, setup views is to be shown.

###response
Response is a HTML page that may containing template information that is processed by an engine like handlebars.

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