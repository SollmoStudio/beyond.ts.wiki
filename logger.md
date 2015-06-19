# Using logger
* Use `require('logger')` object

# Functions
## log
```
logger.log(messag[, ...])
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
logger.info(messag[, ...])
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
logger.warn(messag[, ...])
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
logger.debug(messag[, ...])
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
logger.error(messag[, ...])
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
logger.data(tag, data, messag[, ...])
```
### Result
* void

### Example
```javascript
count += 1;
logger.data('request', req, 'count = %d', count);
```