Initializing the JSONCache looks something like this

```python
from jsoncache import JSONCache
cache = JSONCache(filepath='mycache.json', autosave=True)
```

### Usage
```python
JSONCache(filepath='cache.json', autosave=False)
```

#### Arguments
 - filepath: the cache file path. When `.save()` method is called, all of your cache content will be dumped here. The default cache file is `cache.json`. If the file does not exist, it will create the empty file for you.
 - autosave: this parameter expects a boolean value. If `autosave` is `True` then on every call to `save`, `delete` and `put`, all of your cache contents will be dumped into the cache file. Otherwise the changes will be made in the in-memory dictionary object. The default value of `autosave` is `False`.

### Exceptions
While creating the object some exceptions might be raised

#### CacheIOError
This error is raised when
 - folder exists instead of file at the file path provided during initialization
 - when something goes wrong while creating the cache file