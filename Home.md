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