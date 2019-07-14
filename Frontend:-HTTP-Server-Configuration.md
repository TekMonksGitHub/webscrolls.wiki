The file `frontend/server/conf/httpd.json` should be used to configure the built-in HTTP server. An example configuration file is documented below.

```
{
	"port" : 8080,
	"host" : "::",
	"webroot" : "./../",
	"logdir" : "./logs",
	"libdir" : "./lib",
	"accesslog" : "./logs/access.log.json",
	"errorlog" : "./logs/error.log.json",
	"indexfile" : "index.html",
	"mimeTypes" : {
		".html" : "text/html",
		".htm" : "text/html",
		".thtml" : "text/html",
		".css" : "text/css",
		".js" : "text/javascript",
		".mjs" : "text/javascript",
		".otf" : "application/x-font-opentype",
		".ttf" : "application/x-font-truetype"
	},
	"timeout": 120000,,
        "restrictServerTree": true,
	"server": "Monkshu HTTPD"
}
```

* Host: This is the host IP or hostname to listen on. Both IPv6 and IPv4 are supported.
* Port: The port to listen on. Usually 80.
* Webroot: The directory path to the webroot directory. This is relative to the server directory in this example. The deployment model is one HTTP server per application, thus usually this should point to the root frontend tree which is whatever is the path to the `frontend` directory.
* Logdir: The server logs directory
* Libdir: The path to the `frontend/server/lib` directory.
* Accesslog: The path to the access log which logs all web access requests
* Errorlog: The path to the error log file.
* Indexfile: The index file pattern - usually index.html
* Mimetypes: A subobject mapping file extensions to Mime types returned by the server.
* Timeout: Server response timeout.
* Server: The server header to identify the server.
* RestrictServerTree: Should be set to true - this ensures that server's own files are not servable. This is recommended for better security.

Please be aware that usually everything under the `frontend` should be considered internet accessible, other than the server tree.