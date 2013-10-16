The easiest way to bootstrap an application is via curl.js's `data-curl-run` HTML attribute.  There are two ways to utilize this feature.

Single-script bootstrapping
===

```html
<script src="lib/curl/src/curl.js" data-curl-run="run.js"></script>
```

When curl.js loads, it will scan the document to find the first script with the `data-curl-run` attribute.  It uses the value of the `data-curl-run` attribute to determine where to find the bootstrap script.  curl.js will load the bootstrap script immediately.  A typical bootstrap script might look like the following.

```js
(function () {

    curl.config({
        baseUrl: baseUrl,
        packages: {
            curl: { location: 'lib/curl/src/curl/' },
            app: { location: 'app', main: 'main' }
        },
        preloads: ['poly/es5']
    });

    curl(['app']).then(start, fail);

    function start(main) {
        // do something startup-ish
    }

    function fail(ex) {
        // show a meaningful error to the user.
    }

}());
```

Dual-script bootstrapping
===

```html
<script src="//mycdn.com/curl-0.8.4/curl.js" async="false"></script>
<script data-curl-run src="run.js" async="false"></script>
```

In this scenario, the `data-curl-run` attribute is ignored by curl.js.  The run.js script will be loaded and evaluated by the browser as it would normally.  However, cram.js parses the HTML and finds the `data-curl-run` attribute to determine where the bootstrap script is.

The dual-script bootstrap method is great for serving curl.js from a CDN while hosting your application code on your own servers.


Single-script bootstrapping with fallback
===

Typically, in dev mode, you won't be bundling your modules into a single bundle file (using cram.js, for instance).  This means that the bootstrap file during development is different than in production.  curl.js allows for the two modes by allowing up to two comma-separated bootstrap files to be specified in `data-curl-run`.

```html
<script src="lib/curl/src/curl.js" data-curl-run="bundle.js,run.js"></script>
```

The first file, bundle.js, is the *production file* -- a bundle of modules -- and the second, run.js, is the un-bundled bootstrap file.  curl.js will attempt to load bundle.js, and if that fails, will load run.js.  At development time, you'll see an error in the console as bundle.js 404s.
