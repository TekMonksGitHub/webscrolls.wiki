The log files for the backend are stored at this path `backend/server/logs/server.log.ndjson`.

The log file is stored in the [NDJson](http://ndjson.org/) format. 

The logging facility is available as a global variable, called LOG.

The supported methods are documented below, the `sync` parameter, if present and set to `true` will run the function in synchronous mode (not recommended) else the logger will accept the log entry and write it to the file in an asynchronous mode when it can (recommended).

* `LOG.info(message, sync?)` - Used to log informational messages
* `LOG.debug(message, sync?)` - Used to log debug messages
* `LOG.error(message, sync?)` - Used to log error messages

The file backend/server/conf/log.json stores the log settings. An example is documented below
```
{
    "debug": false,
    "max_log_mb": 100,
    "closeTimeOut": 30000
}
```

The `debug` parameter controls whether or not debug messages are logged. It should be set to `false` for production.

The `closeTimeOut` is used internally by the logger to decide when to close the log file's file handle. This is used to reduce the number of OS file handles required to operate the log file. 

The `max_log_mb` is used to decide when the log file is full and should be rotated to a new log file. 