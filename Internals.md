# Introduction
This document presents some internal details a developer may need to be aware of to work on the Bolt server.

## superagent
A lot of the requests sent by the Bolt server are sent using superagent. See [documentation](http://visionmedia.github.io/superagent/).

<pre>
npm install superagent --save

...

var superagent = require('superagent');
</pre>

For some reason yet unknown to me superagent does not work with relative paths.  
<pre>
superagent.get('/users') //this does not work
superagent.get(config.getProtocol() + '://' + config.getHost() + ':' + config.getPort() + '/users') //this works
</pre>

Also, JSON responses received by superagent are wrapped within a superagent response object before being passed to the callback provided. Such JSON responses are exposed via the <code>body</code> field.

<pre>
superagent
    .get(http://endpoint)
    .end(function(err, res){
        var superagentRes = res; //this is the superagent response that wraps the actual response
        var actualJsonRes = res.body; //this is the actual response returned by 'http://endpoint'
    });
</pre>

Also (and very important too), as at the time of this writing, superagent requires that an endpoint returning a JSON response explicitly mark the response <code>'Content-Type'</code> as <code>'application/json'</code>. Failure to do this would mean that the <code>body</code> field of the superagent response may be undefined, making it impossible to get the response returned from that endpoint. For this reason avoid using superagent to call external endpoints since we are in no position to know if <code>'Content-Type'</code> is appropriately set.