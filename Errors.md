All errors are defined under `jsoncache.error` so importing them goes like this

```python
from jsoncache.errors import NotInCacheError
```

### `CacheError`
All exceptions and errors raised by jsoncache are subclass of `CacheError`.

### `NotInCacheError`
This error is raised when key that you want to get or update does not exist in cache.

### `CacheIOError`
This error is raised when there is any error while
 - updating the cache file
 - reading from cache file
 - if cache file is not a valid JSON file

### `CacheUpdateError`
This error is raised when there is any issue with keys and values to be stored in Cache.

### `ArgumentError`
This error is raised when minimum number of arguments required for any operation like get, put and delete are not passed.