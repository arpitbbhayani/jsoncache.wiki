`save` will dump all the cache content to the cache file.

Example of dumping data to the cache file

```python
from jsoncache import JSONCache

cache = JSONCache(filepath='cache.json', autosave=False)
cache.put('key', 'value')
cache.save()
```

### Usage
```python
save()
```

### Exceptions
While dumping the JSONCache to the file following exceptions might be raised

#### CacheIOError
This error is raised when there is something wrong with writing JSON content to the file.