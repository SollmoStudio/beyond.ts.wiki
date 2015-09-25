# Using logger
* Use `require('logger')` object

# Functions
## log
```
logger.log(message[, ...])
```
### Result
* void

### Example
```javascript
count += 1;
logger.log('count = %d', count);
```

## info
```
logger.info(message[, ...])
```
### Result
* void

### Example
```javascript
count += 1;
logger.info('count = %d', count);
```

## warn
```
logger.warn(message[, ...])
```
### Result
* void

### Example
```javascript
count += 1;
logger.warn('count = %d', count);
```

## debug
```
logger.debug(message[, ...])
```
### Result
* void

### Example
```javascript
count += 1;
logger.debug('count = %d', count);
```

## error
```
logger.error(message[, ...])
```
### Result
* void

### Example
```javascript
count += 1;
logger.error('count = %d', count);
```

## data
```
logger.data(tag, data, message[, ...])
```
### Result
* void

### Example
```javascript
count += 1;
logger.data('request', req, 'count = %d', count);
```