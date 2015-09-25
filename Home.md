# How to run
## build
```
gulp build
```

## run
```
gulp run
```

### run with already built files
```
gulp start
```

### test
```
gulp test
```

# Configuration
In config/app.json
## plugin
### paths
* key-value pair
* key is plugin name
* value is plugin path
 * plugin path must have main.js
* Request to _/plugin/{plugin mame}/*_ calls ```handle()``` in main.js

## mongodb
### url
* mongodb connection url
* See [[it|http://docs.mongodb.org/manual/reference/connection-string/]] for more information.
* e.g.
 * mongodb://localhost:27017/beyond
 * mongodb://monodb1:27017,monodb2:27017,monodb3:27017/beyond

## logger
#### Example
```json
  "logger": {
    "level": {
      "log": "stdout",
      "info": null,
      "warn": [ "stderr" ],
      "debug": [ "fluentd:localhost:24224", "stderr" ],
      "error": [ "mongodb:errorLog", "stderr" ]
    }, "tags": {
      "beyond": "stdout"
    }
  }
```

### level
* Configuration for message logger([[logger.log()|logger#log]], [[logger.info()|logger#info]], [[logger.warn()|logger#warn]], [[logger.debug()|logger#debug]] and [[logger.error()|logger#error]]
* Object
 * Key is one of ```'log'```, ```'info'```, ```'warn'```, ```'debug'``` and ````'error'```
 * Value is one of ```'stdout'```, ```'stderr'```, ```'mongodb:{collection name}'```, ```'fluentd:{host}:{port}'``` or the array of the previous string
* `stdout` will print the message on stdout
* `stderr` will print the message on stderr
* `mongodb:{collection name}` will save the message and data on mongodb with current date.'
* `fluentd:{host}:{port}` will send the logs and data on the configured fluentd server.

### tags
* Configuration for data logger([[logger.data()|logger#data]])
* Object
 * Key is tag
 * Value is one of ```'stdout'```, ```'stderr'```, ```'mongodb:{collection name}'```, ```'fluentd:{host}:{port}'``` or the array of the previous string
* `stdout` will print the message on stdout
* `stderr` will print the message on stderr
* `mongodb:{collection name}` will save the message and data on mongodb with current date.'
* `fluentd:{host}:{port}` will send the logs and data on the configured fluentd server.

### fluentd

* [Fluentd](Fluentd)

# API
* [[db]]
 * [[db-Collection|db/collection]]
 * [[db-Query|db/query]]
 * [[db-Schema|db/schema]]
* [[Future]]
* [[Response]]
* [[Request]]
* [[uuid]]
* [[logger]]