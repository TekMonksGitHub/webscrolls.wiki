The file `backend/server/conf/transport.json` is used to set up the HTTP server.

An example is documented below
```
{
"servertype" : "http_server",
"host" : "0.0.0.0",
"port" : 9090,
"access_control" : "*",
"timeout": 120000
}
```

The `servertype` can be `http_server` or `https_server`.
The `host` is used to set up the host IP being listened to. `0.0.0.0` can be used for listening to all IPv4 addresses, and `::` for all IPv6 IPs.
The `port` is the port to listen on.
`access_control` is the API's access control header value.
`timeout` is the time period after which the API server drops the call, if the backend API doesn't respond.

If the HTTPS server is being used, then the file `backend/server/conf/ssl.json` must be set up properly with the right SSL `keyPath` and `certPath` settings for the SSL certificate.