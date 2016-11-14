#Introduction
This document describes what a typical *package.json* file should look like, and the relevance of the fields in the file.

Bolt uses the typical *package.json* that comes with npm modules, plus an additional field called <code>"bolt"</code>. The fields in the *package.json* that are most important to Bolt are shown below:
<pre>
{
	"name": "{{app name}}",
	"path": {{path to app's root folder, relative to node_modules}},
	"description": {{description}},
	version": {{version}},
	"bolt": {
		"main": "{{file containing app's server}}",
		"icon": "{{app icon}}",
		"index": "{{UI starting endpoint}}",
		"ini": "{{endpoint called when the server starts; Bolt config info is POSTed to this endpoint}}",
		"install": "{{POSTed when the app installs}}",
		"startup": "{{true|false}}",
		"tags": "{{array of string tags/labels with which the app can be searched}}",
		"checks": "{{array of file paths for files that should be check-summed before the app is started}}"
		"files": {
			"{{file name}}": "{{file path}}",
			...
		},
		"plugins": {
			"{{path}}": "{{endpoint}}",
			...
		}
	}
}
</pre>

## index
## plugins
Plugins allow Bolt to expose interfaces without providing their implementations; instead, Bolt delegates their implementations to installed apps.