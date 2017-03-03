Initializing the JSONCache looks something like this

```python
from jsoncache import JSONCache
cache = JSONCache(filepath='mycache.json', autosave=True)
```

### Usage
```python
JSONCache(filepath='cache.json', autosave=False)
```

The JSONCache object constructor expects the complete filepath to the JSON file that will represent the cache. If the file does not exist, it will create the empty file for you.

### Exceptions
While creating the object some exceptions might be raised

#### CacheIOError
This error is raised when
 - folder exists instead of file at the file path provided during initialization
 - when something goes wrong while creating the cache file