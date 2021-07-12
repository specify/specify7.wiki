Since Specify version 7.7.00, managers can customize the splash screen by setting a `sp7.welcomeScreenUrl` key in App Resources > Remote User Prefs.

The key can be set to a URL to an image or an HTML page that would be embedded in an iframe.

Recommended image size is 950x473.

Note, modern web browsers may not allow embedding a cross-orign webpage without proper response headers. When embedding an HTML page, make sure the page serves properer [`Access-Control-Allow-Origin`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Origin) and [`X-Frame-Options`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options) headers.