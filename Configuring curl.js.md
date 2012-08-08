Configuring curl.js
===

There are two ways to configure curl.js.  The first method is useful for
specifying the configuration *before* curl.js is loaded.  The other is used
only after curl.js is loaded.

Note: curl.js can only be configured *once*.  Trying to configure curl.js
a second (or third or fourth) time is not going to do anything useful so
just don't do it.

Configuring curl.js before curl.js is loaded
---

To configure curl before it has been loaded, just declare a global variable
named `curl`:

```html
<script>
curl = {
	baseUrl: 'js'
	paths: {
		curl: 'curl-0.6/curl'
	}
};
</script>
<script src="js/curl-0.6/curl/src/curl.js"><script>
```

Configuring curl.js after curl.js is loaded
---

To configure curl after it has been loaded, pass the configuration
object to `curl()` when it is *first* used:

```html
<script src="js/curl-0.6/curl/src/curl.js"><script>
<script>
curl({
	baseUrl: 'js'
	paths: {
		curl: 'curl-0.6/curl'
	}
});
</script>
```

You may also use curl's other features in the same call to `curl()`:

```html
<script src="js/curl-0.6/curl/src/curl.js"><script>
<script>
var cfg = {
	baseUrl: 'js'
	paths: {
		curl: 'curl-0.6/curl'
	}
}
curl(cfg, ['myapp/main']).then(function (main) {
	main.init();
});
</script>
```

curl.js's configuration options
---

baseUrl: a string describing where the root of your javascript files resides.
If this is a relative path, it is relative to the page.

paths: a "hashmap" of path translations. See the [[Understanding Paths]] page
for more details.

packages: an array of package definitions.  For more information about packages,
see the [[Understanding Packages]] page.

plugins: a "hashmap" of plugin names to plugin configuation objects.  See the
[[Plugins]] page for details.

pluginPath: a string that points to the location of any plugin references
that don't have any path information already ("naked" plugins). See the
[[Plugins]] page for details.

preloads: an array of modules to load before any other modules.  This is a
good way to load shims or non-AMD modules that your modules may depend upon.

moduleLoader: a string specifying the alternative (non-AMD) loader to use to
load modules.  More info is at the [[Loaders]] page.

dontAddFileExt: a RegExp (or string representation of a RegExp) that is used to
determine if the url of a module should have a .js extension added. If
the RegExp test returns true, the .js extension is *not* added.  The default
is to *not* add a .js extension if there's a ? in the url.  To never, ever
add the .js extension, provide `/./` or a blank string.  To always add the
.js extension, provide a single space (or other always-failing RegExp).