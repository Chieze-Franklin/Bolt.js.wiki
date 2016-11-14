#Introduction
This document describes how you can get information about apps installed on Bolt. This can be useful if you are developing a *desktop* or *app launcher* app, or just a home page on which you want to show the user buttons to click in order to get apps up and running.

## Querying for Installed Apps

To get all installed apps:
<pre>
	GET: /api/apps
</pre>
This returns a [Bolt response object](bolt-response) whose <code>body</code> is an array of [app objects](objects#app) for all the installed apps.

### Getting Apps by Tag

Getting every app in the system is good, but that may not be what you want. For instance, if you are using Bolt to build a school management system, you may want your home page to show only apps that are for school management, probably only apps your team developed. This is important because it is possible that some other apps having nothing to do with school management may be installed on that system.

To get all installed apps with a given tag:
<pre>
	GET: /api/apps/:tag
</pre>

This will return all apps that have that have the specified tag as one of their [tags](package.json#tags).  
So, in the *package.json* of your apps you could have the tags <code>tags: [ 'mycompany-myapps' ]</code>; to get your apps simply send a GET request to <code>'/api/apps/mycompany-myapps'</code>. Obviously, nothing stops other developers from including same tag in their apps, so you may want to still check the <code>name</code> fields for the [app objects](objects#app) in the array of apps this endpoint returns.

### Getting Running Apps

Perhaps you want to build akin to a task manager, how do you get all running apps? Bolt has a special tag called <code>@live</code>, and you use it like any other tag:
<pre>
	GET: /api/apps/@live
</pre>

Note that this will <b>NOT</b> return an array of [app objects](objects#app) but an array of [context objects](objects#context). The app running in each context can easily be gotten from <code>context.app</code>. In addition to <code>app</code>, a context holds other data that are not present in the app like <code>host</code>, <code>port</code> and <code>pid</code>. Note that these fields can be undefined, so be sure to check against that before using them.